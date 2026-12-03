# Simulating a LockBit Ransomware Attack and Hunting It Down with Wazuh

> An end-to-end lab project where I played both sides of a LockBit-style ransomware intrusion—running the attack, then detecting it with Sysmon, Suricata, and Wazuh.

## Overview

I kept reading incident reports about LockBit and wanted to actually feel the full loop myself: break in, escalate, deploy ransomware, and then flip around and catch all of it from the defender's chair. Reading about brute-forced RDP and LSASS dumping is one thing; watching the telemetry light up when you do it in a controlled lab is another.

So I built a small network and ran the whole thing in two connected parts:

1. **The intrusion:** gain access to a Windows host over RDP, escalate to Domain Admin, exfiltrate credentials, and detonate a ransomware-style payload.
2. **The hunt:** stand up detection with Suricata, Sysmon, and Wazuh, then build dashboards that surface each stage of the attack from the logs it left behind.

The scenario was modeled on The DFIR Report's June 2020 write-up of a LockBit intrusion, where an attacker brute-forced RDP with weak credentials, jumped from a standard user to Domain Administrator, disabled Defender and the firewall, shipped data off to a remote server, and only then fired the ransomware. The big lesson for me was the same one that keeps showing up in real cases: no single log tells the story, but correlate RDP logons, LSASS access, FTP transfers, and process creation together and the whole kill chain falls into place.

## Lab context and scope

Everything here ran in an isolated lab I own. Nothing was pointed at a system I didn't control, and the "exfiltration site" was just a VSFTPD box I stood up to imitate the remote server described in the LockBit report.

![Lab network diagram](images/00-network-diagram.png)

*Figure 0. The lab topology—attacker, victim workstation, domain controller, simulated FTP/exfil server, and the Wazuh IDS, routed across segments.*

| Role | OS | Purpose | Key services / tools |
|---|---|---|---|
| Attacker machine | Ubuntu Server | RDP brute-force, post-exploitation, ransomware deployment | Impacket, Mimikatz, CrackMapExec, Metasploit, FTP client |
| Victim workstation | Windows 10 | Main target where the ransomware runs | RDP, SMB, Windows Defender disabled |
| Domain Controller | Windows Server 2019 | Active Directory environment and DA account for lateral movement | AD DS, DNS, DHCP, SMB |
| FTP server (simulated) | Ubuntu Server | Stand-in for the remote exfiltration site | VSFTPD |
| IDS / SIEM | Ubuntu Server | Threat detection from network traffic and host logs | Wazuh |
| Router | Ubuntu Server | Routes traffic between the network segments | — |

The addresses that matter for the hunt:

| Role | Address |
|---|---|
| Attacker system | `10.0.10.10` |
| Victim workstation (`Tien`, `capsulecorp.local`) | `10.0.10.205` |
| Simulated FTP / exfil server | `10.0.10.11` |
| Internal network range | `10.0.10.128`–`10.0.10.255` |

The behaviours I wanted to generate and then detect:

- Brute-forced **RDP** access using weak credentials.
- **LSASS credential dumping** and NTLM hash harvesting.
- **Credential exfiltration** to an external FTP server.
- **Privilege escalation** by adding an account to the Domain Admins group.
- **Defense evasion**—disabling the firewall and antivirus.
- **Ransomware impact**—file encryption, backup deletion, and a ransom note.

## Telemetry and detection sources

I leaned on a few different sources on purpose, because each one sees a different slice of the same activity.

| Source | What I examined |
|---|---|
| **Sysmon** | Event ID 1 (process creation) for payload and LSASS activity, plus process lineage |
| **Windows Security log** | Logon events and authentication context for the RDP sessions |
| **Suricata** | Network signatures for RDP sessions and FTP data transfers |
| **Wazuh** | Searchable event data, custom filters, and the dashboards that tied it all together |

I used MITRE ATT&CK to keep the observed behaviour organized. The mappings below describe what each piece of evidence represents—but, as always, a mapping is a label for behaviour, not proof on its own. Each one still gets validated against the underlying event.

### MITRE ATT&CK mapping

| Detection evidence | ATT&CK technique referenced |
|---|---|
| RDP brute-force from external host | T1110 – Brute Force |
| Remote Desktop access | T1021.001 – Remote Services: RDP |
| LSASS credential dumping (Mimikatz) | T1003.001 – OS Credential Dumping: LSASS Memory |
| Credential theft over FTP | T1048 – Exfiltration Over Alternative Protocol |
| Adding account to Domain Admins | T1098 – Account Manipulation |
| Use of domain admin credentials | T1078.002 – Valid Accounts: Domain Accounts |
| Disabling firewall and antivirus | T1562.001 – Impair Defenses: Disable or Modify Tools |
| Payload named `svchost.exe` | T1036.005 – Masquerading: Match Legitimate Name |
| File encryption for ransom | T1486 – Data Encrypted for Impact |
| Backup and shadow copy deletion | T1490 – Inhibit System Recovery |

## Walking the attack lifecycle

I ran the intrusion first so there'd be real telemetry to hunt through afterward. The screenshots in this section are kept as evidence of each stage; the write-up focuses on what a defender sees rather than reproducing the commands, since the point of the project was detection, not a how-to.

### 1. Initial access: brute-forcing RDP

The victim workstation had RDP exposed and was protected by a weak username and password—exactly the soft entry point the LockBit report described. I used a credential-spraying approach against the host, cycling through a list of usernames and passwords until a valid pair came back, then logged in over RDP as the `Tien` account on `capsulecorp.local`.

![Brute-forcing RDP with a script](images/01-rdp-bruteforce-script.png)

*Figure 1. The brute-force routine working through credential combinations against the victim.*

![Username and password lists](images/02-credential-wordlists.png)

*Figure 2. The username and password lists used for the spray, with the valid pair seeded among decoys.*

![Brute-force finding valid credentials](images/03-bruteforce-success.png)

*Figure 3. The script landing on a valid credential pair and stopping.*

![RDP session into the victim](images/04-rdp-session.png)

*Figure 4. A confirmed RDP session on the victim, with `whoami` showing the `Tien` domain account on `10.0.10.205`.*

The detection point here isn't the login itself—it's a successful RDP session originating from outside the internal range. That's the signal I came back to during the hunt.

### 2. Privilege escalation: credential dumping and lateral movement

Once I had a foothold, I dumped NTLM hashes from memory into a file and went looking for a high-privilege account. The Administrator hash for the domain was in there, and cracking it offline gave me the domain admin password.

![Credential dumping from LSASS](images/05-credential-dumping.png)

*Figure 5. NTLM hashes for accounts that had logged into the host, pulled from memory.*

![Cracking the Administrator hash](images/06-hash-cracked.png)

*Figure 6. The Administrator NTLM hash recovered to a plaintext password offline.*

With the domain admin credentials in hand, I escalated by adding the `Tien` account into the Domain Admins group—turning a low-privilege foothold into full domain control.

![Exfiltrating hashes to the FTP server](images/07-ftp-exfiltration.png)

*Figure 7. The harvested hash file being pushed to the external FTP server at `10.0.10.11`.*

![Privilege escalation to Domain Admin](images/08-privilege-escalation.png)

*Figure 8. Using the domain admin credentials to add the foothold account to Domain Admins.*

From a defender's view, two things stand out: credentials leaving the environment over FTP, and an account suddenly gaining domain admin rights. Either one on its own warrants a look; together, in sequence, they're a story.

### 3. Payload execution: the ransomware

With full privileges, I staged the payload. I hosted it myself, pulled it down to the victim, and dropped it into the user's `AppData\Roaming` directory under the name `svchost.exe`—borrowing the name of a legitimate Windows process to blend in.

![Downloading and staging the payload](images/09-payload-staging.png)

*Figure 9. The payload pulled onto the victim and renamed `svchost.exe` to hide in plain sight.*

The payload itself followed the LockBit playbook: disable the firewall, lock the target files behind a password-protected archive, then delete the originals and any backups so there's no recovery path short of paying.

![Payload logic](images/10-payload-logic.png)

*Figure 10. What the payload does once it runs—kill defenses, lock files, remove backups.*

![Target directory before execution](images/11-files-before.png)

*Figure 11. The target directory with files intact before the payload runs.*

![Target directory after execution](images/12-files-after.png)

*Figure 12. The same directory after execution—files locked and inaccessible.*

![Password prompt on the locked files](images/13-password-prompt.png)

*Figure 13. Attempting to open the files prompts for a password the victim doesn't have.*

![Ransom note](images/14-ransom-note.png)

*Figure 14. The ransom note dropped on the host, pointing the victim to payment instructions.*

## What the hunt turned up

With the attack done and the logs collected, I stood up the detection side—Suricata on the network, Sysmon on the endpoints, everything flowing into Wazuh—and built dashboards to pull each stage back out of the noise.

### External RDP logons

The first panel flags successful RDP sessions coming from outside the internal range. Filtering on the TLS handshake event (rather than every connection attempt) kept it to actual logins, and excluding the internal `10.0.10.128`–`10.0.10.255` range kept it to external sources. The result: a clear count of RDP sessions from the attacker at `10.0.10.10` into the victim at `10.0.10.205`.

![External RDP connections dashboard](images/15-rdp-external-dashboard.png)

*Figure 15. Successful RDP connections into the victim from outside the internal network.*

### Credential dumping

Next I hunted for LSASS access, since dumping credentials means touching `lsass.exe`—the service that holds authentication material in memory. Filtering Sysmon process-creation events for the LSASS image, regardless of the directory it ran from, surfaced the credential-dumping activity. In practice I'd treat LSASS access as a high-priority lead to investigate rather than an automatic verdict, since legitimate security tooling touches it too.

![Credential dumping dashboard](images/16-credential-dumping-dashboard.png)

*Figure 16. LSASS access events flagged during the hunt.*

### FTP exfiltration

Then I looked at outbound FTP. Filtering out internal-to-internal traffic and keeping only `ftp_data` events showed the connections to the external FTP server at `10.0.10.11`—and, usefully, that `ntlm_hashes.txt` was the file being shipped out.

![FTP exfiltration dashboard](images/17-ftp-exfiltration-dashboard.png)

*Figure 17. FTP data transfers to the external server, with the exfiltrated hash file named.*

### Payload activity

The last panels tracked what the payload actually did. Pivoting on the payload's path as the parent image pulled up its child processes—firewall disabled across all profiles, backups deleted—and the file-creation events showed the password-protected `.7z` archives it created as it locked the data. A quick sanity check that helped: if a process named `svchost.exe` has a parent image that isn't `C:\Windows\System32`, it's almost certainly not the real thing.

![Processes spawned by the payload](images/18-payload-processes.png)

*Figure 18. Processes spawned by the payload—firewall disabled, backups removed.*

![Payload locking files](images/19-payload-locking-files.png)

*Figure 19. File-creation events showing the password-protected archives the payload produced.*

Together these panels are enough to reconstruct the whole intrusion from the logs alone—which was exactly the goal.

## Indicators of compromise observed

| Indicator | Observation | Why it mattered |
|---|---|---|
| Attacker IP | `10.0.10.10` | Source of the brute-force and RDP sessions |
| Victim IP | `10.0.10.205` | Windows host under investigation |
| FTP / exfil IP | `10.0.10.11` | Destination for stolen credentials |
| External RDP | TLS handshake from outside the internal range | Successful remote access, not just attempts |
| `lsass.exe` access | Sysmon process evidence | Credential-dumping indicator |
| `ntlm_hashes.txt` over FTP | File shipped out multiple times | Credential exfiltration |
| `svchost.exe` in `AppData\Roaming` | Masqueraded binary outside System32 | Payload hiding as a system process |
| Firewall disabled + backups deleted | Child processes of the payload | Defense evasion and recovery inhibition |
| Password-protected `.7z` files | New files created by the payload | Ransomware encryption impact |

These are pivots, not universal signatures. Ports and individual events have legitimate uses, so each one only became meaningful once it lined up with timestamps, process lineage, and host roles across the other evidence.

## Building the Wazuh searches

The point of the dashboards was to make the detection logic repeatable instead of eyeballing raw events. A few of the filters that did the heavy lifting:

**Successful external RDP logons**

```text
data.rdp.event_type: "tls_handshake"
```
(combined with an exclusion of the internal `10.0.10.128`–`10.0.10.255` destination range)

**LSASS credential-access activity**

```text
(data.Image: *lsass.exe*) AND (data.EventID: "1")
```

**Outbound FTP data transfers**

```text
data.event_type: "ftp_data"
```
(scoped to source IPs inside the company network so only external transfers show)

**Payload child processes**

```text
data.ParentImage: "C:\\Users\\...\\AppData\\Roaming\\svchost.exe"
```

These should be adapted to the field mappings and schema of whatever Wazuh deployment they're run against—they're a starting point, not a drop-in ruleset.

## What I learned

1. **Correlation beats any single alert.** An external RDP logon, an LSASS access event, and an outbound FTP transfer are each interesting alone, but it's the sequence and timing that tell you a domain got taken over.
2. **Attacker thinking sharpens detection.** Having actually renamed the payload to `svchost.exe` and dropped it in `AppData`, I knew exactly which parent-image mismatch to hunt for on the other side.
3. **Defense evasion is itself a signal.** The firewall being disabled and backups being deleted aren't just damage—they're loud, detectable events if you're watching process creation.
4. **A quiet dashboard isn't a clean network.** Detection only works if the right events were collected, parsed, and mapped into searchable fields in the first place.
5. **ATT&CK gives you a shared language.** Mapping each finding to a technique made it far easier to describe the intrusion as a coherent chain rather than a pile of disconnected events.

## Conclusion

Running both halves of this—the LockBit-style intrusion and the hunt that caught it—was the most useful thing I've done for actually understanding ransomware. I brute-forced my way in over RDP, escalated to Domain Admin, dumped and exfiltrated credentials, and detonated a payload that locked files and burned the backups. Then I rebuilt the whole story from Sysmon, Suricata, and Wazuh.

What stuck with me is how recoverable the attack was from the defender's side once the right telemetry was flowing. Every stage left a trace: the external RDP session, the LSASS access, the hash file leaving over FTP, the masqueraded binary, the disabled firewall, the password-protected archives. The attack was designed to be quiet, and it still couldn't hide from well-placed logs and a few focused queries.

The headline for me: ransomware operators aren't invisible: they just count on nobody watching the right things. Strong passwords, tight RDP exposure, and active monitoring turn an "invisible" intrusion into a timeline you can read top to bottom.

## Repository contents

```text
.
├── README.md
├── blog.md
├── images/
│   ├── 00-network-diagram.png
│   ├── 01-rdp-bruteforce-script.png
│   ├── 02-credential-wordlists.png
│   ├── ...
│   └── 19-payload-locking-files.png
└── scripts/
    └── README.md
```

## References and tools

- The DFIR Report — *LockBit Ransomware* (June 2020), the real-world case this lab was modeled on.
- [MITRE ATT&CK](https://attack.mitre.org/)
- [Sysmon documentation](https://learn.microsoft.com/sysinternals/downloads/sysmon)
- [Suricata documentation](https://docs.suricata.io/)
- [Wazuh documentation](https://documentation.wazuh.com/)

# Image index

All figures were extracted from the original project report and retained as separate image files. The blog references each one by the filename below.

| Filename | Figure in blog | Caption |
|---|---|---|
| `00-network-diagram.png` | Fig 0 | Lab topology—attacker, victim, DC, FTP/exfil server, Wazuh IDS |
| `01-rdp-bruteforce-script.png` | Fig 1 | Brute-force routine running against the victim |
| `02-credential-wordlists.png` | Fig 2 | Username and password lists used for the spray |
| `03-bruteforce-success.png` | Fig 3 | Script landing on the valid credential pair |
| `04-rdp-session.png` | Fig 4 | RDP session on the victim (`whoami` = Tien) |
| `05-credential-dumping.png` | Fig 5 | NTLM hashes dumped from memory |
| `06-hash-cracked.png` | Fig 6 | Administrator hash cracked offline |
| `07-ftp-exfiltration.png` | Fig 7 | Hash file pushed to the FTP server |
| `08-privilege-escalation.png` | Fig 8 | Adding the foothold account to Domain Admins |
| `09-payload-staging.png` | Fig 9 | Payload staged as `svchost.exe` in AppData |
| `10-payload-logic.png` | Fig 10 | What the payload does when it runs |
| `11-files-before.png` | Fig 11 | Target directory before execution |
| `12-files-after.png` | Fig 12 | Target directory after execution (locked) |
| `13-password-prompt.png` | Fig 13 | Password prompt on the locked files |
| `14-ransom-note.png` | Fig 14 | Ransom note dropped on the host |
| `15-rdp-external-dashboard.png` | Fig 15 | Wazuh: external RDP connections |
| `16-credential-dumping-dashboard.png` | Fig 16 | Wazuh: LSASS access events |
| `17-ftp-exfiltration-dashboard.png` | Fig 17 | Wazuh: FTP data transfers |
| `18-payload-processes.png` | Fig 18 | Wazuh: processes spawned by the payload |
| `19-payload-locking-files.png` | Fig 19 | Wazuh: archives created by the payload |

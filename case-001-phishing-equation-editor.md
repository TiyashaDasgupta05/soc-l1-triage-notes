# Case 001 - Phishing Attachment / Equation Editor Exploit
- Date: 2021-01-31
- Source: LetsDefend
- Severity: High

## Affected Entity
User / host / IP: Richard / RichardPRD (172.16.17.45) / richard@letsdefend.io

## Evidence
- What I checked: Email sender and attachment, endpoint process history, network history, terminal history
- IOCs found: Sender IP 49.234.43.39, C2 IP 5.135.143.133, JuicyPotato.exe MD5 808502752ca0492aca995e9b620d507b, EQNEDT32.EXE MD5 BFE93F50474FDB27D70C47326C8B6051
- Clicked / executed / successful login: Yes
- Timeline: Outlook.exe opened attachment, 16:15 EQNEDT32.EXE executed and connected to 5.135.143.133, 16:20 JuicyPotato.exe ran as NT Authority/System from C:/User/Public/

## Verdict
True Positive because: Attachment was opened, Equation Editor exploit executed, external C2 connection made at same minute, and privilege escalation to SYSTEM occurred via JuicyPotato.

## Action
Escalate / Close, block, purge, notify, monitor: Escalate, isolate RichardPRD, block 49.234.43.39 and 5.135.143.133, purge email from all mailboxes, reset Richard credentials, hunt for same hash/IPs on other hosts

## Lesson Learned
Checked wrong host Richard (172.16.17.89) instead of RichardPRD (172.16.17.45). Verify host by last login/activity date, not username alone. Process MD5 may not match attachment MD5. Correlate network connections at same minute as suspicious process.
- Score: 75%
- Time Taken: 1h 32m

# Case 003 - Password Stealer Detected
- Date: 2021-04-26
- Source: LetsDefend
- Severity: Medium

## Affected Entity
User / host / IP: Ellie / ellie@letsdefend.io

## Evidence
- What I checked: Mailbox attachment, LetsDefend Threat Intel, VirusTotal hash, Log Management for C2 access
- IOCs found: Attachment Ellie@letsdefend.io_63963965Application.HTML, MD5 bd05664f01205fa90774f42468a8743a, C2 tecyardit.com / 109.68.33.64
- Clicked / executed / successful login: No
- Threat Intel had no data for the hash. VirusTotal flagged file 29/61 malicious. No logs showing Ellie accessed the C2, attachment was not opened.

## Verdict
True Positive because: Malicious HTML attachment flagged by VirusTotal, delivered to user mailbox.

## Action
Escalate / Close, block, purge, notify, monitor: Delete email from mailbox, block C2 domain/IP, monitor user

## Lesson Learned
VirusTotal contacted domains may only show legitimate resources loaded by a phishing page. C2 may only be contacted after the victim submits the form, so sandbox behaviour alone may not reveal it.
- Score: 100%
- Time Taken: 51m

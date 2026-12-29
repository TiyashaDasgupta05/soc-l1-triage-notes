# Case 002 - Phishing Mail Detected - Internal to Internal
- Date: 2021-02-07
- Source: LetsDefend
- Severity: Medium

## Affected Entity
User / host / IP: Susie / 172.16.17.5 / susie@letsdefend.io, Sender John / 172.16.17.58 / john@letsdefend.io

## Evidence
- What I checked: Mailbox email content, sender IP ownership in Endpoint Security, Log Management
- IOCs found: None. SMTP 172.16.20.3, Subject: Meeting
- Clicked / executed / successful login: No
- Email sent 04:24:09 (+3), 06:54:09 local. No suspicious URLs or attachments, no urgency or credential request, sender IP matches John's host. No email logs in Log Management for 2021-02-07, verified via Mailbox.

## Verdict
False Positive because: Legitimate internal meeting request, sender not spoofed, no malicious content.

## Action
Escalate / Close, block, purge, notify, monitor: Close, no block/purge needed

## Lesson Learned
SMTP IP is the mail server, Sender IP is the user's device. Verify sender IP owner for internal-to-internal alerts. Log Management may not contain old email logs, use Mailbox as source.
- Score: 100%
- Time Taken: 52m

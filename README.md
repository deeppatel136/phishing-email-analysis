# Task 2: Phishing Email Sample & Threat Analysis

## Objective
Analyze a suspicious email sample (`Phishing Email.txt`) to identify social engineering tactics, header discrepancies, spoofed sender details, and malicious URLs or attachments.

## Tools Used
- **SentinelX AI (Local Instance):** Custom machine learning and heuristic threat detection platform used to evaluate email content, embedded URLs, and attachments for phishing indicators.
- **Email Header Analyzer:** Used to inspect routing headers (`Received`) and authentication records (`SPF`, `DKIM`, `DMARC`).

## Methodology
1. **Sample Acquisition:** Collected a suspicious email sample containing full raw headers and message body (`Phishing Email.txt`).
2. **Sender & Header Inspection:** Examined the `From`, `Reply-To`, and `Return-Path` fields alongside `Authentication-Results` (`SPF`, `DKIM`, `DMARC`) to detect domain spoofing and unauthorized mail servers.
3. **Link & Content Analysis:** Inspected embedded hyperlinks for domain mismatches or obfuscation, reviewed the body for urgent/threatening language and grammatical errors, and scanned the sample using SentinelX AI.

## Summary of Phishing Indicators Found

| Indicator Category | Observation in Sample | Threat / Security Risk |
| :--- | :--- | :--- |
| **Spoofed Sender & Domain** | Display name impersonates a trusted organization, while the actual `From` / `Return-Path` domain is external or lookalike (`[Replace with domain from sample]`). | Deceives recipients into trusting an unauthorized sender. |
| **Header Authentication** | `SPF`, `DKIM`, or `DMARC` checks failed or were missing in `Authentication-Results`. | Indicates the sending mail server is not authorized to send email on behalf of the claimed domain. |
| **Mismatched / Suspicious URLs** | Visible link text differs from the actual destination URL (`[Replace with URL observation]`). | Redirects victims to a credential-harvesting site or malicious payload. |
| **Social Engineering Triggers** | Urgent or threatening language pressuring immediate action (`[Replace with phrase from sample]`). | Creates panic to bypass critical thinking and prompt hasty clicks. |
| **Grammar & Formatting** | Generic greeting and noticeable spelling or grammatical inconsistencies. | Common trait of mass-distributed phishing campaigns. |
| **SentinelX AI Verdict** | Flagged as **High Risk / Phishing** based on combined heuristic URL checks and ML classification. | Automated analysis confirms multiple overlapping phishing traits. |

## Repository Files
- `Phishing Email.txt` — Sanitized phishing email sample analyzed during this task.
- `README.md` — Documentation of methodology, phishing indicators, and remediation steps.
  

## Recommended Remediation
- Block the sender address, sending domain, and embedded malicious URLs at the email gateway and web proxy.
- Report the message to the security team and delete it from the inbox without clicking links or downloading attachments.

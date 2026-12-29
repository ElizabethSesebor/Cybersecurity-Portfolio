# Incident Response Case Study: Detecting & Remediating a "ClickFix" PowerShell Infostealer Attack


## Executive Summary

• Incident Type: Social Engineering ("ClickFix" Fake CAPTCHA) -> PowerShell Execution -> Infostealer & Persistence Malware (Trojan.FakeGoogleJS)
• Initial Vector: Malicious job application link on LinkedIn redirecting to a spoofed Cloudflare verification page
• Impact: Unauthorized session hijacking across LinkedIn, job portals (Curatrain), and AI productivity tools (Claude), resulting in unauthorized subscription charges and an automated platform ban
• Outcome: Full host containment, manual persistence removal, browser session sanitization, multi-engine malware eradication, and account recovery—completed without wiping the OS or losing local work data

## 1. Incident Timeline & Initial Compromise


### Phase 1: Initial Access (Social Engineering / ClickFix)

While browsing job listings on LinkedIn, I clicked an external application link that redirected to a spoofed Cloudflare "Verify you are human" prompt. Instead of a standard CAPTCHA checkbox, the page instructed me to:
1. Open Windows Command Prompt / PowerShell.
2. Copy a pre-loaded command from the clipboard.
3. Paste and execute it in PowerShell.
Immediately upon pressing Enter, the system forced a reboot.
Technical Insight (MITRE ATT&CK): This technique—commonly tracked as ClickFix—bypasses browser download warnings by tricking the user into manually executing obfuscated PowerShell payloads (T1204.001 – User Execution: Malicious Link / T1059.001 – PowerShell).

### Phase 2: Post-Exploitation & Account Takeover

Within hours of the reboot, Indicators of Compromise (IoCs) appeared across multiple online accounts:
• LinkedIn: Rapid login notifications originating from an unfamiliar location (Delta State, Nigeria), followed by an unauthorized upgrade to LinkedIn Premium.
• Curatrain (Job Portal): Multiple unsolicited One-Time Password (OTP) emails triggered by automated credential-stuffing/login attempts.
• Claude (Anthropic): Sudden workspace suspension and subsequent permanent ban due to automated policy-violating activity executed via stolen session tokens.

## 2. Containment Strategy

To stop active command-and-control (C2) communication and prevent the attacker from capturing new credentials during recovery, I followed strict isolation protocols:
1. Host Network Isolation: Powered down the infected Windows host immediately and kept all network adapters disconnected throughout triage.
2. Out-of-Band Credential Rotation: Used a separate, clean mobile device (iPhone) to change passwords on primary email accounts, LinkedIn, job portals, and financial apps.
3. Session Token Revocation: Executed "Sign out of all devices" across compromised services to invalidate stolen browser session cookies, enabled Multi-Factor Authentication (2FA), and canceled the unauthorized LinkedIn Premium billing.

## 3. Forensic Triage & Eradication Walkthrough


### Step 1: Safe Mode Boot & Startup Inspection

I booted Windows into Safe Mode via Windows Recovery Environment (Shift + Restart -> Troubleshoot -> Startup Settings -> F4) to prevent non-essential third-party binaries and network drivers from loading.
• Action: Verified local user accounts on the login screen (USER and legitimate secondary profile torbo) and inspected shell:startup and shell:common startup directories.
• Finding: Startup folders contained only legitimate pre-existing software (Ollama, Send to OneNote).


### Step 2: Browser Session & Cache Sanitization

Because infostealers extract SQLite cookie databases and local storage tokens from Chromium-based browsers, I sanitized all browser profiles across both local Windows accounts (USER and torbo):
• Reset browser settings to default values to remove unauthorized extensions or proxy overrides.
• Cleared All Time cookies, site data, and cached files (Ctrl + Shift + Delete) to purge compromised session tokens.

### Step 3: Persistence Hunting in Windows Task Scheduler

After rebooting into normal mode (with Wi-Fi manually disabled), I inspected Task Scheduler (Task Scheduler Library) for scheduled persistence mechanisms.
• Finding: Identified two unauthorized scheduled tasks configured to execute every 4 hours daily:
	• update-S-1-... (Triggered at 1:56 AM daily, repeating every 04:00:00)
	• update-sys (Triggered at 2:53 AM daily, repeating every 04:00:00)
• Action: Deleted both malicious scheduled tasks while preserving legitimate system and application tasks (MicrosoftEdgeUpdate, OneDrive, ZoomUpdateTask, npcapwatchdog).


### Step 4: Offline Rootkit & Memory Scanning

To ensure no kernel-level rootkits or hidden binaries survived in memory, I initiated a Microsoft Defender Offline Scan (Windows Security -> Virus & threat protection -> Scan options -> Microsoft Defender Offline scan).
• Result: The system rebooted into the pre-OS recovery scanner and completed with zero active rootkit detections remaining.


### Step 5: Secondary Endpoint Scan & Payload Confirmation

Once reconnected to the network, I installed Malwarebytes to perform a deep heuristic scan for residual scripts or registry artifacts left behind by the PowerShell stager.
• Detection: Malwarebytes identified and quarantined 2 malicious artifacts classified as Trojan.FakeGoogleJS residing in a randomized local AppData directory:
	• C:\USERS\USER\APPDATA\LOCAL\XUHYZEZIPKZO
• Action: Quarantined both detections, restarted the endpoint, and verified clean system status.
<img width="1280" height="960" alt="WhatsApp Image 2026-11-29 at 10 19 29 PM" src="https://github.com/user-attachments/assets/3adce089-b707-4ed4-b4c4-37a30e7b09f4" />


## 4. Indicators of Compromise (IoCs)


Artifact Type	| Indicator / Value	| Context |
|--- | --- | --- |
| Malware Family | Trojan.FakeGoogleJS | JavaScript/PowerShell loader dropped via ClickFix |
| File Path	| C:\Users\USER\AppData\Local\xuhyzezipkzo	| Randomized staging directory in AppData\Local |
| Scheduled Task 1	| update-S-1-...	| Persistence task repeating every 4 hours |
| Scheduled Task 2	| update-sys	| Persistence task repeating every 4 hours |
| Network Activity	| Unauthorized LinkedIn login (Delta State, NG)	| Session hijacking / credential abuse post-compromise |


## 5. Lessons Learned & Defensive Recommendations

1. Never Execute Web-Prompted Shell Commands: Legitimate CAPTCHA providers (Cloudflare, Google reCAPTCHA) never ask users to open Win+R, cmd.exe, or powershell.exe.
2. Passwords Alone Do Not Stop Session Hijacking: When an infostealer compromises a host, changing passwords is insufficient unless active sessions are explicitly revoked ("Sign out of all devices").
3. Layered Remediation Works: Combining manual inspection (Task Scheduler + browser resets) with pre-boot scanning (Microsoft Defender Offline) and a second-opinion scanner (Malwarebytes) successfully eradicated both the persistence mechanism and the hidden AppData payload without requiring a destructive OS wipe.

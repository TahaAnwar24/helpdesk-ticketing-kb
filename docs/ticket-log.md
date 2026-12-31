# Ticket Log (`IT-1` – `IT-9`)

Summary of all 9 mock Tier 1/2 support tickets triaged, documented, and resolved in Jira Service Management.

| Ticket | Issue Summary | Priority | Status | Root Cause | Resolution | Escalation Criteria |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **IT-1** | Account Lockout (Active Directory) | High | Completed | Repeated failed sign-ins from stale cached credentials post-password change | Unlocked account in ADUC; advised user to clear saved passwords on mobile/browser/Wi-Fi | Escalate to Tier 2 / Security if locked out again within 30 minutes |
| **IT-2** | Network Printer Offline | Medium | Completed | Print spooler hung / stale IP port mapping | Restarted Print Spooler service, verified printer network connectivity, and ran test page | Escalate to Facilities / Hardware vendor if hardware fault or offline on network |
| **IT-3** | Wi-Fi DHCP Failure (`169.254.x.x` APIPA) | High | Completed | Device failed to obtain a valid DHCP lease | Forgot/reconnected Wi-Fi and ran `ipconfig /release` & `ipconfig /renew` to obtain valid IP | Escalate to Network Engineering if multiple users in the same room/VLAN fail |
| **IT-4** | Software Installation Error (Admin Privileges) | Low | Resolved | Standard user account lacked local admin rights | Verified software approval, elevated install via admin credentials, confirmed launch | Escalate to Software Packaging / IAM if license unavailable or app unapproved |
| **IT-5** | Application Crash on Launch | Medium | Completed | Corrupted local cache / outdated client version | Cleared app cache, repaired/updated application, verified clean startup | Escalate to Application Owner if crash persists across multiple devices |
| **IT-6** | Microsoft 365 / Google Workspace Access Issue | Medium | Resolved | Browser session mismatch / expired token | Cleared cached cookies/sessions, verified license assignment, tested in incognito | Escalate to IAM / Cloud Admin if license provisioning or SSO error occurs |
| **IT-7** | Classroom / Conference Room A/V No Signal | Highest | Completed | Incorrect HDMI/display input source selected | Reseated cable, verified input source and display settings, confirmed audio/video output | Escalate to A/V Systems Support if hardware/matrix switcher failure suspected |
| **IT-8** | MFA Device Reset | High | Resolved | User replaced phone without migrating authenticator app | Verified user identity, reset MFA registration, guided re-enrollment on new device | Escalate to Security / IAM if identity cannot be verified or suspicious activity noted |
| **IT-9** | Suspicious Phishing Email Report | Highest | Completed | Unsolicited phishing attempt flagged by user | Isolated message, verified sender headers, warned user not to click links/enter credentials | Escalate immediately to Security / SOC if user clicked link or entered credentials |

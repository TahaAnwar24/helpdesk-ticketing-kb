# SLA & Escalation Policy

Standardized response, resolution, and escalation guidelines applied to the `IT Service Desk` project.

## SLA Targets

| Priority | First Response Target | Resolution Target | Examples |
| :--- | :--- | :--- | :--- |
| **Highest** | 15 minutes | 2 hours | Live classroom/conference A/V outage, active phishing report |
| **High** | 1 hour | 8 hours | Account lockout, MFA reset, Wi-Fi DHCP/APIPA failure |
| **Medium** | 4 hours | 24 hours | Printer offline, app crash, M365/Workspace access issue |
| **Low** | 8 hours | 48 hours | Standard software installation request |

## Tier 1 to Tier 2 / Security Escalation Triggers
* **Security / SOC (Immediate):** Suspected phishing where a user clicked a link or entered credentials (`IT-9`), or repeated lockouts within 30 minutes indicating a possible brute-force attempt (`IT-1`).
* **Network Engineering:** Multiple users in the same room or VLAN receiving `169.254.x.x` (APIPA) addresses or losing connectivity simultaneously (`IT-3`).
* **IAM / Cloud Admin:** Missing M365/Workspace licenses, SSO/conditional access failures, or MFA resets where user identity cannot be verified through standard checks (`IT-6`, `IT-8`).
* **A/V or Hardware Support:** Physical hardware failure, dead display switcher, or printer hardware error after standard troubleshooting (`IT-2`, `IT-7`).

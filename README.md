# Edward S. | Infrastructure Security Engineer

25 years of experience hardening operating systems and locking down enterprise technologies, managing POA&Ms and risk matrices, and running vulnerability management under CIS, NIST and DISA STIG frameworks.

## Core skills

- Active Directory and Group Policy (GPO) hardening
- Security baselines: CIS, NIST, DISA STIG
- Vulnerability management with Tenable.sc and Tenable.io
- ServiceNow remediation workflows and POA&M reporting
- Windows, macOS and hybrid cloud security

## Copilot Cert Readiness & Hardening (updated every Thursday) - week of 12/03/2026

**Cert readiness (evidence-based)**
- AB-900: **27.9%** (14.5 / 53 skills; scored 11/25/2026)
- AB-650: next exam - readiness tracking starts after I pass AB-900

**Latest automated checks (12/03/2026): all 6 phases at 100%.** Laptop and home network: 61 of 61 checks passed (up from 97%, 58 of 60, on 11/30). Mobile phone: 10 of 10 checks passed.

**Layered hardening progress** - each layer follows a public guide (click to open); a script I wrote checks it and reports only what fails.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | My check script | 16/16 passed (12/03) |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same script + software inventory | 11/11 passed (12/03) |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Script checks connection and encrypted DNS; router checked by hand | 14/14 automated checks passed (12/03); router hardened by hand: public hotspot off, WPS, UPnP and port forwarding off, WPA3 security |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | My check script | 14/14 passed (12/03); every extension reviewed and approved |
| 5. Copilot configuration | [Data, Privacy, and Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy) / [Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/security-microsoft-copilot) | My hardening playbook v1.1 (checked 11/24/2026) | 6/6 automated checks passed (12/03); playbook 30.8% (4 of 13 controls, 11/24) |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | My phone check script, run twice; both runs must match | 10/10 passed (12/03); developer access turned off after each check |

**Shadow AI:** an automated twice-weekly review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** My check flagged browser extensions I had never reviewed. Now only extensions I chose remain, and every script I run is fingerprinted so any change is flagged before it runs.

*Method: a phase counts as complete only with dated evidence.*

## Claude Cert Readiness & Hardening (updated every Thursday) - week of 12/04/2026

**Cert readiness (evidence-based)**
- Claude Certified Architect - Foundations: **22.6%** (7.0 / 30 task statements; scored 11/21/2026)

**Latest mirror checks (12/04/2026): 5 of 6 mirror tests passed, both runs matching.** The last test is waiting on dated evidence.

**Layered hardening progress** - Claude mirrors each layer from the same public guide (click to open) and reports only from dated results of my own checks.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | Claude reads my dated check results and must reproduce the score | 16/16 reported (12/04); Claude confirmation in test |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same method | 11/11 reported (12/04); Claude confirmation in test |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Same method; router and Wi-Fi checked by hand | 14/14 reported (12/04); router and Wi-Fi hardened by hand |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | Same method | 14/14 reported (12/04); Claude confirmation in test |
| 5. Claude configuration | [How Anthropic protects the personal data of Claude users (Anthropic)](https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users) / [Model improvement privacy settings (Anthropic)](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings) | My Claude lockdown tracker (scored 12/04/2026) | Governance, guardrails and access controls in place; lockdown 44.0% (11 of 25 controls verified, 12/04/2026) |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | Same method | 10/10 reported (12/03); Claude confirmation in test |

**Shadow AI:** Claude runs under the same review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** Before Claude could report a score, it had to pass its mirror tests twice. One test stayed blocked until the evidence was in place: no evidence, no pass.

*Method: a phase counts as complete only with dated evidence.*

## Training in progress

- Microsoft Learn badge earned: Explore how Microsoft Copilot Chat works (Oct 2026)

## Open to

Senior Vulnerability Engineer, Infrastructure Security Engineer, Security Baseline Engineer and Infrastructure Security Architect roles. Remote, hybrid or on-site in Maryland, Virginia, Washington D.C. and Hanover, PA.

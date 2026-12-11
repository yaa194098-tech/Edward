# Edward S. | Infrastructure Security Engineer

25 years of experience hardening operating systems and locking down enterprise technologies, managing POA&Ms and risk matrices, and running vulnerability management under CIS, NIST and DISA STIG frameworks.

## Core skills

- Active Directory and Group Policy (GPO) hardening
- Security baselines: CIS, NIST, DISA STIG
- Vulnerability management with Tenable.sc and Tenable.io
- ServiceNow remediation workflows and POA&M reporting
- Windows, macOS and hybrid cloud security

## Copilot Cert Readiness & Hardening (updated every Thursday) - week of 12/11/2026

**Cert readiness (evidence-based)**
- AB-900: **27.9%** (14.5 / 53 skills; scored 11/25/2026)
- AB-650: next exam - readiness tracking starts after I pass AB-900

**Latest automated checks (12/11/2026): all 6 phases at 100%.** Laptop and home network: 61 of 61 checks passed. Mobile phone: 10 of 10 checks met (9 passed, 1 documented exception with owner approval and a review date).

**Layered hardening progress** - each layer follows a public guide (click to open); a script I wrote checks it and reports only what fails.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | My check script | 16/16 passed (12/11) |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same script + software inventory | 11/11 passed (12/11) |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Script checks connection and encrypted DNS; router checked by hand | 14/14 automated checks passed (12/11); router hardened by hand: public hotspot off, WPS, UPnP and port forwarding off, WPA3 security |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | My check script | 14/14 passed (12/11); every add-on reviewed and approved |
| 5. Copilot configuration | [Data, Privacy, and Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy) / [Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/security-microsoft-copilot) | My hardening playbook v1.1 (checked 11/24/2026) | 6/6 automated checks passed (12/11); playbook 30.8% (4 of 13 controls, 11/24) |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | My phone check script, run twice; both runs must match | 10/10 met (12/11): 9 passed, 1 documented exception; developer access turned off after each check |

**Shadow AI:** an automated weekly review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** A helper I had set to run in the background failed my own AI check, so I moved it to an on-demand run that starts only when I approve it.

*Method: a phase counts as complete only with dated evidence.*

## Claude Cert Readiness & Hardening (updated every Thursday) - week of 12/11/2026

**Cert readiness (evidence-based)**
- Claude Certified Architect - Foundations: **22.6%** (7.0 / 30 task statements; scored 11/21/2026)

**Latest mirror checks (12/11/2026): 20 of 20 mirror tests passed.** All 6 phases have a passing, dated result.

**Layered hardening progress** - Claude mirrors each layer from the same public guide (click to open) and reports only from dated results of my own checks.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | Claude reads my dated check results and must reproduce the score | 16/16 confirmed by Claude (12/11) |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same method | 11/11 confirmed by Claude (12/11) |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Same method; router and Wi-Fi checked by hand | 14/14 confirmed by Claude (12/11); router and Wi-Fi hardened by hand |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | Same method | 14/14 confirmed by Claude (12/11) |
| 5. Claude configuration | [How Anthropic protects the personal data of Claude users (Anthropic)](https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users) / [Model improvement privacy settings (Anthropic)](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings) | My Claude lockdown tracker (scored 12/11/2026) | Governance, guardrails and access controls in place; lockdown 52.0% (13 of 25 controls verified, 12/11/2026), up from 44.0% on 12/04 |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | Same method | 10/10 met (12/11): 9 passed, 1 documented exception; confirmed by Claude |

**Shadow AI:** Claude runs under the same review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** I reviewed Claude's privacy settings line by line and switched off what I do not need. An exception only counts when it is written down with an approval and a review date.

*Method: a phase counts as complete only with dated evidence.*

## Training in progress

- Microsoft Learn badge earned: Explore how Microsoft Copilot Chat works (Oct 2026)

## Open to

Senior Vulnerability Engineer, Infrastructure Security Engineer, Security Baseline Engineer and Infrastructure Security Architect roles. Remote, hybrid or on-site in Maryland, Virginia, Washington D.C. and Hanover, PA.

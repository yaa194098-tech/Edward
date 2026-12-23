# Edward S. | Infrastructure Security Engineer

25 years of experience hardening operating systems and locking down enterprise technologies, managing POA&Ms and risk matrices, and running vulnerability management under CIS, NIST and DISA STIG frameworks.

## Progress at a glance (updated every Thursday) - week of 12/23/2026

| AI tool | Tightening down the tool | Exam readiness |
|---|---|---|
| **Microsoft Copilot** | 30.8% (4 of 13 security controls done, 11/24/2026) | 27.9% weighted by exam area (14.5 of 53 points, 11/25/2026) |
| **Claude** | 88.0% (22 of 25 security controls verified, 12/15/2026) | 27.3% weighted by exam domain (8.5 of 30 points, 12/17/2026) |

*Tightening down the tool: the share of my security and privacy controls for that tool that are completed. Exam readiness: the share of the exam's topics I have hands-on evidence for. It is not a predicted exam score.*

## Core skills

- Active Directory and Group Policy (GPO) hardening
- Security baselines: CIS, NIST, DISA STIG
- Vulnerability management with Tenable.sc and Tenable.io
- ServiceNow remediation workflows and POA&M reporting
- Windows, macOS and hybrid cloud security

## Copilot Cert Readiness & Hardening (updated every Thursday) - week of 12/23/2026

**Cert readiness (evidence-based)**
- AB-900: **27.9%** weighted by exam area (14.5 of 53 points; scored 11/25/2026)
- AB-650: next exam - readiness tracking starts after I pass AB-900

**Latest automated checks: all 6 phases rechecked this week (12/22 and 12/23/2026), all at 100%.** Laptop and home network: 61 of 61 checks passed (12/22/2026). Mobile phone: 10 of 10 checks met (12/23/2026; 9 passed, 1 documented exception).

**Layered hardening progress** - each layer follows a public guide (click to open); a script I wrote checks it and reports only what fails.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | My check script | 16/16 passed (12/22) |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same script + software inventory | 11/11 passed (12/22) |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Script checks the connection; router checked by hand | 14/14 automated checks passed (12/22); router and Wi-Fi hardened by hand |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | My check script | 14/14 passed (12/22); every add-on reviewed and approved |
| 5. Copilot configuration | [Data, Privacy, and Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/microsoft-365-copilot-privacy) / [Security for Microsoft Copilot (Microsoft Learn)](https://learn.microsoft.com/en-us/microsoft-365/copilot/security-microsoft-copilot) | My hardening playbook v1.1 (checked 11/24/2026) | 6/6 automated checks passed (12/22); playbook 30.8% (4 of 13 controls done, 11/24); 7 custom skills added this week, each scored 90 or higher on two review runs (12/22) |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | My phone check script, run twice; both runs must match | 10/10 met (12/23): 9 passed, 1 documented exception |

**Shadow AI:** an automated weekly review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** Each AI tool must own its own checks. I found one tool's daily check relying on the other tool's result, removed that dependency everywhere it was written, and added a test so it cannot return.

*Method: a phase counts as complete only with dated evidence.*

## Claude Cert Readiness & Hardening (updated every Thursday) - week of 12/23/2026

**Cert readiness (evidence-based)**
- Claude Certified Architect - Foundations: **27.3%** weighted by exam domain (8.5 of 30 points; scored 12/17/2026)

**Latest mirror checks (12/23/2026): 18 of 20 mirror tests passed.** All 6 phases have a passing, dated result. 2 tests are flagged for follow-up: a device list to confirm and a readiness check due again.

**Layered hardening progress** - Claude mirrors each layer from the same public guide (click to open) and reports only from dated results of my own checks.

| Phase | Public guide used (click to open) | How it's checked | Status |
|---|---|---|---|
| 1. Laptop hardware | [Device Encryption in Windows (Microsoft)](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) / [Device Security in the Windows Security App (Microsoft)](https://support.microsoft.com/en-us/windows/security/windows-security/device-security-in-the-windows-security-app) | Claude reads my dated check results and must reproduce the score | 16/16 confirmed by Claude (12/22) |
| 2. Laptop software | [Secure Your Home Network with Windows (Microsoft)](https://www.microsoft.com/en-us/windows/learning-center/securing-your-home-network-windows) / [Protect Your Personal Information From Hackers and Scammers (FTC)](https://consumer.ftc.gov/articles/protect-your-personal-information-hackers-and-scammers) | Same method | 11/11 confirmed by Claude (12/22) |
| 3. Home network | [How To Secure Your Home Wi-Fi Network (FTC)](https://consumer.ftc.gov/articles/how-secure-your-home-wi-fi-network) / [Be safer over wireless connections (Microsoft)](https://support.microsoft.com/en-us/windows/security/be-safer-over-wireless-connections) / [Best Practices for Securing Your Home Network (NSA)](https://media.defense.gov/2023/Feb/22/2003165170/-1/-1/0/CSI_BEST_PRACTICES_FOR_SECURING_YOUR_HOME_NETWORK.PDF) | Same method; router and Wi-Fi checked by hand | 14/14 confirmed by Claude (12/22); router and Wi-Fi hardened by hand |
| 4. Browser | [Windows Security Baselines (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/security/operating-system-security/device-management/windows-security-configuration-framework/windows-security-baselines) | Same method | 14/14 confirmed by Claude (12/22) |
| 5. Claude configuration | [How Anthropic protects the personal data of Claude users (Anthropic)](https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users) / [Model improvement privacy settings (Anthropic)](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings) | My Claude lockdown tracker (scored 12/15/2026) | Governance, guardrails and access controls in place; lockdown 88.0% (22 of 25 controls verified, 12/15/2026) |
| 6. Mobile phone | Device security settings checked against my own 10-control checklist | Same method | 10/10 met (12/23): 9 passed, 1 documented exception; confirmed by Claude |

**Shadow AI:** Claude runs under the same review of AI apps and app access to my accounts. I approve every fix before it is made.

**This week's lesson:** Read all the evidence before naming a cause. A first diagnosis made from half the record was wrong; the full record gave the real cause and the right fix.

*Method: a phase counts as complete only with dated evidence.*

## Training in progress

- Microsoft Learn badge earned: Explore how Microsoft Copilot Chat works (Oct 2026)

## Open to

Senior Vulnerability Engineer, Infrastructure Security Engineer, Security Baseline Engineer and Infrastructure Security Architect roles. Remote, hybrid or on-site in Maryland, Virginia, Washington D.C. and Hanover, PA.

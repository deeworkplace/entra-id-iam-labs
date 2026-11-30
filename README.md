# Microsoft Entra ID IAM Labs

This repository documents my hands-on practice with Microsoft Entra ID and identity and access management (IAM). The labs focus on identity administration, access control, authentication, security monitoring, and tenant governance.

I use a Microsoft Entra tenant and test accounts to practice administrative tasks, explore security features, troubleshoot access, and document the results. Screenshots are redacted to remove tenant and personal identifiers.

## Completed Labs

16 labs are completed and documented. Each lab page includes the objective, steps performed, results, issues encountered, and screenshots.

| # | Lab | Area | Documentation |
| --- | --- | --- | --- |
| 01 | User Management | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/01-user-management.md) |
| 02 | Access Troubleshooting | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/02-access-troubleshooting.md) |
| 03 | User Offboarding | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/03-user-offboarding.md) |
| 04 | Password Reset and Account Recovery | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/04-role-based-access-control.md) |
| 05 | Role-Based Access Control (RBAC) | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/05-authentication-and-mfa.md) |
| 06 | Groups and Access Management | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/06-groups-and-access-management.md) |
| 07 | Guest Users and External Identities | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/07-password-reset-and-account-recovery.md) |
| 08 | Enterprise Applications and Single Sign-On (SSO) | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/08-sign-in-and-audit-logs.md) |
| 09 | Administrative Units and Delegated Administration | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/09-guest-users-and-external-identities.md) |
| 10 | Authentication and Multifactor Authentication (MFA) | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/10-enterprise-applications-sso.md) |
| 11 | Sign-in and Audit Logs | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/11-entra-id-sign-in-monitoring-incident-Investigation.md) |
| 12 | Entra ID Sign-in Monitoring, Incident Review, and Investigation | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/12-configure-company-branding.md) |
| 13 | Configure Company Branding | Tenant Administration and Governance | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/13-configure-manage-entra-roles.md) |
| 14 | Configure and Manage Entra Roles | Tenant Administration and Governance | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/14-administrative-units-delegated-administration.md) |
| 15 | Conditional Access Policies | Administrator MFA enforcement with live sign-in verification, legacy authentication blocking, trusted location conditions, Report-only mode, and policy troubleshooting | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/15-conditional-access-policies.md) |
| 16 | Privileged Identity Management (PIM) | Eligible role assignments, just-in-time activation, time-limited privileged access, assignment verification, and audit history | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/16-privileged-identity-management.md) | 
| 17 | Access Reviews | Configured a Microsoft Entra access review, assigned a named reviewer, reviewed group membership, submitted an approval, and verified the result and audit record. | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/lab-17-access-reviews.md) |

## Upcoming Labs

The next labs prioritize features available through the Microsoft Entra ID P2 trial. Licensing and feature availability are checked before each exercise and noted in the lab.

### Priority: Microsoft Entra ID P2 Features

| # | Topic | Focus |
| --- | --- | --- |
| 18 | Identity Protection | User risk, sign-in risk, risk detections, and investigation |
| 19 | Entitlement Management | Access packages, approval workflows, and expiration settings |

### Additional Identity Administration

| # | Topic | Focus |
| --- | --- | --- |
| 20 | Role Assignments and Permission Evaluation | Reviewing role scopes, permissions, and access behavior |
| 21 | Tenant-Wide Settings | Reviewing and configuring tenant-level administrative settings |

### Advanced and Extended Learning

| # | Topic | Focus |
| --- | --- | --- |
| 22 | Microsoft Graph PowerShell Automation | Automating user creation and offboarding |
| 23 | Custom Domain Configuration | Adding and verifying a custom domain and understanding user principal names (UPNs) |
| 24 | Hybrid Identity with Microsoft Entra Connect | Connecting on-premises Active Directory with Microsoft Entra ID (builds on lab 23 and my [Active Directory labs](https://github.com/deeworkplace/windows-server-active-directory-labs) |

## Skills Practiced

- Microsoft Entra ID user and group administration
- Identity and access management fundamentals
- Role-based access control (RBAC)
- Multifactor authentication (MFA)
- Password resets and account recovery
- Guest user and external identity management
- Enterprise application and SSO configuration
- Sign-in and audit log investigation
- Identity troubleshooting
- Administrative units and delegated administration
- Entra role assignment and administration
- Microsoft 365 tenant administration

## Tools and Environment

- Microsoft Entra admin center
- Microsoft 365 tenant
- Microsoft Entra ID P2 trial (features used are noted in each lab)
- Test user accounts and administrative roles
- Windows Server Active Directory lab environment (separate repository, linked above)

## Repository Structure

- `labs/`: lab documentation and step-by-step exercises
- `screenshots/`: screenshots showing configurations and results

## About This Project

This is an ongoing hands-on learning project focused on developing practical Microsoft Entra ID and IAM administration skills. The documentation reflects exercises completed in my own lab environment and is updated as additional labs are finished.

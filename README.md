# Microsoft Entra ID IAM Labs

This repository documents my hands-on practice with Microsoft Entra ID and identity and access management (IAM). The labs focus on identity administration, access control, authentication, security monitoring, and tenant governance.

I use a Microsoft Entra tenant and test accounts to practice administrative tasks, explore security features, troubleshoot access, and document the results. Screenshots are redacted to remove tenant and personal identifiers.

## Completed Labs

19 labs are completed and documented. Each lab page includes the objective, steps performed, results, issues encountered, and screenshots.

| # | Lab | Area | Documentation |
|---|---|---|---|
| 01 | User Management | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/01-user-management.md) |
| 02 | Access Troubleshooting | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/02-access-troubleshooting.md) |
| 03 | User Offboarding | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/03-user-offboarding.md) |
| 04 | Role-Based Access Control (RBAC) | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/04-role-based-access-control.md) |
| 05 | Authentication and Multifactor Authentication (MFA) | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/05-authentication-and-mfa.md) |
| 06 | Groups and Access Management | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/06-groups-and-access-management.md) |
| 07 | Password Reset and Account Recovery | User and Account Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/07-password-reset-and-account-recovery.md) |
| 08 | Sign-in and Audit Logs | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/08-sign-in-and-audit-logs.md) |
| 09 | Guest Users and External Identities | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/09-guest-users-and-external-identities.md) |
| 10 | Enterprise Applications and Single Sign-On (SSO) | Identity and Access Management | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/10-enterprise-applications-sso.md) |
| 11 | Entra ID Sign-in Monitoring, Incident Review, and Investigation | Authentication and Security | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/11-entra-id-sign-in-monitoring-incident-Investigation.md) |
| 12 | Configure Company Branding | Tenant Administration and Governance | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/12-configure-company-branding.md) |
| 13 | Configure and Manage Entra Roles | Tenant Administration and Governance | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/13-configure-manage-entra-roles.md) |
| 14 | Administrative Units and Delegated Administration | Tenant Administration and Governance | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/14-administrative-units-delegated-administration.md) |
| 15 | Conditional Access Policies | Administrator MFA enforcement with live sign-in verification, legacy authentication blocking, trusted location conditions, Report-only mode, and policy troubleshooting | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/15-conditional-access-policies.md) |
| 16 | Privileged Identity Management (PIM) | Eligible role assignments, just-in-time activation, time-limited privileged access, assignment verification, and audit history | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/16-privileged-identity-management.md) |
| 17 | Access Reviews | Access review configuration, reviewer assignment, group membership review, approval, and audit verification | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/lab-17-access-reviews.md) |
| 18 | Identity Protection | Identity risk reports, MFA registration review, legacy risk policy retirement, and Conditional Access limitations | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/18-identity-protection.md) |
| 19 | Risk-Based Conditional Access | Separate sign-in risk and user risk policies, MFA requirements, and Report-only evaluation | [View](https://github.com/deeworkplace/entra-id-iam-labs/blob/main/labs/19-risk-based-conditional-access.md) |

## Upcoming Labs

The remaining roadmap prioritizes Microsoft Entra ID P2 features while the trial is available. Licensing and tenant limitations will be documented where they affect an exercise.

### Priority 1: Microsoft Entra ID P2 Features

| # | Topic | Focus |
|---|---|---|
| 20 | Entitlement Management | Access packages, approval workflows, assignment policies, and expiration settings |

### Priority 2: Additional P2 Exercises

These exercises extend the Conditional Access and PIM labs already completed.

| Related Lab | Exercise | Focus |
|---|---|---|
| 21 | PIM for Groups | Eligible group membership, just-in-time activation, and time-limited access |

These exercises will be completed where trial licensing and tenant capabilities permit. Any limitations will be documented.

### Priority 3: Remaining IAM Administration Labs

| # | Topic | Focus |
|---|---|---|
| 22 | Role Assignments and Permission Evaluation | Reviewing role scopes, permissions, and access behavior |
| 23 | Tenant-Wide Settings | Reviewing and configuring tenant-level administrative settings |

### Advanced and Extended Learning

| # | Topic | Focus |
|---|---|---|
| 24 | Microsoft Graph PowerShell Automation | Automating user creation and offboarding |
| 25 | Custom Domain Configuration | Adding and verifying a custom domain and understanding user principal names (UPNs) |
| 26 | Hybrid Identity with Microsoft Entra Connect | Connecting on-premises Active Directory with Microsoft Entra ID; builds on my [Active Directory labs](https://github.com/deeworkplace/windows-server-active-directory-labs) |

## Skills Practiced

**Completed lab experience**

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
- Conditional Access policy configuration
- Risk-based Conditional Access
- Sign-in risk and user risk policy configuration
- Privileged Identity Management (PIM)
- Access reviews and access approval workflows
- Microsoft 365 tenant administration

**Upcoming areas of study**

- Entitlement Management and access packages
- PIM for Groups
- Role assignments and permission evaluation
- Tenant-wide settings
- Microsoft Graph PowerShell automation
- Custom domain configuration
- Hybrid identity administration

## Tools and Environment

- Microsoft Entra admin center
- Microsoft 365 tenant
- Microsoft Entra ID P2 30-day trial (used to explore premium identity security and governance features; licensing limitations are documented in relevant labs)
- Test user accounts and administrative roles
- Windows Server Active Directory lab environment ([separate repository](https://github.com/deeworkplace/windows-server-active-directory-labs))

## Repository Structure

- `labs/`: Lab documentation and step-by-step exercises
- `screenshots/`: Screenshots showing configurations and results

## About This Project

This is an ongoing hands-on learning project focused on developing practical Microsoft Entra ID and IAM administration skills. The documentation reflects exercises completed in my own lab environment and is updated as additional labs are finished.

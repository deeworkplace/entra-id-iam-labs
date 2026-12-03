
# Lab 18 – Microsoft Entra Identity Protection

## Overview

Explored Microsoft Entra Identity Protection using a Microsoft Entra ID P2 trial tenant. Reviewed identity risk reports, risk detections, and available policy areas to understand how Entra ID identifies and manages identity-based risks.

## Objectives

- Explore the Identity Protection dashboard.
- Understand identity risk concepts and risk reports.
- Review risky users and risky sign-ins.
- Examine risk detection reports.
- Review risky workload identities and risky agents.
- Explore available Identity Protection policies.
- Understand the transition from legacy risk policies to risk-based Conditional Access.

## Environment

- Microsoft Entra ID tenant: NorthStar Technology
- License: Microsoft Entra ID P2 trial
- Portal: Microsoft Entra admin center

## Activities Performed

### 1. Identity Protection Introduction

Reviewed the introductory walkthrough explaining Microsoft Entra ID Protection, identity risk, and risk reports.

![Identity Protection introduction](../screenshots/lab-18-identity-protection-introduction.jpg)

![Identity risk concept](../screenshots/lab-18-identity-protection-risk-concept.jpg)

![Identity Protection risk reports introduction](../screenshots/lab-18-identity-protection-risk-reports.jpg)

### 2. Identity Protection Dashboard

Reviewed the Identity Protection dashboard and its available reports and protection settings.

![Identity Protection dashboard](../screenshots/lab-18-identity-protection-dashboard.jpg)

### 3. Risky Users

Opened the Risky users report and reviewed the risk-level chart and available filters.

The report displayed a chart, but no individual user records were available for investigation.

![Risky users report](../screenshots/lab-18-identity-protection-risky-users-overview.jpg)

### 4. Risk Detections

Reviewed the Risk detections report.

The portal displayed:

> No risk events found.

No risk detection events were available for investigation in the test tenant.

![Risk detections report](../screenshots/lab-18-identity-protection-risk-detections-empty.jpg)

### 5. Risky Workload Identities

Reviewed the Risky workload identities report.

The portal displayed:

> No risky service principals found.

![Risky workload identities report](../screenshots/lab-18-identity-protection-risky-workload-identities-empty.jpg)

### 6. Risky Agents

Reviewed the Risky agents report.

The portal displayed:

> No risky agents identified.

![Risky agents report](../screenshots/lab-18-identity-protection-risky-agents-empty.jpg)

### 7. MFA Registration Policy

Reviewed the Multifactor authentication registration policy.

The displayed configuration included:

- Users: All users
- Control: Require Microsoft Entra ID multifactor authentication registration

No policy changes were made.

![MFA registration policy](../screenshots/lab-18-identity-protection-mfa-registration-policy.jpg)

### 8. Legacy Risk Policy Retirement

Reviewed the legacy User risk policy and Sign-in risk policy pages.

Microsoft displayed a retirement notice explaining that legacy risk policy settings can no longer be viewed or changed through those pages.

The portal directs administrators to create and enable replacement user-risk and sign-in-risk policies through Conditional Access.

![Legacy risk policy retirement notice](../screenshots/lab-18-identity-protection-legacy-risk-policy-retirement.jpg)

### 9. Risk-Based Conditional Access

Attempted to access the Conditional Access policy creation experience through Identity Protection and the direct Conditional Access Policies link.

The portal repeatedly returned to the Conditional Access introduction page instead of displaying the policy editor.

No new Conditional Access policies were created or enabled.

## Findings

- Identity Protection provides reports for investigating risky users, sign-ins, workload identities, agents, and risk detections.
- No risk detection events or risky workload identities were present in the test tenant during this exercise.
- The risky users report displayed a chart but did not provide individual user records.
- Legacy user risk and sign-in risk policy management has been retired.
- Risk-based policies are now managed through Conditional Access.
- The Conditional Access policy editor was not accessible through the attempted navigation during this exercise.

## Skills Practiced

- Navigating Microsoft Entra Identity Protection.
- Reviewing identity risk reports.
- Understanding user and sign-in risk.
- Examining workload identity risk.
- Reviewing MFA registration requirements.
- Understanding the transition from legacy risk policies to Conditional Access.

## Limitations

No risky sign-ins, risk detections, or risky workload identities were available in the test tenant. No artificial risk events were generated, and no protection policies were changed.

Risk-based Conditional Access configuration remains a supplementary exercise to revisit if the policy editor becomes accessible.

## Key Takeaway

Microsoft Entra Identity Protection provides visibility into identity-related risks and supports investigation and remediation. Reviewing the available reports and understanding the transition to risk-based Conditional Access are important parts of identity and access management.


# Lab 15 – Configure Conditional Access Policies

## Overview

This lab focused on configuring Microsoft Entra Conditional Access policies to manage access based on administrator roles, authentication methods, legacy client applications, and sign-in locations.

A dedicated emergency access administrator account was created and excluded from the policies to reduce the risk of administrative lockout.

Three Conditional Access policies were configured. The administrator MFA policy was enabled and verified through a successful live sign-in. The legacy authentication and trusted location policies remain in Report-only mode for evaluation.

## Objectives

- Create a dedicated emergency access administrator account.
- Configure Conditional Access policies for administrator MFA.
- Identify legacy authentication clients.
- Configure a named location.
- Apply location-based access conditions.
- Evaluate policies using Report-only mode.
- Simulate policy behavior using the What If tool.
- Verify administrator MFA enforcement through live sign-in logs.

## Tasks Performed

### 1. Emergency Access Account

Created a separate cloud-only administrator account and assigned it the Global Administrator role.

The account was excluded from the Conditional Access policies configured in this lab to maintain an emergency access option during policy testing.

![Emergency access account](../screenshots/lab-15-emergency-access-account-created.jpg)

![Emergency access Global Administrator role](../screenshots/lab-15-emergency-access-global-admin-role.jpg)

### 2. Security Defaults

Reviewed the tenant's Security Defaults configuration.

Disabled Security Defaults to allow Conditional Access policies to be configured and tested in the lab environment.

![Security Defaults disabled](../screenshots/lab-15-security-defaults-disabled.jpg)

### 3. CA001 – Require MFA for Administrators

Created a Conditional Access policy to require multifactor authentication for users assigned the Global Administrator directory role.

Configuration:

- Included the Global Administrator directory role.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Configured the grant control to require multifactor authentication.
- Initially used Report-only mode to evaluate the policy.
- Subsequently enabled the policy for live enforcement.

![Global Administrator included](../screenshots/lab-15-ca001-admin-mfa-included-role.jpg)

![Emergency account excluded](../screenshots/lab-15-ca001-admin-mfa-excluded-account.jpg)

![Target resources](../screenshots/lab-15-ca001-admin-mfa-target-resources.jpg)

![MFA grant control](../screenshots/lab-15-ca001-admin-mfa-grant-control.jpg)

![CA001 policy overview](../screenshots/lab-15-ca001-policy-overview.jpg)

### 4. CA001 – What If Evaluation

Used the Conditional Access What If tool to simulate a sign-in for the Global Administrator account.

The evaluation identified CA001 and displayed the multifactor authentication requirement in Report-only mode.

Initial sign-in log checks showed Not applicable under the Conditional Access tab. The Report-only results identified the configured policy, but did not demonstrate actual enforcement.

![What If evaluation](../screenshots/lab-15-ca001-what-if-results.jpg)

### 5. CA001 – Live Sign-in Verification

Changed CA001 from Report-only to On and performed a fresh sign-in using the regular Global Administrator account.

Completed the authentication process using Microsoft Authenticator and reviewed the corresponding event in Microsoft Entra ID sign-in logs.

The Conditional Access tab confirmed:

- Policy: CA001 - Require MFA for Administrators
- Policy state: On
- Sign-in status: Success
- Conditional Access result: Success

This verified that the administrator MFA policy was successfully evaluated and enforced during a live sign-in.

![CA001 policy enabled](../screenshots/lab-15-ca001-admin-mfa-enforced.jpg)

![CA001 live sign-in success](../screenshots/lab-15-ca001-live-sign-in-success.jpg)

### 6. CA002 – Block Legacy Authentication

Created a Conditional Access policy to identify and evaluate legacy authentication client types.

Configuration:

- Included all users.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Selected Exchange ActiveSync clients and Other clients.
- Configured the grant control to Block access.
- Set the policy to Report-only.

The policy remains in Report-only mode. Its blocking behavior has not been enabled or verified through an enforced sign-in.

![CA002 user scope](../screenshots/lab-15-ca002-legacy-auth-user-scope.jpg)

![CA002 client apps](../screenshots/lab-15-ca002-legacy-client-apps.jpg)

![CA002 target resources](../screenshots/lab-15-ca002-legacy-target-resources.jpg)

![CA002 block access](../screenshots/lab-15-ca002-block-access-control.jpg)

![CA002 policy overview](../screenshots/lab-15-ca002-policy-overview.jpg)

### 7. CA003 – Monitor Trusted Location

Created a named location using the United States as the country/region, with country determination based on IP address.

Configured a Conditional Access policy with the following settings:

- Included all users.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Included any location.
- Excluded the NorthStar - Trusted Countries named location.
- Configured the grant control to Block access.
- Set the policy to Report-only.

The policy is designed to evaluate sign-ins originating outside the configured trusted location. It remains in Report-only mode and does not actively block access.

![Named location](../screenshots/lab-15-ca003-named-location-created.jpg)

![CA003 location condition](../screenshots/lab-15-ca003-location-condition.jpg)

![CA003 block access](../screenshots/lab-15-ca003-block-access-control.jpg)

![CA003 policy overview](../screenshots/lab-15-ca003-policy-overview.jpg)

## Results

Configured three Conditional Access policies with different enforcement states.

| Policy | Purpose | Final State |
|---|---|---|
| CA001 - Require MFA for Administrators | Require MFA for Global Administrators | On - Live sign-in verified |
| CA002 - Block Legacy Authentication | Evaluate legacy authentication clients | Report-only |
| CA003 - Monitor Trusted Location | Evaluate sign-ins outside the trusted U.S. location | Report-only |

CA001 was successfully enabled and verified through Microsoft Entra ID sign-in logs. CA002 and CA003 remain in Report-only mode for evaluation without enforcing access restrictions.

## Key Takeaways

- Conditional Access policies can target specific directory roles and user populations.
- Emergency access accounts should be considered when designing policy exclusions.
- Legacy authentication can be identified through client application conditions.
- Named locations can be used to evaluate sign-in locations.
- Report-only mode allows administrators to evaluate policies before enforcement.
- The What If tool helps simulate policy behavior before deployment.
- Sign-in logs provide visibility into policy evaluation and enforcement.
- Testing policies before enabling them helps reduce the risk of unintended access restrictions.

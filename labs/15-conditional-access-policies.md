# Lab 15 – Configure Conditional Access Policies

## Overview

This lab focused on configuring Microsoft Entra Conditional Access policies to demonstrate how access controls can be applied to administrator accounts, legacy authentication clients, and sign-in locations.

A dedicated emergency access administrator account was created and excluded from the policies to reduce the risk of administrative lockout.

## Objectives

- Create an emergency access administrator account.
- Configure Conditional Access policies for administrator MFA.
- Identify legacy authentication clients.
- Configure a named location.
- Configure location-based access controls.
- Use Report-only mode to evaluate policy configurations.
- Test policy behavior using the What If tool.

## Tasks Performed

### 1. Emergency Access Account

Created a separate cloud-only administrator account and assigned the Global Administrator role.

The account was excluded from the Conditional Access policies used in this lab.

![Emergency access account](../screenshots/lab-15-emergency-access-account-created.jpg)

![Emergency access Global Administrator role](../screenshots/lab-15-emergency-access-global-admin-role.jpg)

### 2. Security Defaults

Reviewed the tenant's Security Defaults configuration.

Disabled Security Defaults to allow Conditional Access policies to be configured in the lab environment.

![Security Defaults disabled](../screenshots/lab-15-security-defaults-disabled.jpg)

### 3. CA001 – Require MFA for Administrators

Created a Conditional Access policy with the following configuration:

- Included the Global Administrator directory role.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Configured the grant control to require multifactor authentication.
- Set the policy to Report-only.

![Global Administrator included](../screenshots/lab-15-ca001-admin-mfa-included-role.jpg)

![Emergency account excluded](../screenshots/lab-15-ca001-admin-mfa-excluded-account.jpg)

![Target resources](../screenshots/lab-15-ca001-admin-mfa-target-resources.jpg)

![MFA grant control](../screenshots/lab-15-ca001-admin-mfa-grant-control.jpg)

![CA001 policy overview](../screenshots/lab-15-ca001-policy-overview.jpg)

### 4. CA001 – What If Evaluation

Used the What If tool to simulate a sign-in for the Global Administrator account.

The evaluation identified CA001 and displayed the multifactor authentication requirement in Report-only mode.

The live sign-in logs inspected during the lab showed Not applicable. A successful live evaluation was not confirmed.

![What If evaluation](../screenshots/lab-15-ca001-what-if-results.jpg)

### 5. CA002 – Block Legacy Authentication

Created a policy to identify legacy authentication client types.

Configuration:

- Included all users.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Selected Exchange ActiveSync clients and Other clients.
- Configured the grant control to Block access.
- Set the policy to Report-only.

![CA002 user scope](../screenshots/lab-15-ca002-legacy-auth-user-scope.jpg)

![CA002 client apps](../screenshots/lab-15-ca002-legacy-client-apps.jpg)

![CA002 target resources](../screenshots/lab-15-ca002-legacy-target-resources.jpg)

![CA002 block access](../screenshots/lab-15-ca002-block-access-control.jpg)

![CA002 policy overview](../screenshots/lab-15-ca002-policy-overview.jpg)

### 6. CA003 – Monitor Trusted Location

Created a named location using the United States as the country/region, determined by IP address.

Configured a Conditional Access policy with the following settings:

- Included all users.
- Excluded the Emergency Access Admin account.
- Targeted all resources.
- Included any location.
- Excluded the NorthStar - Trusted Countries named location.
- Configured the grant control to Block access.
- Set the policy to Report-only.

![Named location](../screenshots/lab-15-ca003-named-location-created.jpg)

![CA003 location condition](../screenshots/lab-15-ca003-location-condition.jpg)

![CA003 block access](../screenshots/lab-15-ca003-block-access-control.jpg)

![CA003 policy overview](../screenshots/lab-15-ca003-policy-overview.jpg)

## Results

Successfully configured three Conditional Access policies:

1. CA001 – Require MFA for Administrators
2. CA002 – Block Legacy Authentication
3. CA003 – Monitor Trusted Location

All three policies were saved in Report-only mode. The What If tool identified CA001 during simulation.

Live sign-in evaluation was not fully confirmed during this exercise.

## Key Takeaways

- Conditional Access policies can target specific directory roles and user populations.
- Emergency access accounts should be considered when designing policy exclusions.
- Legacy authentication can be identified through client app conditions.
- Named locations can be used as conditions in Conditional Access policies.
- Report-only mode allows policy evaluation without enforcing access restrictions.
- The What If tool helps administrators simulate policy behavior before enforcement.


# Lab 19 – Risk-Based Conditional Access

## Overview

Created two Conditional Access policies to explore how Microsoft Entra ID uses sign-in risk and user risk to protect organizational resources.

The policies were configured in Report-only mode so their impact could be evaluated without enforcing access restrictions.

## Policy 1: Sign-in Risk

**Policy name:** `CA002 - Sign-in Risk - Require MFA`

Configured the policy to evaluate sign-in attempts classified as Medium or High risk.

![Sign-in Risk Conditional Access Policy](../screenshots/lab-19-risk-based-ca-sign-in-risk-policy.jpg)

| Setting | Configuration |
|---|---|
| Users | Specific test user |
| Excluded identities | Emergency access account |
| Target resources | All resources |
| Sign-in risk | Medium and High |
| Grant control | Require multifactor authentication |
| Policy state | Report-only |

This policy is intended to add an additional authentication requirement when Microsoft Entra ID detects a potentially risky sign-in.

## Policy 2: User Risk

**Policy name:** `CA003 - User Risk - Require MFA`

Created a separate policy to evaluate accounts classified as High user risk.

![User Risk Conditional Access Policy](../screenshots/lab-19-risk-based-ca-user-risk-policy.jpg)

| Setting | Configuration |
|---|---|
| Users | Specific test user |
| Excluded identities | Emergency access account |
| Target resources | All resources |
| User risk | High |
| Grant control | Require multifactor authentication |
| Policy state | Report-only |

This policy is intended to provide additional protection when an account is identified as potentially compromised.

## What I Learned

- Sign-in risk evaluates the risk associated with an individual authentication attempt.
- User risk evaluates the likelihood that an account has been compromised.
- These conditions are configured in separate Conditional Access policies.
- Report-only mode allows administrators to evaluate policy impact before enforcement.
- Risk-based policies can add authentication requirements based on the risk detected by Microsoft Entra ID.

## Notes

Both policies were created and saved successfully in Report-only mode.

The Require risk remediation grant control was not configured for the user risk policy. The policy was saved with multifactor authentication instead.

No actual risk events were generated during this exercise, so policy behavior was not validated against a real risky sign-in or compromised account.

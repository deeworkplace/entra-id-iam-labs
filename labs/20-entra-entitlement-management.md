# Lab 20 – Microsoft Entra Entitlement Management

## Objective

Create an access package to organize and manage access to resources within the NorthStar Technology tenant.

## Configuration

- Created an access package named **NorthStar Marketing Access Package**.
- Used the existing **General** catalog.
- Added the **Marketing** security group as a resource.
- Configured the resource role as **Member**.
- Configured the Initial Policy to allow directory members (excluding guests) to request access.
- Enabled requestor justification.
- Set assignments to expire after 30 days.
- Left access reviews and extensions unconfigured.

## Access Package Overview

The access package was created successfully with the Marketing group configured as its resource.

![Access package overview](../screenshots/lab20-access-package-overview.jpg)

## User Assignment

Successfully assigned **Adele Vance** to the NorthStar Marketing Access Package using the Initial Policy.

![Adele Vance access package assignment](../screenshots/lab20-adele-access-package-assignment.jpg)

## Licensing Limitations

Some advanced Entitlement Management features, including approval workflows and custom extensions, required a Microsoft Entra ID Governance subscription in this environment. These features were not enabled.

## Outcome

Successfully created an access package, added a group resource, configured an access policy, and assigned a user to the package.

This lab provided hands-on experience with using access packages to organize resource access and manage time-limited assignments in Microsoft Entra ID.

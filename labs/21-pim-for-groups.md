# Lab 21 – Microsoft Entra Privileged Identity Management (PIM) for Groups

## Objective 

Configure time-limited eligible membership for an existing Microsoft Entra security group using Privileged Identity Management (PIM).

## Environment

- Tenant: NorthStar Technology
- Group: Marketing
- User: Adele Vance

## Configuration

- Opened Privileged Identity Management and selected the existing Marketing group.
- Navigated to Assignments (Preview).
- Created an eligible membership assignment for Adele Vance.
- Selected the Member role.
- Configured a one-hour assignment duration after the portal rejected the longer requested duration.
- Added a justification:

  `Temporary eligible membership for NorthStar Marketing PIM lab.`

## Verification

Verified the assignment under Eligible assignments.

The assignment was configured as eligible rather than permanent membership, with a defined expiration time.

![PIM eligible group assignment](../screenshots/lab21-pim-group-eligible-assignment.jpg)

## Outcome

Successfully created a time-limited eligible membership assignment for Adele Vance in the Marketing group.

This lab provided hands-on experience with managing group membership through PIM and applying time restrictions to eligible access.

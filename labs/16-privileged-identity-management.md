
# Lab 16 – Privileged Identity Management (PIM)

## Objective
Configure Microsoft Entra Privileged Identity Management (PIM) to provide time-limited, just-in-time access to a privileged directory role. Create an eligible role assignment, activate the role, and review the assignment audit history.

## Environment
- Microsoft Entra ID
- Microsoft Entra ID P2 trial
- NorthStar Technology tenant
- Test user: Chris Green
- Role: User Administrator

## Tasks Performed

### 1. Explore Privileged Identity Management

Opened Microsoft Entra Privileged Identity Management and reviewed the available functions for managing privileged role assignments, activating eligible roles, approving requests, and auditing activity.

![PIM quickstart overview](../screenshots/lab-16-pim-quickstart-overview.jpg)

![Available directory roles](../screenshots/lab-16-pim-available-roles.jpg)

### 2. Create an Eligible Role Assignment

Created an eligible User Administrator assignment for Chris Green.

Configuration:
- Member: Chris Green
- Role: User Administrator
- Resource: NorthStar Technology
- Resource type: Directory
- Scope: Directory
- Assignment type: Eligible
- Eligibility duration: November 29, 2026 – November 29, 2027

The assignment was configured as eligible rather than permanently active, allowing the user to activate the role when administrative access is required.

![Eligible assignment details](../screenshots/lab-16-pim-eligible-assignment-details.jpg)

![Eligible assignment duration](../screenshots/lab-16-pim-eligible-assignment-duration.jpg)

### 3. Verify the Eligible Assignment

Refreshed the role assignment list and confirmed that Chris Green appeared under Eligible assignments.

![Eligible assignment verified](../screenshots/lab-16-pim-eligible-assignment-verified.jpg)

Signed in as Chris Green and confirmed that the User Administrator role appeared under Eligible assignments.

![Eligible role visible to test user](../screenshots/lab-16-pim-eligible-role-visible.jpg)

### 4. Activate the Eligible Role

Signed in as Chris Green and initiated just-in-time activation of the eligible User Administrator role.

Activation configuration:
- Role: User Administrator
- Activation duration: 8 hours
- Justification: Testing just-in-time privileged role activation for Lab 16.

![PIM activation request](../screenshots/lab-16-pim-activation-request.jpg)

### 5. Verify the Active Assignment

After activation, confirmed that the Directory-scoped User Administrator assignment appeared under Active assignments with an expiration time reflecting the selected eight-hour duration.

The existing User Administrator assignment scoped to the IT Department Administrative Unit was separate and was not modified.

![Active assignment verified](../screenshots/lab-16-pim-active-assignment-verified.jpg)

### 6. Review PIM Audit History

Reviewed the PIM audit history and confirmed the eligible assignment request and completion events for Chris Green.

The activation event was not visible in the audit history view during this exercise.

![PIM eligible assignment audit history](../screenshots/lab-16-pim-audit-eligible-assignment.jpg)

## Key Takeaways

- PIM supports eligible role assignments for just-in-time administrative access.
- Eligible assignments can have a defined start and end date.
- Users can activate eligible roles when privileged access is needed.
- Activation duration can limit how long elevated permissions remain active.
- PIM audit history provides visibility into role assignment activity.
- Separating eligible access from permanent active assignments helps reduce standing administrative privileges.

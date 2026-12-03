
# Lab 17 – Microsoft Entra ID Access Reviews

## Objective

Configure an access review in Microsoft Entra ID to verify whether a user still requires membership in a group. Assign a reviewer, submit an access decision, and verify the result and audit record.

## Environment

- **Tenant:** NorthStar Technology
- **Resource:** Marketing Group
- **Test user:** Chris Green
- **Reviewer:** Global Administrator account
- **Feature:** Microsoft Entra ID Governance – Access Reviews

## Configuration

Created a one-time access review with the following settings:

| Setting | Configuration |
| :--- | :--- |
| Review name | NorthStar Marketing Group Access Review |
| Resource type | Teams + groups |
| Selected resource | Marketing Group |
| Review scope | All users |
| Reviewer | Specifically assigned Global Administrator |
| Recurrence | One time |
| Duration | 14 days |
| Start date | November 29, 2026 |
| End date | December 14, 2026 |
| Auto-apply results | Off |
| If reviewers don't respond | No change |
| Decision helpers | Disabled |
| Require justification | Enabled |
| Email notifications | Enabled |
| Reminders | Enabled |

## Implementation

### 1. Create the Access Review

Selected the Resource review template and configured Marketing Group as the resource.

Configured the review to include all users in the group.

![Access review template selection](../screenshots/lab-17-access-review-template-selection.jpg)

![Marketing Group selected](../screenshots/lab-17-access-review-group-selected.jpg)

![Review scope](../screenshots/lab-17-access-review-user-scope.jpg)

### 2. Assign a Reviewer

Initially, the review was configured to use group owners. However, the reviewer list displayed Resource owners without a populated User Principal Name, and the review did not provide a usable reviewer task.

The original review was deleted and recreated with a specifically assigned Global Administrator account using the Users or groups selection.

This resolved the reviewer assignment issue.

![Reviewer selected](../screenshots/lab-17-access-review-reviewer-selected.jpg)

### 3. Configure Review Settings

Configured the review to require justification for decisions, send email notifications, and issue reminders.

Automatic application of results was disabled, and no action was configured for reviewers who did not respond.

![Access review settings](../screenshots/lab-17-access-review-settings.jpg)

### 4. Verify the Review and Reviewer Task

After creation, verified that the Global Administrator account appeared as the assigned reviewer.

Opened Microsoft My Access using the assigned reviewer account and confirmed that the review task was available.

![Reviewer task visible in My Access](../screenshots/lab-17-access-review-reviewer-task-visible.jpg)

### 5. Submit an Access Decision

Opened the review task and examined Chris Green's group membership.

Selected **Approve** and provided the following justification:

> Chris Green's access to Marketing Group is approved for this lab because continued membership is required for the test scenario.

Submitted the decision through Microsoft My Access.

![Approval pending submission](../screenshots/lab-17-access-review-approval-pending.jpg)

![Approval submitted](../screenshots/lab-17-access-review-approval-submitted.jpg)

### 6. Verify the Final Result

Returned to Microsoft Entra admin center and checked the Results page.

Confirmed that Chris Green's outcome changed from Not reviewed to Approved.

**Reviewer confirmation – Microsoft My Access**

![Approval submitted by reviewer](../screenshots/lab-17-access-review-approved-result.jpg)

**Administrator verification – Microsoft Entra admin center**

![Final approved access review result](../screenshots/lab-17-access-review-final-results.jpg)

### 7. Verify the Audit Record

Opened the approval event in the review's Audit logs in Microsoft Entra Admin Center and verified that the approval was recorded.

![Access review approval audit event](../screenshots/lab-17-access-review-approval-audit.jpg)

## Key Concepts Learned

- **Access Reviews:** Periodically verify whether users still require access to groups and resources.
- **Reviewer Assignment:** Reviews can use group owners or specifically assigned users as reviewers.
- **Approve:** Confirms that a user should retain existing access.
- **Deny:** Indicates that a user should no longer retain access.
- **Justification:** Records the reviewer's reason for an access decision.
- **Audit Logs:** Provide a record of review-related activity and decisions.
- **Auto-apply:** Controls whether review results are automatically applied to the resource.

## Outcome

Successfully created and activated an access review for Marketing Group, assigned a named reviewer, submitted an approval for Chris Green, and verified the Approved result and corresponding audit event.

Automatic application of results remained disabled.

## Practical IAM Relevance

Access reviews help organizations maintain least-privilege access by identifying users who no longer need membership in groups or access to organizational resources.

IAM administrators use access reviews to support periodic access certification, reduce unnecessary permissions, and maintain an audit trail of access decisions.

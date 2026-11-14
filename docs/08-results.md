# Results

## Outcome

- **148 existing users** tagged `salesforceAccess = Yes` in six batches, each batch verified in the run table before the next. After the last batch the `App - Salesforce` group held every one of them (plus earlier pilot users, an administrator and a service account).
- **21 department and division groups** were removed from the Salesforce app assignments, smallest first, with the Salesforce admin checking after each stage. Three further legacy assignments (a manual role group, an empty division group and a test group) were also removed.
- **No account was deactivated and no profile changed** during the bulk migration. The only deactivation happened early in testing (see [validation](03-validation-and-pilots.md)) and led to the Convert assignments step.
- Salesforce now lists five group assignments: the new baseline group, two external-user groups and two contractor groups.
- **New hires** are covered: the onboarding request records the answer, Workflows writes it to the user, and the group rule does the rest.

## What did not change

Provisioning settings (Create Users on, Update User Attributes off, Deactivate Users on, Sync Password off), the Salesforce admin's ownership of roles and permission sets, and the existing onboarding flow structure.

## Remaining follow-ups

- Confirm the "No" path on a new-hire ticket (the "Yes" path was tested).
- Check the first real new hires after go-live.
- Resolve a failing Slack notification step on the account creation subflow ("Channel not found").
- Delete legacy groups that no longer have any app assignments, after a cooling-off period.
- Review whether the two contractor groups are still needed.

# New-hire integration

Status: **implemented and tested.**

## Data path

```
Jira ticket field "Salesforce Access Required" (Yes/No, required on the form)
  -> Okta Workflows: inbound ticket flow, Jira New Request trigger
       (field ticked under the trigger's Options)
  -> Tables, Create Row: column salesforce_access_required
       in the onboarding Flow State table
  -> Account creation subflow: Read Row -> Okta Create User
       salesforceAccess <- salesforce_access_required
  -> group rule adds the user to App - Salesforce
```

The scheduler hands the creation flow only a `row_ID`, so the Flow State table is the hand-off. No new onboarding flow was created. The table is normally empty: a row is deleted after the user is activated and logged to the history table.

## Changes made

![The required Salesforce Access Required field on the Jira onboarding form](images/04-jira-form-salesforce-field.png)

![Create User in the account creation subflow, fed from the Flow State row](images/10-create-user-mapping.png)

1. Jira: single-select field (Yes/No), required on the request form, on the screen and the issue layout.
2. Inbound flow: tick the field on the New Request card, add a `salesforce_access_required` text column to the Flow State table, map the field into Create Row. The field is also shown in the child ticket's description.
3. Account creation subflow: tick Salesforce Access on the Create User card and map it from the Read Row output.
4. Flow Version History was named before each change so it could be restored.

## Tests

| Case | Result |
|---|---|
| Ticket with Salesforce = Yes | Row created with `Yes`; Create User set `salesforceAccess = Yes`; user lands in `App - Salesforce` |
| Failed first attempts | See lessons: an incomplete Department/Division on the test ticket caused the same parse error, which was initially blamed on the new field |
| Re-running a row | Stops at the in-flight check; a row must have `in_flight` reset before a retry |

## Operational notes

- The Salesforce field is required on the form, so a blank value is unlikely for new tickets. Older tickets created before the field existed show it empty.
- New hires start with the baseline Minimum Access profile. The Salesforce admin configures everything beyond that.
- The weekly Paylocity profile sync cannot overwrite the attribute (Partial updates, fixed field list).

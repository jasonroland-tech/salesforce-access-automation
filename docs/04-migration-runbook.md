# Migration runbook

Goal: tag every existing Salesforce user with `salesforceAccess = Yes`, confirm they are in `App - Salesforce`, and only then remove the old department/division Salesforce assignments, one group at a time.

## Rules

1. Never remove an old assignment until every member of that group is tagged, in `App - Salesforce`, and the Salesforce admin has confirmed the accounts.
2. Removing Salesforce from a Paylocity rule-driven group removes it for **everyone** in that group. Check every member first.
3. Start with the smallest groups. Do sales and customer-success roles last.
4. Any user with an **Individual** assignment is converted with Convert assignments, not removed.
5. The Salesforce admin checks after every stage.
6. Verify with live Okta screens. Admin reports can lag behind recent changes, and one export taken minutes after tagging showed outdated membership.

## Step 1: reconcile the list

Export Okta's Salesforce assignments and the admin's list of active Salesforce users. Reconcile them. Exclude service accounts, external users and anyone already piloted. Keep the result out of source control.

## Step 2: plan the batches

Order the old groups from smallest to largest. A person's **tagging batch** is the lowest removal batch among the groups they belong to. That guarantees every member of a group is tagged before that group's removal batch comes up.

| Batch | Contents |
|---|---|
| 1 | People whose groups are not removed first (tagged first, no group removal) |
| 2 | 11 of the smallest groups (1 to 2 members each) |
| 3 | 5 groups (3 to 6 members) |
| 4 | 2 groups (about 11 members each) |
| 5 | 2 groups (about 27 members each) |
| 6 | 1 group (about 31 members) |

## Step 3: load the Workflows table

Table `Salesforce Migration`:

| Column | Purpose |
|---|---|
| `work_email` | Okta login of the user |
| `batch` | Batch number from the plan |
| `done` | Blank until processed, then `Yes` or `ERROR` |

Import the list as CSV. Check the row count and a sample against the source. A second import into the same table doubles the rows, so check the count afterwards.

## Step 4: tag, one batch at a time

1. Test the helper flow on one group-based user, then on one individually assigned user. Re-run a finished row to prove the guard.
2. Build the driver flow (see [helper flow spec](05-helper-flow-spec.md)). It filters rows by one batch number.
3. Run batch 1, then verify before moving on:
   - Every row of the batch shows `done = Yes` and no `ERROR` rows. The For Each card reports success even when helper runs fail, so the table is the evidence.
   - Later batches are untouched.

   ![Batch 1 verified in the run table (emails redacted)](images/08-table-batch1-verified.png)

   - Spot-check users in Okta: attribute set, other attributes unchanged, still in `App - Salesforce`.
4. Change the filter to the next batch and repeat. Tell the Salesforce admin before each run.

## Step 5: remove old group assignments

For each group, smallest first, one at a time:

1. Confirm every member is tagged and in `App - Salesforce` (check the group's People tab).
2. Convert any Individual assignment first (below).
3. Remove Salesforce from that group's assignments only. Do not delete the group, because Paylocity manages it and other systems may use it.
4. Have the admin confirm no one was deactivated and no profile changed.
5. For the largest groups, wait for the admin's check before the next one.

Afterwards the Salesforce app should list only `App - Salesforce` plus any intentionally separate groups (external users, contractors).

![Final Salesforce assignments (external and contractor groups redacted)](images/09-final-app-assignments.png)

## Individually assigned users

Applications, Salesforce, Assignments, Convert assignments. Select the specific users. Do not use "Convert all". The user must already be in a group assigned to the app.

## Things that were checked and found harmless

- The weekly Paylocity profile sync uses Update User with **Partial** semantics and sends a fixed set of fields that does not include `salesforceAccess`, so imports cannot overwrite it.

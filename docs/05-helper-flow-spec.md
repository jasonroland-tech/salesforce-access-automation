# Helper flow: Salesforce Access - Set Yes

Type: On Demand Helper Flow (kept OFF). It sets `salesforceAccess = Yes` for one row of the `Salesforce Migration` table and records the outcome.

## Cards

1. **On Demand Helper Flow**: input `row_ID`.
2. **Tables, Read Row** (`Salesforce Migration`): Row ID = `row_ID`. Outputs `work_email`, `done`.
3. **Branching, Continue If**: `done` not equal `Yes`. This is the idempotency guard. Finished rows stop here.
4. **Error Handling, If Error**
   - **Try branch**
     1. **Okta, Read User**: ID or Login = `work_email`.
     2. **Okta, Update User**: User ID = Read User's `ID`; Salesforce Access = `Yes`. Update Semantics = **Partial**.
     3. **Tables, Update Row**: Row ID = `row_ID`; `done` = `Yes`.
   - **If error branch**
     1. **Tables, Update Row**: Row ID = `row_ID`; `done` = `ERROR`.

## Driver flow

A scheduled-trigger flow kept OFF and started with Run:

1. **Tables, Search Rows** on `Salesforce Migration`: all matching rows where `batch` equals the batch being run, ascending, with a limit above the largest batch.
2. **For Each, Ignore Errors**: list = the rows found, helper flow = this helper, `row_ID` from each item. Concurrency 1 was used for every batch, and the biggest batch (41 rows) took about five minutes.

Change only the batch number in the filter between runs. For Each reports success even when individual helper runs fail, so always check the table afterwards.

![The driver flow, filtered to one batch](images/07-driver-flow.png)

## Gotchas on the Okta Update User card

| Setting | Required value | Why |
|---|---|---|
| Update Semantics (Options) | **Partial** | Unset gives the error `Invalid type on 'method' input`. **Strict** replaces the whole profile and would wipe every field the card does not send. |
| Input vs Output field lists | Tick **only** `Salesforce Access` in the **Inputs** list | The card lists every field twice. Ticking the Outputs copy makes the card read the value instead of setting it. |
| Pass Empty Values? | Unticked | When ticked, empty fields are sent as blank and can erase attributes. |
| Username | Unticked | Ticked by default after choosing Partial. It is the login and must not be on this card. |
| Mapped inputs | User ID and Salesforce Access only | Re-check after saving Options, because saving can reset the field list. |

Changing the card's Options can reset its field list, so verify the mappings after every Options change.

![Update Semantics: choose Partial, never Strict](images/05-update-semantics.png)

![The helper flow: Continue If guard, Read User, Update User with Salesforce Access = Yes](images/06-helper-flow.png)

## Verifying a run

- Execution History shows the Update User card green.
- The user's `salesforceAccess` is `Yes` and every other attribute is unchanged.
- The row's `done` is `Yes`.
- The user appears in `App - Salesforce`.
- The Salesforce admin confirms the account is unchanged.
- A second run of the same row stops at Continue If.

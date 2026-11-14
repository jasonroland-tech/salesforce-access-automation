# Lessons learned

1. **Entitlement should be explicit.** Access that is a side effect of HR-driven groups breaks the moment HR data changes.
2. **Test with real accounts, smallest population first.** One user, then five, then batches. Every surprise so far surfaced in a small test.
3. **A group assignment needs a Profile.** A blank Salesforce Profile on a group assignment fails provisioning with `Blank is an invalid value for profile field`.
4. **Individual assignments are not covered by group membership.** Adding someone to the group does not create a group assignment while an Individual one exists. Removing the Individual assignment deactivates the account. Use **Convert assignments** on specific users. Convert cannot be undone, so never use "Convert all".
5. **Okta Workflows Update User defaults are dangerous.**
   - Update Semantics must be set to **Partial**. Strict replaces the whole profile.
   - Untick Pass Empty Values and Username.
   - The card lists inputs and outputs separately. Tick the field under Inputs.
6. **Build in idempotency.** A Continue If on `done` made reruns safe.
7. **Treat caught errors as a signal.** The flow showed "Success" even when its If Error branch ran. Check the table status, not only the execution status.
8. **Keep personal data out of project artefacts.** Migration lists belong in the run table, not in a repo or deck.
9. **A blast radius check before group removals.** Removing Salesforce from a rule-driven group removes it for everyone in the group.
10. **Fill in every field on a test ticket.** A test ticket with the two-level Department/Division dropdown incomplete failed the trigger with "Invalid type conversion: Cannot parse". It looked like the new field was at fault, because the new field was the last thing changed.
11. **Change one thing at a time when debugging.** Removing the new field and fixing the ticket in one test proved nothing about either. Re-add the change and retest with clean data before drawing a conclusion.
12. **Renaming a table column can break the flows that map it.** Leave a column name alone once cards use it, or re-check every card that reads or writes it.
13. **A user can only be created once.** A retest with an existing login fails in Create User. Use a new name, or edit the row and reset its `in_flight` flag.
14. **Event-triggered flows need real input.** Running one by hand with blank data fails at the trigger and says nothing about your change.
15. **Name a Workflows version before editing a live flow.** Unnamed versions expire after 30 days and the older ones may already be unavailable.
16. **Check the weekly sync before trusting the attribute.** Confirm the profile import flows use Partial updates and never send the new attribute.
17. **Reports lag, live screens do not.** Verify group membership on the group's People tab, not from an export taken minutes after a change.

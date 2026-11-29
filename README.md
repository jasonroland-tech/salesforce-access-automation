# Salesforce Access Automation with Okta Workflows

> **Loom walkthrough (8 min):** _link coming soon_

**Lab 12: a real production project from my current role.**

**The problem:** Salesforce access depended on which department someone was in. Users got Salesforce through department and division groups driven by HR data, so nothing actually said "this person needs Salesforce." When one user changed divisions, Okta removed them from their old group, and because that was their only assignment, their Salesforce account was deactivated about nine seconds later. They still needed it.

**What I built:** with the Salesforce admin, I gave Salesforce access its own switch. One custom Okta attribute and one group now decide who gets Salesforce. New hires get it from a required field on the Jira onboarding request, and existing employees were migrated by an Okta Workflows flow in verified batches.

**Outcome:** 148 users migrated with **zero accounts deactivated and zero profiles changed**. Salesforce went from dozens of group assignments to 5, and HR department changes no longer break access.

| | |
| --- | --- |
| **Tools** | Okta, Okta Workflows, Okta group rules and custom attributes, Jira Service Management, Salesforce provisioning |
| **Skills** | Access design, least privilege, safe migration planning, workflow automation, pilot testing, stakeholder coordination |
| **My role** | Designed, tested and rolled out the solution with the Salesforce admin |
| **Status** | ✅ Complete, in production |

---

## Architecture

```mermaid
flowchart LR
    NH["New hire<br/>Jira request:<br/>'Salesforce Access Required?'"] --> ATTR
    EX["Existing employees<br/>Okta Workflows tagging flow"] --> ATTR
    ATTR["Okta attribute<br/>salesforceAccess = Yes"] --> RULE["Group rule"]
    RULE --> G["App - Salesforce group"]
    G --> SF["Salesforce access<br/>(Minimum Access profile by default)"]
    HR["HR department and<br/>division changes"] -. "no longer affect Salesforce" .-> SF
```

**Design choices**

- **Reuse what exists.** The Jira field plugs into the current onboarding flow instead of building a new one.
- **Don't change Salesforce accounts.** Existing provisioning settings stay the same, so moving someone into the new group leaves their profile, role and permissions untouched.
- **Start with least privilege.** New accounts get a minimal profile, and the Salesforce admin grants anything beyond that.
- **Never remove the old access first.** Each person is moved to the new group and verified before any old assignment comes off.

---

## Prerequisites

| Need | Details |
| --- | --- |
| Okta | Super Admin or Org Admin, plus Okta Workflows |
| Salesforce | The existing Okta Salesforce app with provisioning on, and a Salesforce admin as partner |
| Jira Service Management | Edit rights on the onboarding request form |
| Plan | A pilot group of one, then five users, before any batch |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| App access groups | `App - <App>` | `App - Salesforce` |
| Access attributes | `<app>Access`, values Yes or No | `salesforceAccess` |
| Workflows | Helper and driver flows named by job | Tag user, Run batch |

---

## How it works

### 1. One attribute and one group decide access
A group rule adds anyone with `salesforceAccess` equal to Yes to **App - Salesforce**.

```text
user.salesforceAccess == "Yes"
```

<img src="docs/images/01-group-rule.png" width="850" alt="Okta group rule: salesforceAccess equals Yes">

### 2. A least privilege baseline
The group assignment gives new accounts the **Minimum Access** profile. The Salesforce admin grants anything more.

<img src="docs/images/02-group-assignment-baseline.png" width="850" alt="Salesforce group assignment with Minimum Access profile">

### 3. New hires: one Yes/No answer
A required field on the Jira onboarding form flows through the existing onboarding automation into the Okta attribute.

<img src="docs/images/04-jira-form-salesforce-field.png" width="850" alt="Required Salesforce field on the Jira onboarding form">

### 4. Existing employees: a tagging flow
An Okta Workflows helper flow skips anyone already done, reads the user, and sets Salesforce Access = Yes. A driver flow runs it over each batch.

<img src="docs/images/06-helper-flow.png" width="850" alt="Okta Workflows helper flow">

<img src="docs/images/07-driver-flow.png" width="850" alt="Okta Workflows driver flow">

### 5. Migrate in verified batches
148 users in six batches, planned so everyone in a group was tagged before that group was touched. Each batch was checked in the run table before the next one ran.

<img src="docs/images/08-table-batch1-verified.png" width="850" alt="Batch 1 verified in the Workflows table">

### 6. Remove the old access, smallest groups first
Salesforce was removed from the old department and division groups one at a time, with the Salesforce admin checking after each stage. The end state is 5 group assignments.

<img src="docs/images/09-final-app-assignments.png" width="850" alt="Final Salesforce app assignments: 5 groups">

---

## Results

| Measure | Result |
| --- | --- |
| Existing users migrated | **148**, in six verified batches |
| Accounts deactivated during migration | **0** |
| Profiles changed during migration | **0** |
| Department and division groups removed from Salesforce | **21**, plus 3 legacy assignments |
| Salesforce group assignments | Dozens → **5** |
| New hire setup | One required Yes/No on the Jira request |

---

## Verification checklist

- [x] Attribute and group rule created and tested on one user
- [x] New accounts default to the Minimum Access profile
- [x] Jira onboarding field required and flowing to the attribute
- [x] Pilots of 1 and 5 users passed
- [x] All 148 users tagged and verified batch by batch
- [x] No accounts deactivated and no profiles changed
- [x] Old department and division assignments removed, smallest first
- [x] Salesforce admin signed off at each stage

---

## Troubleshooting and lessons learned

- **Direct assignments are a trap.** Removing a user's individual Salesforce assignment deactivated them even though they were in the new group. The fix is Okta's **Convert assignments** option, one user at a time.
- **Trust the data, not the green checkmark.** Workflows reported success even when individual runs failed, so every batch was verified in the results table.
- **A blank profile breaks provisioning.** Creating users without a profile value failed until the mapping set a default.

<img src="docs/images/03-blank-profile-error.png" width="700" alt="Provisioning error caused by a blank profile">

- **Update semantics matter.** Partial vs. strict updates decide whether Okta overwrites Salesforce values. Partial kept existing profiles untouched.

<img src="docs/images/05-update-semantics.png" width="700" alt="Update Semantics: Partial vs Strict">

- **Test small first.** Every surprise showed up in a one or five user pilot, not in production at scale.
- **Change one thing at a time when debugging.** A failure blamed on the new Jira field was really an incomplete test ticket.

<img src="docs/images/10-create-user-mapping.png" width="700" alt="Create User attribute mapping">

---

## What I'd do next

- **Access reviews** on App - Salesforce each quarter, so the attribute doesn't become the new standing access.
- **Alert on the attribute changing** outside the onboarding flow.
- **Apply the same pattern** to other apps whose access is still a side effect of HR data.

---

## Full write up

[Technical notes](docs/technical-notes.md) · [Design](docs/01-problem-and-design.md) · [Okta configuration](docs/02-okta-configuration.md) · [Pilots](docs/03-validation-and-pilots.md) · [Migration runbook](docs/04-migration-runbook.md) · [Workflows spec](docs/05-helper-flow-spec.md) · [New hire integration](docs/06-new-hire-integration-plan.md) · [Lessons learned](docs/07-lessons-learned.md) · [Results](docs/08-results.md)

Screenshots were redacted before upload. *No employee data is stored in this repository.*

---

## My identity portfolio

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | [entra-saml-sso-lab](https://github.com/jasonroland-tech/entra-saml-sso-lab) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | **salesforce-access-automation** (this repo) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

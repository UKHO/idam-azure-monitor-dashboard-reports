# Reports

This is the documentation index for the Azure Monitor Workbook dashboards ("reports") deployed from this repository. Each report is defined by a template in [`src/terraform/dashboard_templates`](../src/terraform/dashboard_templates) and deployed by the Terraform in [`src/terraform`](../src/terraform) — see the root [`README.md`](../README.md) for how the repository and pipeline fit together.

Use this page as a contents page: it gives a one-line summary of each report and links to its detailed documentation. For guidance on how to write or modify the KQL that powers these dashboards, see [`writing-queries.md`](writing-queries.md).

## Available Reports

| Report                                                          | Status | Summary                                                                                                                                                                                                   |
| --------------------------------------------------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Questionable PIM Assignments](questionable-pim-assignments.md) | Live   | Visualises Privileged Identity Management (PIM) activations, permanent assignments, out-of-PIM assignments, and direct RBAC assignments, to help spot non-compliant or unusual privileged access changes. |
| [Out-of-Hours Activations](out-of-hours-activations.md)         | Live   | Visualises Tier-0 role and privileged group PIM activations, flagging whether each activation happened inside or outside defined business hours.                                                          |
| [FIDO2 Adoption](fido2-adoption.md)                             | Live   | Visualises FIDO2 security key registration and removal activity over time, to track adoption and spot unexpected removals.                                                                                |
| [Multi-IP Sessions](multi-ip-sessions.md)                       | Live   | Finds Entra ID sessions used from more than one IP address, as a lead for session hijacking (for example AiTM phishing) after MFA has succeeded.                                                          |
| [Browser MFA Gaps by Application](browser-mfa-gaps.md)          | Live   | For a chosen set of protected applications, shows which browsers are signing in without MFA, to find applications reachable without MFA.                                                                  |
| [Agent Identity Registrations](agent-identity-registrations.md) | Live   | Shows AI agent identities (Entra Agent ID) being registered, signing in, and being granted consent or permissions.                                                                                        |
| [Country Hopping](country-hopping.md)                           | Live   | Finds users whose consecutive sign-ins come from different countries within a short window, filtering out allowlisted VPN and office egress IPs.                                                          |

## Environments

Each report is deployed the same way (see the root [`README.md`](../README.md#environments) for details):

- **dev** — deploys automatically on pushes to `main` and branches matching `feature/*/main` or `fix/*/main`. It is the place to validate changes before merging.
- **live** — deploys automatically only after a merge to `main`, once `dev` has succeeded.

Reports still marked **Prototype** in the table above are not yet wired into the Terraform/pipeline in this repository and are deployed manually via the Azure Portal — see their individual pages for details and known limitations.

## Sprint Review Mode

Every report has a **Sprint Review Mode** option (**Off** / **On**) in its parameter bar. It is **Off** by default. Turn it **On** before you share your screen or record, for example in a sprint review.

When it is **On**:

- User names and email addresses are replaced with a short pseudonym such as `User-3f9a1c2e`. The pseudonym is built from a hash of the user's UPN, so the same person gets the same pseudonym in every row and every report. You can still see that one user appears many times without seeing who they are.
- Application, service principal, group, and role names are still shown. They don't identify a person.
- Drill-downs that show raw log records are hidden. This includes the CorrelationId searches and the `Raw` column in Multi-IP Sessions. Raw records contain names and emails in nested fields that can't be masked reliably.

> [!NOTE]
> Sprint Review Mode only hides names in what's on screen. It doesn't control access. Anyone with the right access can switch it off, and free-text fields such as PIM justifications show whatever the user typed. Check the report on screen before you start recording.

## Rules

- ⚠️ **Do not manually edit a Live workbook in the Azure Portal.** Changes must go through Terraform and the pipeline, or they will be overwritten on the next deploy.
- ✅ Make changes on a feature branch — the pipeline will auto-deploy them to **dev** for review.
- ✅ Only merge to `main` once you're happy with how a report looks on **dev**.
- ✅ KQL queries live inside the relevant `.json.tmpl` file in `src/terraform/dashboard_templates` — edit there, not in the Portal.
- 🚫 Don't push directly to `main` — go through a PR.

## Getting Help

Contact the IDAM team, or raise an issue in this repository.

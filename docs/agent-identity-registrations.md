# Agent Identity Registrations Report

## What it does

The Agent Identity Registrations report is an Azure Monitor Workbook that shows AI agent identities (Microsoft Entra Agent ID) being registered in the company Entra tenant. It helps the IDAM team see:

- which agent blueprints, blueprint principals, agent identities and agent user accounts have been created, when, and by whom
- whether an agent was created by a person or automatically by a blueprint
- which agents are actively signing in
- which agents have had credentials, consent, permissions, roles or owners added

Data is queried live using KQL against a Log Analytics Workspace. See [`writing-queries.md`](writing-queries.md) for general guidance on how these queries are structured.

## Status

Deployed via Terraform and the pipeline, like the other reports. The template is [`agent_identity_registrations_report.json.tmpl`](../src/terraform/dashboard_templates/agent_identity_registrations_report.json.tmpl).

> [!WARNING]
> Microsoft Entra Agent ID is in preview. The `agentType` and `blueprintId` fields this report relies on are documented in the Microsoft Graph schema but not yet in the Log Analytics `AuditLogs` table reference. Validate the report on **dev** (start with the Diagnostics panel) before merging.

## What can you search for?

The report has one **Time Range** parameter (default 30 days) and four sections:

- **Agent Identities Registered** — a count, a table and a per-day bar chart (split by agent type) of new agent objects. Each row shows the kind of agent object, its name and object ID, its parent blueprint ID, who created it, and whether the creator was a user, an application, or an agent or blueprint (automated). Selecting a row shows every `AuditLogs` event with the same correlation ID.
- **Agent Identities Signing In** — every agent that signed in during the time range, across all four sign-in tables, with first and last sign-in, sign-in and failure counts, distinct IPs, resources accessed, and which tables the sign-ins came from. This also finds agents that were registered before the time range.
- **Credential, Consent, Permission and Owner Changes on Agents** — added secrets, certificates and federated credentials, consent, app role assignments, delegated permission grants, directory role assignments, and owner changes on agent objects. Selecting a row shows the full correlated audit events.
- **Diagnostics** — every combination of `Category`, `OperationName` and `agentType` seen in `AuditLogs`. Use it to confirm the field is reaching the workspace and which values it carries.

With [Sprint Review Mode](README.md#sprint-review-mode) **On**, the UPNs of users who created or changed agents are pseudonymised and the correlation ID drill-downs are hidden. Agent names are still shown, because they don't identify a person.

## How agents are identified

Entra doesn't log agents as a separate object type. They are logged as the identity type they are built on, with an `agentType` property on the audit record:

| Agent object        | Logged as                      | `OperationName` when created | `agentType`                       |
| ------------------- | ------------------------------ | ---------------------------- | --------------------------------- |
| Blueprint           | Application                    | Add application              | `agenticApp`                      |
| Blueprint principal | Service principal              | Add service principal        | `agentIdentityBlueprintPrincipal` |
| Agent identity      | Service principal              | Add service principal        | `agenticAppInstance`              |
| Agent user account  | User                           | Add user                     | `agentIDuser`                     |
| Not an agent        | —                              | —                            | `notAgentic`                      |

The report treats an audit target as an agent when either:

1. its `agentType` is set to anything other than `notAgentic`, or
2. as a fallback, its object ID has signed in with an agent `agentType` in `AADServicePrincipalSignInLogs`, `SigninLogs` or `AADNonInteractiveUserSignInLogs`. These rows show as `Unknown (matched via sign-in logs)`.

In the user sign-in tables, an agentic sign-in doesn't mean the signed-in user is an agent. The report only treats the user (`UserId`) as the agent when `Agent.agentSubjectType` is `agentIDuser`. Otherwise it uses the calling agent's service principal ID. If that is missing, the client ID (`AppId`) is resolved to a service principal object ID using `AADServicePrincipalSignInLogs`. Client IDs that can't be resolved are kept separate as `unresolved-appid:<AppId>`, so they are never matched against directory object IDs. When **Sprint Review Mode** is On, agent user account names in the sign-in grid are replaced with pseudonyms.

The report doesn't filter on `Category`, because Microsoft's docs disagree on its values (agent user accounts are logged under User Management, the others under ApplicationManagement).

Source: [Microsoft Entra Agent ID logs](https://learn.microsoft.com/entra/agent-id/sign-in-audit-logs-agents). Fuller research notes are in `research/agent-info.md` (not committed).

### Known limitations

- **Classic agents aren't flagged.** AI tools built on ordinary app registrations, and older Copilot Studio agents, have no `agentType`. Defender's `AgentsInfo` inventory covers them, but it is an Advanced Hunting table and not in this workspace.
- **The fallback only finds agents that have signed in** within the selected Time Range.
- **Sign-in `agentType` spelling is unconfirmed.** Microsoft's docs spell the values differently in different places, so the report matches any value other than `notAgentic` rather than a fixed list.

## Data Source

- `AuditLogs` (`InitiatedBy` and `TargetResources`, including `agentType` and `blueprintId`).
- `AADServicePrincipalSignInLogs`, `SigninLogs`, `AADNonInteractiveUserSignInLogs` and `AADManagedIdentitySignInLogs`, using the `Agent` column. It is read with `column_ifexists` and `union isfuzzy=true`, so the report still loads if a column or table is missing.
- Requires Entra ID diagnostic settings to send `AuditLogs` and the sign-in log categories to the workspace this workbook queries.

## Rules

- ⚠️ **Do not manually edit the Live workbook in the Azure Portal.** Changes go through Terraform and a PR.
- ✅ Recheck the `agentType` values and operation names against Microsoft's documentation as Agent ID moves out of preview, and update the template.

## Getting Help

Contact the IDAM team, or raise an issue in this repository.

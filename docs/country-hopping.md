# Country Hopping Report

## What it does

The Country Hopping report is an Azure Monitor Workbook that finds users whose consecutive Entra ID sign-ins come from different countries within a short time. Rapid country changes can mean a stolen password or token being used from somewhere else, or they can be harmless: a VPN, split tunnelling, or wrong IP geolocation. The report separates the two as far as the logs allow, and filters out known corporate egress IPs.

Data is queried live using KQL against a Log Analytics Workspace. See [`writing-queries.md`](writing-queries.md) for general guidance on how these queries are structured.

## Status

Deployed via Terraform and the pipeline, like the other reports. The template is [`country_hopping_report.json.tmpl`](../src/terraform/dashboard_templates/country_hopping_report.json.tmpl).

## Parameters

| Parameter            | Default                         | What it does                                                                                                                                                              |
| -------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Time Range           | 7 days                          | How far back to search. Long ranges over non-interactive sign-ins are slow.                                                                                               |
| Hop Window           | 1 hour                          | The longest gap between two sign-ins in different countries that still counts as a hop. Options: 15 minutes to 4 hours.                                                   |
| Sign-in Type         | Interactive and non-interactive | Which sign-in tables to use. Stolen refresh tokens are replayed in non-interactive sign-ins, so include them unless you're reducing noise.                                |
| Sign-in Result       | Successful only                 | Include failed sign-ins to see attempts from new countries. MFA and other interrupts (`50074`, `50140`, `50125`) are always excluded.                                     |
| Hide Allowlisted IPs | Yes                             | Removes sign-ins from allowlisted IPs *before* consecutive sign-ins are paired. VPN on/off flapping disappears, but a hop from a home ISP to an attacker is still caught. |
| Ranking Period       | Per day                         | Whether the ranking panel groups by day or by week.                                                                                                                       |
| Show Allowlist       | No                              | Shows the allowlisted IPs.                                                                                                                                                |
| Sprint Review Mode   | Off                             | See [Sprint Review Mode](README.md#sprint-review-mode).                                                                                                                   |

## Panels

- **Country hops** — a count, and a table of every pair of consecutive sign-ins by the same user from different countries within the Hop Window. Each row shows both sides (country, city, IP, ASN, app, sign-in type, allowlisted flag), the minutes between them, the distance, the implied speed, whether the device was the same and compliant on both sides, and a **Hint**:

  | Hint                                              | Meaning                                                                    |
  | ------------------------------------------------- | -------------------------------------------------------------------------- |
  | Same compliant device: likely VPN or split tunnel | The real user, probably switching between corporate egress and a home ISP. |
  | Same device                                       | Probably the real user, but the device isn't known to be compliant.        |
  | Different or unknown device, interactive: review  | Strongest lead for credential misuse.                                      |
  | Different or unknown device: review               | Possible token replay; check the non-interactive side.                     |

- **Selected user's sign-ins** — select a hop to see that user's sign-ins from two hours before to two hours after it, including allowlisted IPs. Hidden in Sprint Review Mode.
- **Ranking** — users who signed in from two or more countries in a day or week, sorted by **CountrySwitches**. Many switches usually means VPN toggling; two countries with one switch usually means a single trip.
- **Shared IPs** — IPs used by 20 or more users. These are probably office or VPN egress points. Use this panel to find gaps in the allowlist, and confirm with the network team before adding anything.

## The allowlist

The report uses the same IP allowlist as the [Multi-IP Sessions](multi-ip-sessions.md) report: `multi_ip_sessions_ip_allowlist` in [`src/terraform/dashboard.tf`](../src/terraform/dashboard.tf). Change it with a pull request, and both reports pick it up. It accepts single IPs, CIDR ranges and `*` wildcards.

## How it works

- Sign-ins come from `SigninLogs` and `AADNonInteractiveUserSignInLogs`. `LocationDetails` and `DeviceDetail` are dynamic in one table and strings in the other, so both are normalised before the union.
- Country is `LocationDetails.countryOrRegion` (a 2-letter code). Rows without a country are dropped, so a blank-to-country change can't count as a hop.
- Sign-ins are sorted by user and time, and each one is compared with the user's previous sign-in using `prev()`.

## Known limitations

- **IP geolocation is best-effort.** Microsoft fixes wrong mappings only through a support case. A user who repeatedly "hops" from the same single IP needs a support case, not an investigation.
- **Non-interactive sign-ins from confidential clients** log the IP of the original token issuance, so a refresh can appear to come from a country the user left hours ago. Check `TypeA` and `TypeB`.
- **Mobile carrier IPs** can geolocate to distant carrier hubs.
- **Gaps in the allowlist** cause steady noise. Review the Shared IPs panel regularly.
- The report doesn't use ID Protection detections (anonymous IP, atypical or impossible travel). Use those alongside it where licensed.

## Rules

- ⚠️ **Do not manually edit the Live workbook in the Azure Portal.** Changes go through Terraform and a PR.
- ✅ Run the report for a few weeks to complete the allowlist and choose a Hop Window before relying on it.

## Getting Help

Contact the IDAM team, or raise an issue in this repository.

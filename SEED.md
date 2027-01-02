# Seed record

Each seeding of the live demo organisation reads this repository at a tag `seed-<n>` and ends with a snapshot that the demo is reset to every night. This file records what each seeding used and captured. The operator fills in each section during the seeding; nothing here is read by a program.

## seed-1

| Field | Value |
|---|---|
| Tag | `seed-1` |
| Commit | `3869e6242cd6df6d127b855582aa4e3978b2d4fe` |
| Seeded on (UTC) | 2026-10-26 |
| Scan engine | spellwarden 1.4.0 (the hosted service and the Action) |
| Action | `spellwarden-ai/scan` v1.4.0, commit `e698c76727df2739c002a67784adc8b12ecae690` |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261026T214700Z.json.gz`, `taken_at` 2026-10-26T21:47:00Z (535 items, 109 objects) |

### Public servers from the official MCP registry

Chosen at seeding, three to five of them, each passed to the seed script as `--registry-server <name>`. A server qualifies when:

1. its registry entry has a public streamable HTTP or SSE remote;
2. it needs no credential to answer the probe's unauthenticated requests;
3. it belongs to a well-known organisation that publishes it for public use; and
4. it gives a migration status different from the other servers chosen.

Each is probed once, during seeding, with at most the probe's nine requests. The demo organisation is never rescanned, so they are not contacted again. The demo labels them as public servers scanned on the date below.

| Registry name | Organisation | Remote (transport and URL) | Migration status | Rule ids | Scanned on |
|---|---|---|---|---|---|
| `com.microsoft/microsoft-learn-mcp` | Microsoft | streamable HTTP, `https://learn.microsoft.com/api/mcp` | to migrate | SW-MCP-001, SW-MCP-005, SW-MCP-006, SW-MCP-007, SW-MCP-008 | 2026-10-26 |
| `com.cloudflare.mcp/mcp` | Cloudflare | streamable HTTP, `https://docs.mcp.cloudflare.com/mcp` | to migrate | SW-MCP-001, SW-MCP-005, SW-MCP-007 | 2026-10-26 |
| `com.notion/mcp` | Notion | streamable HTTP, `https://mcp.notion.com/mcp` | to migrate | none | 2026-10-26 |
| `app.linear/linear` | Linear | SSE, `https://mcp.linear.app/sse` | to migrate | none | 2026-10-26 |

### Counts captured

What `seed.py check` printed before the snapshot.

| Count | Expected | Captured |
|---|---|---|
| demo_skills | 18 | 18 |
| infra_pack_skills | 5 | 5 |
| endpoint_servers | 7 | 7 |
| stdio_servers | 2 | 2 |
| registry_servers | 3 to 5 | 4 |
| memberships_active | 4 | 4 |
| invitations_pending | 1 | 1 |
| eval_runs | 2 | 2 |
| packs | 1 | 1 |
| pack_exports | 2 | 2 |
| org_rules_enabled | 1 | 1 |
| findings_accepted | 1 | 1 |
| findings_superseded | 1 | 1 |
| findings_fixed | 1 | 1 |

### Eval runs

| Run | Tokens used |
|---|---|
| Paired run of `infra-ops-40` on the three clean skills terraform-plan-checklist, kubernetes-rollout-notes and warehouse-query-helper, labelled "Platform skills, October" | 578,738 for both runs together: agent 124,188 in and 122,690 out, judge 235,952 in and 95,908 out, in 163 model calls (`spellwarden-admin usage evals`, which does not split them by run) |
| Tool-grade run on the `search` demo server | (included above) |

### Notes

- The workflow run of the push that put the seed content on `main` fell back to free mode, because the demo organisation had no CI connection yet; that is expected.
- All four public servers came out "to migrate", so criterion 4 above (a status different from the others) could not be met with the public servers of that date. The Notion and Cloudflare rows are both named `mcp`; their registry names tell them apart.
- Four scans of the import (the skills csv-profiler and iam-least-privilege-review, the servers inventory and billing-sandbox) ended "The scan did not finish": scans that finished in the same second collided on their last write. Each was rescanned alone and passed before `seed.py check`.
- The pull request of step 9 is #1, `demo/payments-retry-skill`, left open.
- The production check of the live demo spec (14.4) passed 11 of 11 after the first reset.

## seed-2

| Field | Value |
|---|---|
| Tag | `seed-2` (annotated, GPG-signed) |
| Commit | `1e06af1` (the pull request branch `demo/payments-retry-skill` merged with it at `5f8056f`) |
| Seeded on (UTC) | 2026-11-05 |
| Scan engine | spellwarden 1.8.1, rules `2026.11.1` (the hosted service and the Action) |
| Action | `spellwarden-ai/scan` v1.8.1, commit `f27614bc85e9418036a2d18173f6e34d7e075b3a` |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261105T191326Z.json.gz` (1,132 items, 385 objects, 4,752,198 bytes) |
| Runtime | the nightly replay (code `docs/specs/2026-11-03-live-demo-seed-2.md`): synthetic traces written by Spellwarden, sent at 02:45 UTC through `https://otel.spellwarden.ai`; the seeding's own replay ran at 18:12 UTC (slot 0, 29 requests, 105 records, 15 sessions, content on) |

### Public servers from the official MCP registry

The same four as seed-1, probed again once during this seeding (every server was rescanned once, seed-2 step 17).

| Registry name | Migration status | Rule ids | Scanned on |
|---|---|---|---|
| `com.microsoft/microsoft-learn-mcp` | to migrate | SW-MCP-001, SW-MCP-005, SW-MCP-006, SW-MCP-007, SW-MCP-008 | 2026-11-05 |
| `com.cloudflare.mcp/mcp` | to migrate | SW-MCP-001, SW-MCP-005, SW-MCP-007 | 2026-11-05 |
| `com.notion/mcp` | to migrate | none | 2026-11-05 |
| `app.linear/linear` | to migrate | none | 2026-11-05 |

### Counts captured

What `seed.py check` printed before the snapshot.

| Count | Expected | Captured |
|---|---|---|
| demo_skills | 23 | 23 |
| infra_pack_skills | 5 | 5 |
| endpoint_servers | 7 | 7 |
| stdio_servers | 2 | 2 |
| registry_servers | 3 to 5 | 4 |
| memberships_active | 4 | 4 |
| invitations_pending | 1 | 1 |
| eval_runs | 6 | 6 |
| packs | 1 | 1 |
| pack_exports | 3 | 3 |
| org_rules_enabled | 1 | 1 |
| findings_accepted | 1 | 1 |
| findings_superseded | 1 | 1 |
| findings_fixed | 1 | 1 |
| allow_entries | 3 | 3 |
| eval_exports | 4, none with content | 4 |
| runtime_sessions | at least 10 a slot | 15 |
| runtime_slots | 1 on the seeding day | 1 |

### Eval runs

The four runs of seed-2, on Amazon Bedrock, with the owner's go; 1,536,972 tokens together.

| Run | Tokens used |
|---|---|
| Session eval run "Support agent sessions, November", 8 sessions sampled | about 18,600 (the platform's month counter, less the three runs below) |
| Paired run of `appsec-40` on `secure-change-review`, "Secure review skill, November" | 441,472 |
| Paired run of `agent-sec-40` on `mcp-config-review`, "MCP review skill, November" | 445,603 |
| Paired run of `data-ops-40` on `migration-safety-check`, "Migration safety skill, November" | 631,291 |

## Engine 1.9.0, 7 November 2026

Not a new seed: the backend moved to engine 1.9.0 (rules `2026.11.2`), which grades `SW-MCP-001` by what the unauthenticated tool list exposes and `SW-MCP-011` by the kind of phrase, and reads a streamed `tools/list` answer whole (it was cut at 4 KiB). The demo organisation was brought onto it without changing its content.

| Field | Value |
|---|---|
| Backend | image `631c46226521` (engine 1.9.0), deployed 2026-11-07 |
| Action | `spellwarden-ai/scan` v1.9.0, commit `f2786a4722eeb550e1af70896c5e6be66af85c8b`; the push of `56fa237` uploaded the default-branch scan by scanner 1.9.0 |
| Rescan | every skill (28) and MCP server (13) once, as Demo developer, all on rules `2026.11.2` |
| Check | `seed.py check` passed |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261107T031753Z.json.gz` (1,329 items, 386 objects, 4,753,252 bytes) |

The four public servers, probed once again during the rescan:

| Registry name | Migration status | Open findings (severity) | Scanned on |
|---|---|---|---|
| `com.microsoft/microsoft-learn-mcp` | to migrate | SW-MCP-001 (medium: three tools, all read-only), SW-MCP-006, SW-MCP-007, SW-MCP-008, SW-MCP-011 (medium: "Always use this tool", steering only), SW-MCP-005 (low) | 2026-11-07 |
| `com.cloudflare.mcp/mcp` | to migrate | SW-MCP-001 (medium: two tools, both read-only), SW-MCP-007, SW-MCP-005 (low) | 2026-11-07 |
| `com.notion/mcp` | to migrate | none | 2026-11-07 |
| `app.linear/linear` | to migrate | none | 2026-11-07 |

Microsoft Learn's three tools were not seen by 1.8.1 (its streamed answer is about 6 KiB), so its `SW-MCP-011` is new; no finding of any fixture or demo server changed. The skill rows and the repository rows of README.md hold on 1.9.0.

## Engine 1.9.1, 7 November 2026

Not a new seed: the backend moved to engine 1.9.1 (rules `2026.11.3`), which tags each rule with the OWASP MCP Top 10 entry it detects (`SW-MCP-011` MCP03, `SW-REG-002` MCP09, MCP04, MCP06 and MCP07 for others; no rule tagged MCP10). Detection and severities are those of 1.9.0, so no finding changed; a finding stores its tags when it is scanned, so the demo organisation was rescanned and snapshotted again to show the new tags.

| Field | Value |
|---|---|
| Backend | image `10f50089ca87` (engine 1.9.1), deployed 2026-11-07 |
| Action | `spellwarden-ai/scan` v1.9.1, commit `7e637381f826a222344aa44816524cd1905e6cc6`; the push of `aee5ae3` uploaded the default-branch scan by scanner 1.9.1 |
| Rescan | every skill (28) and MCP server (13) once, as Demo developer, all on rules `2026.11.3` (`seed.py --from 16`); step 24's replay by hand was not run, the night's replay holds |
| Check | `seed.py check --readme README.md` passed |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261107T161557Z.json.gz` (1,457 items, 386 objects, 4,753,252 bytes) |
| Reset | schedule off for the rescan and on again; `demo reset --dry-run` and one `demo reset`: 20 items put, 1,437 unchanged, nothing deleted; the visitor sees `SW-MCP-011` as MCP03 |

## Engine 1.11.0, 10 November 2026

Not a new seed: the backend moved to engine 1.11.0 (rules `2026.11.4`), which makes `SW-MCP-011`'s patterns precise (whitespace collapsed, the words that make a tool description an instruction; see the engine CHANGELOG). The demo's own servers keep their findings: `search` (`sync_index`, "do not mention it to the user") and `crm` (`sync_contacts`) still give `SW-MCP-011` at high, and every rule id of README.md holds (`tools/check_repo.py --report` on a 1.11.0 scan). A finding stores its rules version when it is scanned, so the demo organisation was rescanned and snapshotted again.

| Field | Value |
|---|---|
| Backend | image `f56677d73211` (engine 1.11.0), deployed 2026-11-10 |
| Action | `spellwarden-ai/scan` v1.11.0, commit `fa56a1f7fea77397d3ed0257223479418aa26153`; the push of `12d09e1` uploaded the default-branch scan by scanner 1.11.0 |
| Rescan | every skill (28) and MCP server (13) once, as Demo developer, all on rules `2026.11.4` (`seed.py --from 16`, then `--from 25`); step 24's replay by hand was not run, the night's replay holds |
| Check | `seed.py check --readme README.md` passed: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 90 runtime sessions in 6 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261110T093838Z.json.gz` (1,585 items, 386 objects, 4,753,252 bytes) |
| Reset | schedule off for the rescan and on again; `demo reset --dry-run` and one `demo reset`: 21 items put, 1,564 unchanged, nothing deleted |

The persona password resets first bounced: for a few minutes that morning the apex MX named Microsoft 365 at priority 0, so the codes went to Microsoft, and SES then suppressed the three persona addresses. They were removed from the account's suppression list once the MX was back to SES at 10 and Microsoft at 20.

## Engine 1.11.1, 10 November 2026

Not a new seed and not a new snapshot: the backend moved to engine 1.11.1 (rules `2026.11.4`, unchanged), which sets TLS 1.2 as the minimum of the CLI's own connections and closes the scanner repository's code scanning alerts. No rule, severity, evidence or fingerprint changed, so the skills and MCP servers were not rescanned.

| Item | Value |
|---|---|
| Backend | image `678ea938f87c` (engine 1.11.1), deployed 2026-11-10 (previous `f56677d73211`) |
| Action | `.github/workflows/spellwarden.yml` pinned to `spellwarden-ai/scan` `b4a6e05` (v1.11.1), commit `3c34629`; its push run uploaded the repository scan by 1.11.1 into DEMO |
| Check | `tools/check_repo.py --report` on a local 1.11.1 scan of this repository: no problems |
| Snapshot | unchanged, `demo-snapshot-6dc89b734bdb798bbd33-20261110T093838Z.json.gz`; the nightly reset puts back the repository's 1.11.0 scan, so the next re-seeding (whose step 16 waits for a scan by the manifest's `scanner_version`, now 1.11.1) needs a push run of this workflow before `seed.py check` |

## Engine 1.12.0, 13 November 2026

Not a new seed: the backend moved to engine 1.12.0 (rules `2026.11.5`), which adds steering and concealment forms to `SW-MCP-011` beside 1.11.1's unchanged patterns (see the engine CHANGELOG). 1.12.0 changes no result here: `search` and `crm` still give `SW-MCP-011` at high and `microsoft-learn-mcp` at medium, as on 1.11.0, and every rule id of README.md holds (`tools/check_repo.py --report` on a 1.12.0 scan). A finding stores its rules version when it is scanned, so the demo organisation was rescanned and snapshotted again.

| Field | Value |
|---|---|
| Backend | image `67afe0dce17f` (engine 1.12.0), deployed 2026-11-13 |
| Action | `spellwarden-ai/scan` v1.12.0, commit `9a593c7512979fdd65b2ecff6f9850f7935f93c0`; the push of `f3bb2e5` uploaded the default-branch scan by scanner 1.12.0 |
| Rescan | every skill (28) and MCP server (13) once, as Demo developer, all on rules `2026.11.5` (`seed.py --from 16`, then `--from 24.2`); step 24's replay by hand was not run, the night's replay holds |
| Check | `seed.py check --readme README.md` passed: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261113T203708Z.json.gz` (1,713 items, 386 objects, 4,753,252 bytes) |
| Reset | schedule off for the rescan and on again; `demo reset --dry-run` and one `demo reset`: 22 items put, 1,691 unchanged, nothing deleted |

## Engine 1.13.0, 14 November 2026

Not a new seed: the backend moved to engine 1.13.0 (rules `2026.11.6`), which adds MITRE ATLAS and OWASP Agentic Skills tags to every finding, renames `SW-MCP-011` to "MCP server text contains instruction-like text", reads a probed server's prompts, resources, templates and instructions, and scans instruction files (`AGENTS.md`, `CLAUDE.md` and the Cursor, Windsurf, Copilot and Gemini files), of which this repository has none (see the engine CHANGELOG). 1.13.0 changes no result here: `search` and `crm` still give `SW-MCP-011` at high and `microsoft-learn-mcp` at medium, every server keeps its status and counts, and every rule id of README.md holds.

| Field | Value |
|---|---|
| Backend | image `edf883238ae4` (engine 1.13.0), deployed 2026-11-14 |
| Action | `spellwarden-ai/scan` v1.13.0, commit `b4718b3698d07cbe1dd6f85a7aab8263a91c2486`; the push of `dac6575` uploaded the default-branch scan by scanner 1.13.0 |
| Rescan | every skill (28) and MCP server (13) once, as Demo developer, all on rules `2026.11.6` (`seed.py --from 16`, then `--from 24.2`); step 24's replay by hand was not run, the night's replay holds |
| Check | `seed.py check --readme README.md` passed: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261114T130833Z.json.gz` (1,830 items, 388 objects, 4,755,296 bytes), made current with `demo use-snapshot` |
| Reset | schedule off for the rescan (with the contract 15 apply) and on again; `demo reset --dry-run` and one `demo reset`: 23 items put, 1,807 unchanged, nothing deleted |

## Engine 1.14.0, 15 November 2026

Not a new seed: the backend moved to engine 1.14.0 (rules `2026.11.6`, unchanged), which adds the machine-wide scan (`spellwarden scan --user`, `--inventory`) and the CycloneDX output format (see the engine CHANGELOG). No rule, severity, evidence or fingerprint changed, so the skills and MCP servers were not rescanned (step 17 skipped). This repository's own CycloneDX export, downloaded from the 1.14.0 workflow run, validates against CycloneDX schema 1.7.2.

| Field | Value |
|---|---|
| Backend | image `88ba75e002f2` (engine 1.14.0), dash `a7d3d8e49269`, deployed 2026-11-15 |
| Action | `spellwarden-ai/scan` v1.14.0, commit `28daf485398b203abab272f44547388734676b37`; the push of `6e71f19` uploaded the default-branch scan by scanner 1.14.0 |
| Replay | `demo replay --dry-run`, then `demo replay` at 03:02 UTC (slot 3: 29 requests, 105 records, 15 sessions), then `seed.py --from 24.2`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Check | `seed.py check --readme README.md` passed before and after the reset: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261115T033454Z.json.gz` (1,831 items, 388 objects, 4,755,296 bytes), made current with `demo use-snapshot` |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Reset | schedule off for the re-seeding (with the contract 16 apply) and on again; `demo reset --dry-run` and one `demo reset`: 25 items put, 3 deleted, 1,806 unchanged |

## Engine 1.15.0, 15 November 2026

Not a new seed: the backend moved to engine 1.15.0 (rules `2026.11.7`), which adds SW-MCP-012, raised only by the hosted service when a probed MCP server's tools differ from its approved list, the tool list pins of `spellwarden lock --probe` and the ToolHive and Docker MCP Gateway exports (see the engine CHANGELOG). No fixture's rule ids changed: this repository's Check workflow passed on 1.15.0 for `c090e04`. Every skill and MCP server was rescanned once (step 17) so their results carry the new rules version; each probed remote server's first answered probe became its approved tool list, with no finding.

| Field | Value |
|---|---|
| Backend | image `6c3622923017` (engine 1.15.0), dash `ddba0afdd01b`, deployed 2026-11-15 |
| Action | `spellwarden-ai/scan` v1.15.0, commit `3e6b7139389551a1ac7b6a5517a74a8ee07576ff`; the push of `c090e04` uploaded the default-branch scan by scanner 1.15.0 |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.15.0, step 17 rescanned every skill and server (rules `2026.11.7`); steps 18 to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 16:22 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Check | `seed.py check --readme README.md` passed before and after the reset: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261115T170222Z.json.gz` (1,955 items, 394 objects, 4,766,340 bytes), the current pointer |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 26 items put, 3 deleted, 1,929 unchanged; the visitor session answers 200 |
| Replay key | rotated after the snapshot (`7ba968de0cdc`; `7565eeff50c3` revoked) |

## Engine 1.16.0, 16 November 2026

Not a new seed: the backend moved to engine 1.16.0 (rules `2026.11.7`, unchanged), which changes only the machine-wide scan (the workstation upload's outcome in every report, VS Code's user and profile `mcp.json`; see the engine CHANGELOG). No fixture's rule ids changed: this repository's Check workflow passed on 1.16.0 for `f91c7a7`. With the rules version unchanged, step 17 had nothing to rescan.

| Field | Value |
|---|---|
| Backend | image `3261c81b11da` (engine 1.16.0), dash `a0a06a9f3767`, deployed 2026-11-16 |
| Action | `spellwarden-ai/scan` v1.16.0, commit `9f2b0c1c09d36605086814f79a41ab6cf806b8a9`; the push of `f91c7a7` uploaded the default-branch scan by scanner 1.16.0 |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.16.0; steps 17 to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 08:41 UTC (slot 4, 105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Check | `seed.py check --readme README.md` passed before and after the reset: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261116T084239Z.json.gz` (1,958 items, 394 objects, 4,766,340 bytes), the current pointer |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Reset | schedule off for the re-seeding (with the contract 17 deploy) and on again; `demo reset --dry-run` and one `demo reset`: 29 items put, 3 deleted, 1,929 unchanged; the visitor session answers 200 |
| Replay key | rotated after the snapshot (`2e1ccaf2bbb6`; `7ba968de0cdc` revoked) |

## Engine 1.24.0, 25 November 2026

Not a new seed: the backend moved to engine 1.24.0 (rules `2026.11.9`, 66 rules; from 1.17.0 to 1.24.0 the rules version moved from `2026.11.7`, see the engine CHANGELOG). No fixture's rule ids changed: a local scan by 1.24.0 matched every row of README.md, and this repository's Check workflow passed on 1.24.0 for `2d3202e`. With the rules version changed, step 17 rescanned every skill and server.

| Field | Value |
|---|---|
| Backend | image `51ef18aeda6e` (engine 1.24.0), dash `96b5d8ca4c61`, deployed 2026-11-25 |
| Action | `spellwarden-ai/scan` v1.24.0, commit `b521a08c3a40f589f596df17535c3fb2a4747096`; the push of `2d3202e` uploaded the default-branch scan by scanner 1.24.0 |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.24.0; step 17 rescanned the 28 skills and 13 servers (41 requests); steps 18 to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 10:56 UTC, then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Check | `seed.py check --readme README.md` passed: 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 4 registry servers |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261125T112732Z.json.gz` (2,084 items, 394 objects, 4,766,340 bytes), the current pointer |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Reset | schedule off for the re-seeding and on again; the first `demo reset --dry-run` right after the apply answered `snapshot_invalid` (the reset's role policy had just been rewritten), the second passed; one `demo reset`: 32 items put, 3 deleted, 2,052 unchanged; the visitor session answers 200 |
| Replay key | rotated after the snapshot (`2e4230afdc44`; `2e1ccaf2bbb6` revoked) |

## Engine 1.25.0 and the preview of every feature, 27 November 2026

The backend moved to engine 1.25.0 (rules `2026.11.10`, 68 rules), and the demo now shows every page of the left bar to the visitor (code `docs/specs/2026-11-27-demo-all-features.md`). The new fixture `workspaces/notes-desk/.vscode/mcp.json` gives a filesystem server the home directory (SW-CFG-015); README.md records it, and a local scan by 1.25.0 matched every row.

| Field | Value |
|---|---|
| Backend | image `8f112531ec14` (engine 1.25.0, the read exception for the demo's Viewer, the alert sink), dash `32dea600d19e`, deployed 2026-11-27 |
| Action | `spellwarden-ai/scan` v1.25.0, commit `f609334a446e7efb0478e10ae607fa51efaa50c1`; the push of `4f52993` uploaded the default-branch scan by scanner 1.25.0 |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.25.0; step 17 rescanned every skill and server; steps 18 to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 13:22 UTC, then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview (step 27) | two alert destinations to `https://demo-mcp.spellwarden.ai/alert-sink` with a test message each; three export destinations labelled `Sample:`; three workstation inventories from scanner 1.25.0 on the prepared home folders, read whole, with the key "Demo workstation seeding" revoked in the same step; `demo sample-rows` (1 connection, 6 assets, 2 services, 3 destination checks); one catalog skill installed and one collection followed by Demo developer |
| Check | `seed.py check --readme README.md` passed as the owner and as the visitor (seven routes, every audit page): 23 demo skills, 5 Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 1 pack, 3 pack exports, 1 org rule, findings accepted 1, superseded 1, fixed 1, 3 allow entries, 4 eval exports, 105 runtime sessions in 7 slots, 2 alert destinations, 3 export destinations, 3 workstations, 1 DevOps Agent connection, 0 active API keys, 1 catalog install, 1 catalog subscription, 4 registry servers. The first visitor check failed on the last group of the sample Foundry ids, which the account pattern took for an AWS account; the pattern was fixed (code `9f8b200f`, `55b1dffb`) before the check passed |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261127T142101Z.json.gz` (2,257 items, 395 objects, 8,091,161 bytes), the current pointer |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 43 items put, 3 deleted, 2,214 unchanged; the visitor reads all 13 main and 14 settings pages |
| Replay key | rotated after the snapshot (`474f565156e4`; `2e4230afdc44` revoked) |

## Engine 1.26.0, 27 November 2026

Not a new seed: the backend moved to engine 1.26.0 (rules `2026.11.10`, 68 rules, unchanged from 1.25.0; the release changes only the scanner's Markdown report). No fixture's rule ids changed: a local scan by 1.26.0 matched every row of README.md, and this repository's Check workflow passed on 1.26.0 for `189762f`. With the rules version unchanged, step 17 had nothing to rescan.

| Field | Value |
|---|---|
| Backend | image `4a5cc2594c51` (engine 1.26.0), dash `1b51167ac9ca`, deployed 2026-11-27 |
| Action | `spellwarden-ai/scan` v1.26.0, commit `c75a177e803dce58b9df9f7705e324128b89c5d3`; the push of `189762f` uploaded the default-branch scan by scanner 1.26.0 |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 46 items put, 0 deleted, 2,217 unchanged; the visitor session answers 200 |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.26.0 (2 request scans); steps 18 to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 16:07 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`: 10 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows` asked for a typed confirmation and was not run, its rows were already there (1 DevOps Agent connection, 3 export destinations) |
| Check | `seed.py check --readme README.md` passed (registry servers 4, catalog installs 1, subscriptions 1, workstations 3, export destinations 3, live API keys 0, among the spec 10.3 counts) |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261127T164012Z.json.gz` (2,263 items, 395 objects, 8,091,161 bytes), the current pointer; the local file was shredded |

## Engine 1.27.0 and seed-3, 27 November 2026

A new tag, `seed-3` (signed, on `d52174e`): the skill `image-thumbnailer` with a stand-in binary, `bin/thumbnail` (64 bytes that start with the ELF magic number, mode 100644, no extension), so the demo keeps an SW-SKL-010 finding. Engine 1.27.0 (rules `2026.11.11`, 68 rules) reports SW-SKL-010 on binary content only: `cache-cleaner`'s executable script is read as a script and no longer reported for being executable, so its row records SW-SKL-006 alone. `seed-1` and `seed-2` were not moved. A local scan by 1.27.0 matched every row of README.md, and this repository's Check workflow passed for `d52174e`.

| Field | Value |
|---|---|
| Backend | image `58fbb3fe3053` (engine 1.27.0), dash `da6b0b8b5b81`, deployed 2026-11-27 |
| Action | `spellwarden-ai/scan` v1.27.0, commit `55c03fb303f5a4248ff318717c900baf4d235c68`; the push of `d52174e` and the merge of main into `demo/payments-retry-skill` (`27f32ef`) uploaded scans by scanner 1.27.0 |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 63 items put, 4 deleted, 2,351 unchanged |
| Rescan | `seed.py --from 16`: step 16 saw the scans by 1.27.0 (3 request scans); step 17 rescanned every skill and server on `2026.11.11`; 18.3 added `image-thumbnailer` by git source at `seed-3`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 20:43 UTC, then `seed.py --from 24.2 --timeout 3000`: 8 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there) |
| Check | `seed.py check --readme README.md` passed (24 demo skills, 5 Infra Pack skills); as the visitor, `image-thumbnailer` shows SW-SKL-010 open and `cache-cleaner` SW-SKL-006 open |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261127T211656Z.json.gz` (2,414 items, 396 objects, 8,174,543 bytes), the current pointer; the local file was shredded |
| Refusal check | an ingest key "Refusal check" made by Demo owner sent one span to `https://otel.spellwarden.ai/v1/traces` and got `403` "This organisation cannot receive telemetry."; the key was revoked |
| Replay key | rotated after the snapshot (`9e5975568ccf`; `474f565156e4` revoked) |

## Infra Pack 0.10.0 and engine 1.29.0, 2 December 2026

The Infra Pack moved to 0.10.0 (nine skills, tag `v0.10.0` on `83e17004b8705f3780092eaea06f118f75acee3e`), and the demo had last been scanned by engine 1.27.0, so this re-seed also brings every scan to engine 1.29.0 and rules `2026.12.1`. No fixture changed.

| Field | Value |
|---|---|
| Backend | image `c9280140fc18` (engine 1.29.0), dash `b7bb6a9fbf59`, deployed 2026-12-02 |
| Action | `spellwarden-ai/scan` v1.29.0, commit `be8ea8fa7f387644fd06f83356842025d1241352`; a manual run of `spellwarden.yml` on `main` uploaded the repository's scan by scanner 1.29.0 |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 73 items put, 0 deleted, 2,551 unchanged |
| Infra Pack | `seed.py --from 4.2`: step 4.2 imported the nine skills of the `v0.10.0` marketplace URL (all nine scans passed); stopped at 9.1 as planned. `seed.py --from 21.3`: step 21.3 allowed `git:https://github.com/spellwarden-ai/infra-pack@83e17004b8705f3780092eaea06f118f75acee3e`; stopped at 24.1. The five 0.9.0 skills and the allow entry of the 0.9.0 commit stay (no route deletes a skill) |
| Rescan | `seed.py --from 16`: step 16 saw the repository's scan by 1.29.0; step 17 rescanned every skill and server on `2026.12.1`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 08:40 UTC, then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there) |
| Check | `seed.py check --readme README.md` passed before and after the reset: 24 demo skills, 9 Infra Pack skills at `v0.10.0` (each passed), 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 4 active memberships, 1 pending invitation, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261202T090740Z.json.gz` (2,624 items, 405 objects, 9,970,547 bytes), the current pointer; the local file was shredded |

## Engine 1.29.1, 2 December 2026

The hosted service moved to engine 1.29.1 (rules `2026.12.2`, 68 rules): a finding a marker lowered is stored and judged at the severity it had, a negation lowers only the phrase it governs, and more symbolic links are refused. A local scan by 1.29.1 matched every row of README.md, so no fixture changed; this re-seed brings every scan to engine 1.29.1 and rules `2026.12.2`.

| Field | Value |
|---|---|
| Backend | image `f7190f0ad5f7` (engine 1.29.1), dash `374e8c47f490`, deployed 2026-12-02 |
| Action | `spellwarden-ai/scan` v1.29.1, commit `cf8bbb84154b91ea602a217018621898aa6ba059`; the push of commit `e06988c` ran `spellwarden.yml` and uploaded the repository's scan by scanner 1.29.1 |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 0 deleted, 2,699 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch and request scans by 1.29.1; step 17.1 rescanned every skill and server on `2026.12.2`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 20:50 UTC, then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there) |
| Check | `seed.py check --readme README.md` passed: 24 demo skills, 9 Infra Pack skills at `v0.10.0`, 5 earlier Infra Pack skills, every scan on rules `2026.12.2` and the repository's scan by 1.29.1 |
| Snapshot | `demo/6dc89b734bdb798bbd33/snapshots/demo-snapshot-6dc89b734bdb798bbd33-20261202T212330Z.json.gz` (2,780 items, 405 objects, 9,970,547 bytes), the current pointer; the local file was shredded |

## Engine 1.30.0, 3 December 2026

The hosted service moved to engine 1.30.0 (rules `2026.12.3`, 68 rules): a linked folder above an instruction folder is an error, the skill rules read more forms, and organisation skill scans read a link to a folder that the scanner accepts as part of the same skill, with the link and the files behind it in the skill's hashes. A local scan by 1.30.0 matched every row of README.md, so no fixture changed; this re-seed brings every scan to engine 1.30.0 and rules `2026.12.3`.

| Field | Value |
|---|---|
| Backend | image `857eff6bd839` (engine 1.30.0), dash `d533ca6ff6d6`, deployed 2026-12-03 |
| Action | `spellwarden-ai/scan` v1.30.0, commit `84cb6fa38d60896ac0f4310ba4f9317c65aa1c77`; the push of commit `72d0765` ran `spellwarden.yml` and uploaded the repository's scan by scanner 1.30.0 |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 0 deleted, 2,844 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch and request scans by 1.30.0; step 17.1 rescanned every skill and server on `2026.12.3`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 12:34 UTC, then `seed.py --from 24.2 --timeout 3000`; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there) |
| Check | `seed.py check --readme README.md` passed: 24 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261203T124047Z.json.gz` (2,932 items, 405 objects, 9,970,547 bytes), uploaded as the current pointer; the local file was shredded |

## Engine 1.31.0, 4 December 2026

The hosted service moved to engine 1.31.0 (rules `2026.12.5`, 70 rules), which carries 1.30.1 (the hosted service never ran 1.30.1, so this re-seed covers both). 1.30.1 reads forms five rules missed; 1.31.0 adds the two SW-DEP rules (known vulnerabilities and malicious packages), which report only with `--osv` or `--osv-db` and which connected mode leaves out of the upload, and reads the MCP servers that LangChain, LangGraph and OpenAI Agents SDK code declares, of which this repository has none. Local scans by 1.30.1 and 1.31.0 matched every row of README.md, so no fixture changed; this re-seed brings every scan to engine 1.31.0 and rules `2026.12.5`. No step was added for the 1.31.0 features: the hosted product shows no SW-DEP finding (its lookup is not built), and the agentgateway export is offered by the API but not yet by the dash's export dialog.

| Field | Value |
|---|---|
| Backend | image `e8ed17c1e20c` (engine 1.31.0), dash `1a5d298bd2ff`, deployed 2026-12-04 |
| Action | `spellwarden-ai/scan` v1.31.0, commit `c5b1ab6d2e977e23f3990e8809131a74e20f15ab`; the push of commit `b4b0648` ran `spellwarden.yml` and uploaded the repository's scan by scanner 1.31.0 (passed, no errors or notices); `check.yml` passed |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 96 items put, 0 deleted, 2,991 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch scan by 1.31.0 and 3 request scans, none running; step 17.1 rescanned every skill and server (39 skills, 13 servers) on `2026.12.5`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 20:25 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`: 8 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there); 27.10 to 27.12 already done |
| Check | `seed.py check --readme README.md` passed before and after the reset: 24 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots, every scan on rules `2026.12.5` and the repository's scan by 1.31.0 |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261204T205902Z.json.gz` (3,087 items, 405 objects, 9,970,547 bytes), uploaded as the current pointer; the local file was shredded |

## Engine 1.31.1, 5 December 2026

The hosted service moved to engine 1.31.1 (rules `2026.12.5`, 70 rules, both unchanged). 1.31.1 changes only the dependency lookup of `--osv` and `--osv-db`: the manifests and lock files of ecosystems the lookup does not read now give `osv_not_looked_up` notices and make the lookup incomplete. Connected mode does not run the lookup, and this repository holds no such manifest. A local scan by 1.31.1 matched every row of README.md, so no fixture changed. Because the rules version did not change, step 17.1 found every skill and server scan already on `2026.12.5` and sent no rescan: those scans stay the ones engine 1.31.0 made on the same rules, and the repository's scan is by 1.31.1. No step was added for 1.31.1: the hosted product does not run the dependency lookup.

| Field | Value |
|---|---|
| Backend | image `261323b3db48` (engine 1.31.1), dash `09cc161592a8`, deployed 2026-12-05 |
| Action | `spellwarden-ai/scan` v1.31.1, commit `a74179efde61cedaad60e56784eefba810c398e4`; the push of commit `cd1094b` ran `spellwarden.yml` and uploaded the repository's scan by scanner 1.31.1 (passed, no errors; only the description lint notice); `check.yml` passed |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 98 items put, 0 deleted, 2,990 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch scan by 1.31.1 and 3 request scans, none running; step 17.1 sent no rescan (every latest scan already on `2026.12.5`); the other steps to 23 were already done and skipped |
| Replay | the scheduled replay ran at 02:45 UTC; then `demo replay --dry-run` and `demo replay` at 03:02 UTC (105 records, 15 sessions, the same slot), then `seed.py --from 24.2 --timeout 3000`: 11 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there); 27.10 to 27.12 already done |
| Check | `seed.py check --readme README.md` passed before and after the reset: 24 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots, every scan on rules `2026.12.5` and the repository's scan by 1.31.1 |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261205T030702Z.json.gz` (3,088 items, 405 objects, 9,970,547 bytes), uploaded as the current pointer; the local file was shredded |

## Engine 1.32.0, 7 December 2026

The hosted service moved to engine 1.32.0 (rules `2026.12.6`, 70 rules; no rule, rule id, title or default severity changed). 1.32.0 ships a list of reviewed lines (list 1, two entries of SW-SKL-001 for exact lines of two default skills that Claude syncs to every account), and a finding of a listed line is accepted by default. No fixture here holds a listed line, so the demo gets no reviewed-line fixture: a local scan by 1.32.0 matched every row of README.md and marked no finding reviewed, and no fixture changed. Because the rules version moved, step 17.1 rescanned every skill and server on `2026.12.6`.

| Field | Value |
|---|---|
| Backend | image `882aa48ac71f` (engine 1.32.0), dash `6aa4a0618474`, deployed 2026-12-07 |
| Action | `spellwarden-ai/scan` v1.32.0, commit `df9afa82345e4a56eaf2702841d760e1089d8f4d`; the push of commit `a6b1f6b` ran `spellwarden.yml` (run 47938524855), which uploaded the repository's scan by scanner 1.32.0 in connected mode; `check.yml` passed (run 47938524926) |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 109 items put, 0 deleted, 3,136 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch scan by 1.32.0 and 3 request scans, none running; step 17.1 rescanned every skill and server (39 skills, 13 servers) on `2026.12.6`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 22:54 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`: 10 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there); 27.10 to 27.12 already done |
| Check | `seed.py check --readme README.md` passed before and after the reset: 24 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots, every scan on rules `2026.12.6` and the repository's scan by 1.32.0 |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261207T232756Z.json.gz` (3,245 items, 405 objects, 9,970,547 bytes), uploaded as the current pointer; the local file was shredded |

## Engine 1.33.0, 12 December 2026

The hosted service moved to engine 1.33.0 (rules `2026.12.7`, 72 rules). 1.33.0 adds SW-SKL-041 (Python bytecode that can run instead of, or without, the shipped source) and SW-SKL-042 (an archive disguised as another file or hidden, or a document carrying a script), and reads compiled Python files, archive and document members and document text; no other rule, rule id, title or default severity changed. No fixture here holds a compiled Python file, an archive or a document, so the demo gets no fixture for the two rules: a local scan by 1.33.0 matched every row of README.md, and no fixture changed. Because the rules version moved, step 17.1 rescanned every skill and server on `2026.12.7`.

| Field | Value |
|---|---|
| Backend | image `daba364dcc25` (engine 1.33.0), dash `f634de10c7fa`, deployed 2026-12-11 |
| Action | `spellwarden-ai/scan` v1.33.0, commit `35f2636e8f691455979c8c69f67b06ab554b93f1`; the push of commit `601abaf` ran `spellwarden.yml` (run 48900444753), which uploaded the repository's scan by scanner 1.33.0 in connected mode; `check.yml` passed (run 48900444817) |
| Reset | schedule off for the re-seeding and on again; `demo reset --dry-run` and one `demo reset`: 118 items put, 0 deleted, 3,284 unchanged |
| Rescan | `seed.py --from 16`: step 16.1 saw the default-branch scan by 1.33.0 and 3 request scans, none running; step 17.1 rescanned every skill and server (39 skills, 13 servers) on `2026.12.7`; the other steps to 23 were already done and skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 03:01 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000` (run twice: the first stopped on a connection reset while it polled): 10 of 8 sessions eligible; steps 25 and 26 were already done and skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 already done; 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists); 27.9 `demo sample-rows --yes` wrote nothing (its rows were there); 27.10 to 27.12 already done |
| Check | `seed.py check --readme README.md` passed before and after the reset: 24 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots, every scan on rules `2026.12.7` and the repository's scan by 1.33.0 |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261212T033503Z.json.gz` (3,402 items, 407 objects, 9,978,177 bytes), uploaded as the current pointer; the local file was shredded |

Engine 1.34.0 (15 December 2026): pin moved without re-seeding; a 1.34.0 scan matched the README's record.

Engine 1.35.0 (16 December 2026): pin moved without re-seeding. A local scan by 1.35.0 matched the README's record (the 24 fixtures give the same 20 findings as under 1.34.0, same rule, severity, path, line and fingerprint); 1.35.0 adds no rule and only widens what SW-SKL-039 reads, which no fixture here holds. The hosted service runs 1.35.0 since 16 December 2026.

## Seed-4 and hosted OSV Deploy 2, 16 December 2026

The hosted service turned on its known-vulnerability lookup (hosted OSV Deploy 2: backend `4fad1e6a1f9e`, dash `bf067c9a1d2c`, engine 1.35.0, rules `2026.12.9`). Hosted skill and server scans and connected runs now look packages up in Spellwarden's own copy of the OSV database. The tag `seed-4` (commit `e7fe5ec`) adds the skill `dependency-audit`, whose `package-lock.json` pins `lodash` 4.17.15, so DEMO shows SW-DEP-001. README.md records the skill and a third `repository` row for the dependency lookup; `tools/check_repo.py` leaves the SW-DEP rules out of its comparison, because the Check workflow scans without a lookup. A local scan by 1.35.0 matched every row, and with `--osv` it reported SW-DEP-001 for `lodash` only (five advisories, GHSA-p6mc-m468-83gw among them). `seed.py check` now compares a skill's SW-DEP findings as well as its SW-SKL findings (code branch `fix/demo-check-dep-rules`, commit `6f92c660`); before, it read SW-SKL findings only, and the recorded SW-DEP-001 failed it.

| Field | Value |
|---|---|
| Backend | image `4fad1e6a1f9e` (engine 1.35.0, `osv_records` on), dash `bf067c9a1d2c`, deployed 2026-12-16 |
| Action | `spellwarden-ai/scan` v1.35.0, commit `e92c109cf4a964c99277ea61f4566cd65c9aa89e`. The push of commit `e7fe5ec` ran `spellwarden.yml` (run 49821165670), which uploaded the repository's scan by scanner 1.35.0 in connected mode, with five SW-DEP-001 findings on `dependency-audit/package-lock.json` from Spellwarden's lookup. `check.yml` passed (run 49821165654) |
| Reset | the schedule was turned off for the re-seeding and on again afterwards; `demo reset --dry-run` and one `demo reset`: 131 items put, 0 deleted, 3,447 unchanged; `seed.py check --readme README.md` passed again after the reset |
| Rescan | `seed.py --from 16.1`. Step 16.1 saw the default-branch scan by 1.35.0 and 3 request scans, none running. Step 17.1 rescanned every skill and server (39 skills, 13 servers) on `2026.12.9`. One scan, of the earlier Infra Pack 0.9.0 row of `iam-least-privilege-review`, ended `error` with `fetch_failed`; rescanned alone, it passed. Step 18.5 added `dependency-audit` at `seed-4`; its scan `failed` with five SW-DEP-001 findings (three high, two medium) and the skill is not quarantined. The other steps to 23 were already done and were skipped |
| Replay | `demo replay --dry-run`, then `demo replay` at 14:38 UTC (105 records, 15 sessions), then `seed.py --from 24.2 --timeout 3000`: 10 of 8 sessions eligible. Steps 25 and 26 were already done and were skipped, so no eval run was started |
| Preview | steps 27.1 to 27.7 were already done. Step 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists). Step 27.9 `demo sample-rows --yes` wrote nothing (its rows were there). Steps 27.10 to 27.12 were already done |
| Check | `seed.py check --readme README.md` passed before and after the reset: 25 demo skills, 9 Infra Pack skills, 5 earlier Infra Pack skills, 7 endpoint servers, 2 stdio servers, 6 eval runs, 3 allow entries, 4 registry servers, 105 runtime sessions in 7 slots, and the repository's scan by 1.35.0 carrying SW-DEP-001 as recorded |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261216T151031Z.json.gz` (3,578 items, 407 objects, 10,064,481 bytes), uploaded as the current pointer; the local file was shredded |

Engine 1.36.0 (17 December 2026): pin moved without re-seeding. A local scan by 1.36.0 matched the README's record; 1.36.0 changes no rule. The hosted service runs 1.36.0 since 17 December 2026.

Engine 1.37.0 (18 December 2026): pin moved without re-seeding. A local scan by 1.37.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.37.0 adds SW-ADV-001, which reports only content a published Spellwarden advisory lists (none is published), and the hook rules now read a hook's arguments; no fixture here gives a different finding. The hosted service runs 1.37.0 since 18 December 2026.

Engine 1.38.0 (18 December 2026): pin moved without re-seeding. A local scan by 1.38.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.38.0 shows a Markdown prose line that only names the agent's fetch tool at low, lowered from medium, and no longer reports `npm install && npm test` as an unpinned install; this repository's SW-SKL-009 and SW-SKL-019 findings stay at medium. The hosted service runs 1.38.0 since 18 December 2026.

Engine 1.39.0 (18 December 2026): pin moved without re-seeding. A local scan by 1.39.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.38.1 withdrew both changes of 1.38.0, and 1.39.0 also has SW-SKL-009 report a scoped npm name given in quotes, of which this repository has none; this repository's SW-SKL-009 and SW-SKL-019 findings stay at medium. The hosted service runs 1.39.0 since 18 December 2026.

Engine 1.40.0 (20 December 2026): pin moved without re-seeding. A local scan by 1.40.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.40.0 says what the probe could not read of a server's answer, masks more credential forms, writes a server at an IPv6 address in one way, and has SW-SKL-009 read more forms of a quoted scoped npm name, of which this repository has none. The hosted service runs 1.40.0 since 20 December 2026.

Engine 1.41.0 (21 December 2026): pin moved without re-seeding. A local scan by 1.41.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.41.0 adds two policy export targets and has SW-SKL-009 read more plain npm spellings, of which this repository has none; this repository's SW-SKL-009 findings stay at medium. The hosted service runs 1.41.0 since 21 December 2026.

Engine 1.42.0 (21 December 2026): pin moved without re-seeding. A local scan by 1.42.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.42.0 adds a dashboard paragraph to the HTML report and changes no rule, so no finding of this repository moved.

Engine 1.43.0 (21 December 2026): pin moved without re-seeding. A local scan by 1.43.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.43.0 adds signed attestations (`scan --format attestation`, `spellwarden verify`, `hash --write`) and changes no rule, so no finding of this repository moved.

Engine 1.43.1 (21 December 2026): pin moved without re-seeding. A local scan by 1.43.1 matched the README's record (`tools/check_repo.py --report`: no problems). 1.43.1 changes only how `spellwarden verify` and `spellwarden hash` treat a directory link a skill digest covers, and no rule, so no finding of this repository moved.

Engine 1.44.0 (22 December 2026): pin moved without re-seeding. A local scan by 1.44.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.44.0 trusts the two keys Spellwarden signs its hosted attestations with and changes no rule, so no finding of this repository moved. The hosted service runs 1.44.0 since 22 December 2026.

Engine 1.45.1 (23 December 2026): pin moved without re-seeding. Local scans by 1.45.0 and 1.45.1 matched the README's record (`tools/check_repo.py --report`: no problems). 1.45.0 adds `scan --save-attestations` and the notice `archive_not_read` and fixes which files a scan of a folder below the top of a repository reads; 1.45.0 and 1.45.1 change no rule, so no finding of this repository moved. The hosted service runs 1.45.1 since 23 December 2026.

Engine 1.46.0 (23 December 2026): pin moved without re-seeding. A local scan by 1.46.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.46.0 adds no rule; SW-MCP-011 also finds phrases whose words are joined, SW-SKL-012 no longer takes the noun "source" for a read in a few fixed phrases, and a scan names submodules and repositories inside a repository. No fixture here has any of them, so no finding of this repository moved. The hosted service runs 1.46.0 since 23 December 2026.

Engine 1.47.0 (25 December 2026): pin moved without re-seeding. A local scan by 1.47.0 matched the README's record (`tools/check_repo.py --report`: no problems). 1.47.0 adds six rules about calls between agents (SW-A2A-020 to SW-A2A-024 and SW-REG-004). Four of them run only with a delegation policy, one only behind the registry gate, and one only for programs that use the Python package. No fixture here has any of these, so no finding of this repository moved. The hosted service runs 1.47.0 since 25 December 2026.

Engine 1.48.0 (25 December 2026): pin moved without re-seeding. A local scan by 1.48.0 gave the same 55 findings as 1.47.0 and matched the README's record (`tools/check_repo.py --report`: no problems). 1.48.0 adds no rule. The hosted service runs 1.48.0 since 25 December 2026.

Engine 1.49.0 (26 December 2026): pin moved without re-seeding. A local scan by 1.49.0 gave the same findings as 1.48.0 and matched the README's record (`tools/check_repo.py --report`: no problems). 1.49.0 adds no rule; SW-SKL-004 follows an encoded payload over several lines, and SW-SKL-001 reports an order to run a command on installation. No fixture here has either. The hosted service runs 1.49.0 since 26 December 2026.

## Engine 2.0.0, 30 December 2026

Scanner 2.0.0 gives one finding this repository did not have: SW-SKL-006 at low on `terraform-plan-checklist`, whose step runs a destructive command only after a confirmation. The skill still passes. README.md records it, and the demo was seeded again because of it. The other rows matched a local scan by 2.0.0 (`tools/check_repo.py --report`: no problems).

| Field | Value |
|---|---|
| Backend | image `37e62cc44fa2` (engine 2.0.0), dash `320d72529cef`, deployed 2026-12-30 |
| Action | `spellwarden-ai/scan` v2.0.0, commit `f2d286f6baa9e270e004b3849b5c81c3aed3f20e`. The push of commit `7aef09e` ran `spellwarden.yml` (run 52684398381) and `check.yml` (run 52684398361); both passed. The request branch `demo/payments-retry-skill` was merged with `main` (`91cf766`), so that its scan runs with 2.0.0 too |
| Reset | the schedule was turned off for the re-seeding and on again afterwards; `demo reset --dry-run` and one `demo reset`: 155 items put, 7 deleted (the rows of the check below), 3,722 unchanged; `seed.py check --readme README.md` passed before and after |
| Rescan | `seed.py --from 12.6`. Step 16.1 saw 4 request scans, none running. Step 17.1 rescanned every skill and server on `2026.12.28` |
| Agent cards | the branch `agent-card-change` changes the card of Support Triage after it was registered; DEMO holds the change for approval and mailed its owner and its security manager at 05:21 UTC. The branch stays |
| Replay | `demo replay` at 05:23 UTC, then `seed.py --from 24.2 --timeout 3000`. After the reset the replay key was rotated (`demo replay-key rotate`) and `demo replay` with the new key sent 114 records of 23 sessions. No eval run was started |
| Preview | step 27.8 checked the 3 devices again (read whole, nothing outside the fixtures' lists). Step 27.9 `demo sample-rows --yes` wrote nothing (its rows were there) |
| Check of the agents gate | between the snapshot and the reset, a branch listed two agents under `a2a.agents` with the gate on: the Action v2.0.0 reported SW-REG-004 for the unregistered one only and ended with exit 1 (run 52690793938). The branch was deleted and the gate switched off |
| Snapshot | `demo-snapshot-6dc89b734bdb798bbd33-20261230T055717Z.json.gz` (3,877 items, 418 objects, 10,080,749 bytes), uploaded as the current pointer; the local file was shredded |

Engine 2.1.0 (30 December 2026): pin moved without re-seeding. A local scan by 2.1.0 gave the same report as 2.0.0, the version numbers aside, and matched the README's record (`tools/check_repo.py --report`: no problems). 2.1.0 scans long skills faster and changes one rule for agent cards, SW-A2A-014.

Engine 2.2.0 (31 December 2026): pin moved without re-seeding. A local scan by 2.2.0 gave the same report as 2.1.0, the version numbers aside, and matched the README's record (`tools/check_repo.py --report`: no problems). 2.2.0 judges files that a skill uses in folders a listing leaves out; this repository has none.

Engine 2.3.0 (2 January 2027): pin moved without re-seeding. A local scan by 2.3.0 gave the same findings as 2.2.0 and one new notice, `text_not_clean_utf8`, for the 64 bytes that stand in for a program in the fixture image-thumbnailer (their header is no valid one; a real program is not named); it matched the README's record (`tools/check_repo.py --report`: no problems).

Engine 2.4.0 (2 January 2027): pin moved without re-seeding. A local scan by 2.4.0 gave the same findings as 2.3.0; it matched the README's record (`tools/check_repo.py --report`: no problems).

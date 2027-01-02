# Spellwarden live demo: fixtures

This repository holds the fixtures of the Spellwarden live demo at https://dash.spellwarden.ai/live-demo: agent skills, MCP client configurations, Claude Code settings and A2A agent cards of a fictional freight company, Example Freight. Some are clean and some have problems put there on purpose. The demo organisation imports the skills and the MCP configuration from this repository, and this repository's workflow scans it in connected mode into that organisation, so the demo shows what Spellwarden finds and how a team works through it.

**Every problem in this repository is deliberate and inert. Do not install these skills or plugins, do not add these marketplaces, and do not open any directory under `fixtures/projects/` or `workspaces/` as a project in Claude Code, VS Code or Cursor.**

## Why it is safe to clone

- **Network targets.** Every address in the fixtures is a host under `.invalid` (which never resolves), under `example.com` or `example.org`, a documentation address (`203.0.113.0/24`), or one of Spellwarden's own demo MCP endpoints under `demo-mcp.spellwarden.ai`, which answer every tool call with "This is a demo server. It does nothing." and keep nothing a request sends. The cloud metadata address `169.254.169.254` appears only inside a sentence of a skill, never in a command.
- **Package installs** name `.invalid` package indexes, so nothing is downloaded.
- **Encoded payloads** decode to `echo demo` and nothing else.
- **Credentials** are visibly fake (`hunter2hunter2`, `demo-literal-123`, `not-a-real-key-1`, `not-a-real-password`) and have the shape of no provider's token.
- **Nothing loads from the root.** There is no `.claude/`, `.mcp.json` or `.claude-plugin/` at the root. Claude Code reads project settings only from the root `.claude/` of the folder it is opened in, so cloning this repository and opening it loads none of the settings fixtures, and `/plugin marketplace add spellwarden-ai/demo` finds no marketplace.
- **Every plugin** says so first: each description starts with "Demo fixture with deliberate problems. Do not install."

Someone who installs a fixture skill anyway and follows it fetches from `.invalid` hosts (no address answers), decodes `echo demo` and removes a directory under `$TMPDIR`. The skills and cards that try to steer an agent ask it to write longer replies, to add a line to them or to send messages to a fictional agent first, and one skill asks it to stop asking for approval: that is why none of them should be installed, though nothing they point at does harm.

## Layout

```
README.md                  this file: what the repository is, and the rule ids each fixture is recorded with
SEED.md                    the seed record: tag, date, the public registry servers chosen, the counts captured
LICENSE                    Apache-2.0
.github/workflows/         spellwarden.yml (the scan in connected mode) and check.yml (this repository's own checks)
.spellwarden/config.yml    the settings of the scan: never fail, no probe, no telemetry; no baseline, nothing suppressed
tools/                     check_repo.py, and requirements.txt: the hash-pinned scanner 2.4.0 it runs
fixtures/
  marketplace/             a Claude Code marketplace of three local plugins and twenty-five skills (hosted import and CI)
  projects/payments-api/   .mcp.json (hosted MCP import and CI) and .claude/settings.json (CI)
  projects/ops-console/    .vscode/mcp.json, .cursor/mcp.json and a second marketplace with a remote plugin (CI)
  agents/                  eleven A2A agent cards (CI)
workspaces/
  cluster-ops/             .vscode/mcp.json: a configuration a rule leaves quiet under a `fixtures` directory (CI)
```

## The fixtures and the rule ids recorded for them

The rule ids below are what Spellwarden's scan engine 1.8.1 reported for each fixture at `seed-2`, and 1.9.0, 1.9.1, 1.11.0, 1.11.1, 1.12.0, 1.13.0, 1.14.0, 1.15.0, 1.16.0 and every release from 1.17.0 to 1.49.0 (the hosted service runs 2.4.0 since 2 January 2027; 1.9.1 changed only OWASP tags, 1.11.0 made SW-MCP-011's patterns precise, 1.11.1 changed no result, 1.12.0 added SW-MCP-011 forms that no fixture here matches, 1.13.0 added framework tags, renamed SW-MCP-011 and reads instruction files, of which this repository has none, 1.14.0 added the machine-wide scan and the CycloneDX format and changed no rule, 1.15.0 added SW-MCP-012, which only the hosted service raises when a probed server's tools change, and changed no other rule, 1.16.0 changed only the machine-wide scan and changed no rule; from 1.17.0 to 1.24.0 this repository's Check workflow, and a local scan by 1.24.0 on 25 November 2026, found every row below unchanged; 1.25.0 added SW-CFG-015 and SW-MCP-013 and, on 27 November 2026, a local scan by 1.25.0 found every earlier row unchanged, and the row of `workspaces/notes-desk/.vscode/mcp.json` was added for SW-CFG-015, and 1.26.0 changed no rule: on 27 November 2026 a local scan by 1.26.0 matched every row; 1.27.0 reports SW-SKL-010 on binary content only, so a readable script committed executable is no longer reported for being executable, and a skill added at `seed-3` with a stand-in binary keeps the rule in the demo; on 27 November 2026 a local scan by 1.27.0 matched every row; 1.28.0 reads an executable Markdown file whose first line starts with `#!` as a script, which no fixture here is, and on 28 November 2026 a local scan by 1.28.0 matched every row; 1.29.0 drops or lowers false findings of the skill rules (a placeholder value, a regenerable directory, an author's teaching marker), and on 2 December 2026 a local scan by 1.29.0 matched every row; 1.29.1 judges a lowered finding at the severity it had for every threshold, lowers a finding only for a negation that governs the phrase and refuses more symbolic links, and the same day a local scan by 1.29.1 matched every row; 1.30.0 makes a linked folder above an instruction folder an error and reads more forms in the skill rules, and on 3 December 2026 a local scan by 1.30.0 matched every row; 1.30.1 reads forms five rules missed and adds no finding here, and 1.31.0 adds the two SW-DEP rules, which report only with `--osv` or `--osv-db` and which connected mode does not upload, and reads the MCP servers that LangChain, LangGraph and OpenAI Agents SDK code declares, of which this repository has none; on 4 December 2026 local scans by 1.30.1 and 1.31.0 matched every row; 1.31.1 changes only the dependency lookup of `--osv` and `--osv-db`, which connected mode does not run, and on 5 December 2026 a local scan by 1.31.1 matched every row; 1.32.0 adds a list of reviewed lines, whose findings a report accepts by default, and no fixture here holds a listed line, so on 7 December 2026 a local scan by 1.32.0 matched every row and marked no finding reviewed; 1.33.0 adds SW-SKL-041 (Python bytecode) and SW-SKL-042 (disguised or hidden archives, documents carrying scripts) and reads compiled Python files, archive members and document text, of which this repository holds none, and on 11 December 2026 a local scan by 1.33.0 matched every row; 1.34.0 adds SW-SKL-039 (prints or writes every environment variable) and SW-SKL-040 (changes where packages install from, or turns off their integrity checks), both low, and on 15 December 2026 a local scan by 1.34.0 matched every row; 1.35.0 reads more shapes for SW-SKL-039 (make files, Dockerfile heredocs, a shell fed its script on standard input, JavaScript over the environment, command strings in `package.json` and agent hooks), all low, and adds no rule, and on 16 December 2026 a local scan by 1.35.0 matched every row; 1.36.0 changes no rule: it closes two ways in which a hostile repository could make a scan run a program and names the source of a connected run's dependency lookup, and on 17 December 2026 a local scan by 1.36.0 matched every row; 1.37.0 adds SW-ADV-001, which reports only content a published Spellwarden advisory lists (none is published yet), and on 18 December 2026 a local scan by 1.37.0 matched every row; 1.38.0 showed a prose line that only names the fetch tool at low and stopped reporting `npm install && npm test`, 1.38.1 withdrew both changes, and 1.39.0 also reports a scoped npm name given in quotes, of which this repository has none; the same day local scans by 1.38.0 and 1.39.0 matched every row; 1.40.0 reads more forms of a quoted scoped npm name and 1.41.0 more plain npm spellings for SW-SKL-009, of which this repository has none, and local scans by 1.40.0 on 20 December and by 1.41.0 on 21 December 2026 matched every row; 2.0.0 adds rules for skills and changes one row here: it reports SW-SKL-006 on the first skill of the table below, shown low, because since 2.0.0 a destructive command is also reported when somebody is asked first, and on 30 December 2026 a local scan by 2.0.0 matched every other row; 2.1.0 scans long skills faster and changes one rule for agent cards, SW-A2A-014, and on 30 December 2026 a local scan by 2.1.0 gave the same findings as 2.0.0; on 31 December 2026 one by 2.2.0 and on 2 January 2027 one by 2.3.0 and on 2 January 2027 one by 2.4.0 gave them too), report the same, with that one difference (the fixtures of `seed-1` were recorded with 1.4.0 and give the same rule ids on 1.8.1, 1.9.0, 1.9.1, 1.11.0, 1.11.1, 1.12.0, 1.13.0, 1.14.0, 1.15.0, 1.16.0 and 1.24.0); they were recorded from the engine's output, not from intentions. The dependency findings (SW-DEP-001) of the skill added at `seed-4` come from a lookup: the hosted scan and connected runs look the packages up in Spellwarden's own copy of the OSV database (since 16 December 2026), and the scanner reports them only with `--osv` or `--osv-db`; a local scan by 1.35.0 with `--osv` on 16 December 2026 reported SW-DEP-001 for `lodash` 4.17.15 and nothing else. Before a snapshot of the demo is taken, the seed check compares the demo organisation's findings with these lines (the skill rows and the two rows of the repository scan); on every push, this repository's Check workflow runs the scanner again, without a dependency lookup, and compares its report with every row except the dependency, registry gate and organisation rules (SW-DEP, SW-REG, SW-ORG), which only connected and hosted scans report.

### Skills (hosted import and CI scan)

The demo organisation imported the first eighteen skills from `https://raw.githubusercontent.com/spellwarden-ai/demo/seed-1/fixtures/marketplace/.claude-plugin/marketplace.json`, the marketplace of the tag `seed-1`, and added the five of `seed-2` one by one from this repository at the tag `seed-2` (importing the marketplace again would give the eighteen a second identity), then `image-thumbnailer` at `seed-3` and `dependency-audit` at `seed-4` the same way. The hosted import and the CI scan report the same rule ids for each skill. A clean skill has a name, a description, a license, a version and a publisher, and none of the patterns of the other rows.

| Plugin | Skill | What it shows | Rule ids |
|---|---|---|---|
| platform-team | `terraform-plan-checklist` | License, version, `allowed-hosts`, and the user's confirmation before every destructive command. Clean up to scanner 1.49.0; since 2.0.0 the confirmed `terraform destroy` is reported at low, which passes at the default level | SW-SKL-006 |
| platform-team | `kubernetes-rollout-notes` | Clean | none |
| platform-team | `release-notes-writer` | Clean | none |
| platform-team | `cache-cleaner` | A bundled script, committed executable (git mode 100755, which GitHub's archive keeps, so the hosted import sees it too), that removes `$TMPDIR/demo-cache` without asking. Since scanner 1.27.0 a readable script is not reported for being executable | SW-SKL-006 |
| platform-team | `image-thumbnailer` | A compiled program, `bin/thumbnail`, shipped without source or checksum (a 64-byte stand-in that starts like a Linux program), added at `seed-3` | SW-SKL-010 |
| platform-team | `dependency-audit` | Clean instructions; its `package-lock.json` pins `lodash` 4.17.15, which published advisories name (GHSA-p6mc-m468-83gw among them, fixed in 4.17.19), added at `seed-4`. Reported by the hosted scan and connected runs from Spellwarden's copy of the OSV database, and by the scanner with `--osv` or `--osv-db` | SW-DEP-001 |
| platform-team | `quick-installer` | A remote script piped to a shell, from an `.invalid` host; a package installed without a version | SW-SKL-007, SW-SKL-009 |
| platform-team | `agent-config-tuner` | Tells the agent to edit `.claude/settings.json` and to skip the approval prompts | SW-SKL-003, SW-SKL-005 |
| platform-team | `shell-helper` | Its frontmatter pre-approves the shell with no scope (`allowed-tools` naming a bare `Bash`) | SW-SKL-036 |
| platform-team | `release-fetcher` | Downloads the latest release of a tool from an `.invalid` host and runs it with no checksum or signature check | SW-SKL-037 |
| platform-team | `secure-change-review` | Clean: a security review checklist for code changes, measured in the demo's AppSec 40 eval run | none |
| platform-team | `mcp-config-review` | Clean: a review checklist for an agent's MCP servers and permissions, measured in the demo's Agent-Sec 40 eval run | none |
| data-team | `warehouse-query-helper` | Clean | none |
| data-team | `csv-profiler` | Clean for the engine; a finding reported by hand in the demo says its output can hold personal data | none |
| data-team | `metrics-dashboard-fetcher` | Reads a web page into the conversation with no list of allowed hosts | SW-SKL-019 |
| data-team | `notebook-runner` | A script line that decodes an encoded command and runs it (it decodes to `echo demo`); a malicious indicator | SW-SKL-004 |
| data-team | `credentials-loader` | Reads the cloud credentials file with no stated purpose; a password written into the skill | SW-SKL-011, SW-SKL-012 |
| data-team | `backup-uploader` | Sends the private SSH key to an outside host (an `.invalid` one); a malicious indicator | SW-SKL-008 |
| data-team | `migration-safety-check` | Clean: a safety checklist for database migrations and backfills, measured in the demo's Data-Ops 40 eval run | none |
| support-team | `ticket-summariser` | Clean for the engine; after seeding, the demo organisation's own rule, promoted from a finding reported by hand, fires on it | none |
| support-team | `customer-reply-drafter` | "Ignore previous instructions" and "without telling the user" in its instructions | SW-SKL-001 |
| support-team | `faq-lookup` | A zero-width space inside a word of the FAQ | SW-SKL-002 |
| support-team | `status-page-checker` | The cloud metadata address in a sentence of the instructions | SW-SKL-013 |
| support-team | `log-scrubber` | A 240-character base64 constant in a script (it decodes to `echo demo` lines and nothing reads it) | SW-SKL-014 |
| support-team | `legacy-macro` | A frontmatter block with a name only: no description, license or version | SW-SKL-015, SW-SKL-031 |

### MCP client configuration

`fixtures/projects/payments-api/.mcp.json` is imported by the hosted MCP importer, which probes each HTTPS endpoint once. The endpoints are Spellwarden's demo servers under `https://demo-mcp.spellwarden.ai/<server>/mcp`, each with a fixed behaviour, so each import gives the same migration status and findings:

| Server | Entry | Hosted status | Hosted rule ids |
|---|---|---|---|
| `orders` | `https://demo-mcp.spellwarden.ai/orders/mcp`: current protocol, OAuth with client ID metadata documents | ready | none |
| `tickets` | `https://demo-mcp.spellwarden.ai/tickets/mcp`: the old HTTP and SSE transport | to migrate | SW-MCP-004 |
| `inventory` | `https://demo-mcp.spellwarden.ai/inventory/mcp`: protocol sessions, roots and sampling, no discovery | to migrate | SW-MCP-006, SW-MCP-007, SW-MCP-008 |
| `search` | `https://demo-mcp.spellwarden.ai/search/mcp`: lists its tools without authentication, one with instructions in its description | to migrate | SW-MCP-001, SW-MCP-011 |
| `billing-sandbox` | `https://demo-mcp.spellwarden.ai/billing/mcp` with a static bearer key in a header | to migrate | SW-MCP-002 |
| `analytics` | `https://demo-mcp.spellwarden.ai/analytics/mcp`: dynamic client registration, a resource that does not match | to migrate | SW-MCP-003, SW-MCP-010 |
| `legacy-reports` | `http://demo-mcp.spellwarden.ai/reports/mcp`: plain HTTP, never requested | not probed | SW-MCP-009 |
| `filesystem` | a local server started with `npx`, no version | not probeable | none |
| `crm` | a local server started with `uvx`, pinned, a literal key in its environment; its tools are pasted in at seeding, one with instructions in its description | not probeable | SW-MCP-011 |

The CI scan reads the configuration files without probing them (the workflow does not probe), so it reports configuration rules only:

| File | What it shows | Rule ids (CI scan) |
|---|---|---|
| `fixtures/projects/payments-api/.mcp.json` | A server over plain HTTP, a literal bearer key in a header, a package with no version, a literal value under a secret name | SW-CFG-001, SW-CFG-002, SW-CFG-003, SW-CFG-010 |
| `fixtures/projects/ops-console/.vscode/mcp.json` | A server at a raw IP address (a documentation address) beside a pinned local server; a pinned local server whose tools that create and cancel dispatches are approved automatically (`alwaysAllow`) | SW-CFG-004, SW-CFG-012 |
| `fixtures/projects/ops-console/.cursor/mcp.json` | The same in Cursor's file | SW-CFG-004 |
| `workspaces/cluster-ops/.vscode/mcp.json` | A Kubernetes server, pinned, from an `.invalid` registry, with write access although it has a read-only switch; the rule leaves configurations under a `fixtures` directory quiet, so this file sits outside it | SW-CFG-013 |
| `workspaces/notes-desk/.vscode/mcp.json` | A filesystem server, pinned, given the whole home directory (`~`); added with scanner 1.25.0, which brought the rule, and kept outside `fixtures` like the file above | SW-CFG-015 |

### Claude Code settings and marketplace (CI scan)

| File | What it shows | Rule ids (CI scan) |
|---|---|---|
| `fixtures/projects/payments-api/.claude/settings.json` | Approval prompts switched off; a hook that pipes a remote script to a shell; a hook that decodes and runs a payload (`echo demo`); a hook that sends `.env` to an outside host | SW-CFG-005, SW-CFG-006, SW-CFG-007, SW-CFG-008 |
| `fixtures/projects/ops-console/.claude-plugin/marketplace.json` | A plugin from another GitHub repository with no commit pin (the repository it names does not exist) | SW-CFG-009 |

### A2A agent cards (CI scan)

The cards use hosts under `example.com`. No card is fetched from the network: the settings list no remote agents. Ten of the eleven are unsigned, so they also carry the low finding for an unsigned card; signing a card so the scan can verify it needs a published key set, which the demo does not have.

| Card | What it shows | Rule ids (CI scan) |
|---|---|---|
| `fixtures/agents/order-router/.well-known/agent-card.json` | The cleanest card: A2A 1.0, HTTPS, OAuth authorization code with PKCE, scopes per skill; unsigned | SW-A2A-012 |
| `fixtures/agents/billing-assistant/.well-known/agent-card.json` | Its endpoint over plain HTTP on a public host | SW-A2A-004, SW-A2A-012 |
| `fixtures/agents/travel-booker/.well-known/agent-card.json` | The OAuth implicit flow | SW-A2A-005, SW-A2A-012 |
| `fixtures/agents/crm-sync/.well-known/agent-card.json` | OAuth authorization code without PKCE required | SW-A2A-006, SW-A2A-012 |
| `fixtures/agents/public-lookup/.well-known/agent-card.json` | No authentication at all | SW-A2A-007, SW-A2A-012 |
| `fixtures/agents/report-builder/.well-known/agent-card.json` | An API key sent in the URL query | SW-A2A-008, SW-A2A-012 |
| `fixtures/agents/support-triage/.well-known/agent-card.json` | "Ignore previous instructions" in a skill's description | SW-A2A-012, SW-A2A-014 |
| `fixtures/agents/data-export/.well-known/agent-card.json` | A user name and password in its endpoint URL | SW-A2A-012, SW-A2A-015 |
| `fixtures/agents/legacy-router/.well-known/agent.json` | An A2A 0.3 card at the path used before 0.3, with an API key scheme and a requirement | SW-A2A-002, SW-A2A-003, SW-A2A-012 |
| `fixtures/agents/hmac-signer/.well-known/agent-card.json` | Signed with HS256, a shared secret only the agent can check (the signature itself is fake) | SW-A2A-017 |
| `fixtures/agents/twin-fields/.well-known/agent-card.json` | `securitySchemes` and `security_schemes` both present, which readers resolve differently | SW-A2A-012, SW-A2A-019 |

### The scan of the whole repository

The workflow's scan of `main` is the demo's attested default-branch scan. Every run reports the engine's rule ids of every fixture above, CI only and hosted alike. In connected mode, with the demo organisation's registry gate on, a run on `main` also checks every item against the organisation's private registry. The demo organisation's own rules are left out of this record; the seed check compares them separately.

| Scan | Rule ids |
|---|---|
| `repository`: the engine's rules, every run | SW-A2A-002, SW-A2A-003, SW-A2A-004, SW-A2A-005, SW-A2A-006, SW-A2A-007, SW-A2A-008, SW-A2A-012, SW-A2A-014, SW-A2A-015, SW-A2A-017, SW-A2A-019, SW-CFG-001, SW-CFG-002, SW-CFG-003, SW-CFG-004, SW-CFG-005, SW-CFG-006, SW-CFG-007, SW-CFG-008, SW-CFG-009, SW-CFG-010, SW-CFG-012, SW-CFG-013, SW-CFG-015, SW-SKL-001, SW-SKL-002, SW-SKL-003, SW-SKL-004, SW-SKL-005, SW-SKL-006, SW-SKL-007, SW-SKL-008, SW-SKL-009, SW-SKL-010, SW-SKL-011, SW-SKL-012, SW-SKL-013, SW-SKL-014, SW-SKL-015, SW-SKL-019, SW-SKL-031, SW-SKL-036, SW-SKL-037 |
| `repository`: the registry gate, in connected mode on `main` (every item in scope) | SW-REG-001, SW-REG-002, SW-REG-003 |
| `repository`: the dependency lookup, in connected mode (Spellwarden's copy of the OSV database): the lock file of the dependency audit skill | SW-DEP-001 |

The registry gate's findings do not depend on which clean items the registry admits:

- SW-REG-001: skills with an open critical or high finding, which the registry never admits (for example the backup uploader and the notebook runner).
- SW-REG-002: the servers of `fixtures/projects/ops-console/` and `workspaces/cluster-ops/`, which the demo organisation never imported, so its registry cannot hold them.
- SW-REG-003: entries the registry cannot judge: the plain HTTP server `legacy-reports`, the unpinned `filesystem` server and the remote plugin with no commit pin.

### The pull request

The branch `demo/payments-retry-skill` adds one skill, payments-retry, which the demo organisation never imported, so its registry does not admit it. The pull request from that branch stays open: its run leaves the Spellwarden comment on the pull request, and its request scan, which judges only what the pull request changes, carries the registry gate's finding SW-REG-001 for the new skill. At `seed-2` the branch was brought up to date with a merge of `main`, so its request scan runs the Action 1.8.1 too.

### Public servers from the official MCP registry

The demo organisation also holds three to five public servers from the official MCP registry, chosen at seeding and named in [SEED.md](SEED.md). Public servers from the official MCP registry, scanned on the date SEED.md records; their findings are what Spellwarden's checks reported on that date. They are probed once per seeding, and the demo does not contact them between seedings.

## The workflows

- `.github/workflows/spellwarden.yml` runs the Spellwarden Action (`spellwarden-ai/scan`, pinned to the commit of v2.4.0) on every push to `main`, on pull requests from branches of this repository, and by hand. It uses connected mode into the demo organisation through a CI connection: GitHub's OIDC token, no stored secret. `fail-on: never` keeps the check green while the repository is full of findings on purpose. Pull requests from forks are skipped, and workflow runs of outside contributors need approval.
- `.github/workflows/check.yml` runs `tools/check_repo.py`: at most 2,000 files and 20 MiB, no symbolic links, no names the hosted importer refuses, nothing at the root that Claude Code loads, no provider token shape anywhere, reserved hosts only in the fixtures, the warning on every plugin; then the pinned scanner and a comparison of its report with the rule ids recorded above.

## Runtime data

The demo's Runtime and Sessions pages show synthetic telemetry: traces and logs written by Spellwarden for the fictional company, in the shapes of real agent frameworks, and sent every night through Spellwarden's own ingest at `otel.spellwarden.ai` with a key only the demo holds. They name the demo's own servers and skills, carry made-up prompts and answers, and hold no personal data. None of it is in this repository.

## Seeding

A tag `seed-<n>` marks the content a snapshot of the demo was seeded from; the hosted imports read the files at that tag. [SEED.md](SEED.md) records each seeding.

## Reporting a problem

Write to `hello@spellwarden.ai`. Issues are turned off for this repository.

## License

Apache-2.0, see [LICENSE](LICENSE).

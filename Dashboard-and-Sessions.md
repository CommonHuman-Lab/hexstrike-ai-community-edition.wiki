NyxStrike ships a full React dashboard alongside the MCP server. Once the server is running, open [http://localhost:8888](http://localhost:8888) to access it. Every feature described here is also reachable via the MCP API — the dashboard and the AI agent share the same session state.

---

## Dashboard Pages

| Page | What It Does |
|---|---|
| **Dashboard** | KPI cards (total sessions, tools run, findings), resource monitoring via SSE (CPU, RAM, disk), tool availability by category, GitHub version update check |
| **Sessions** | Create, browse, and manage sessions. Filter by type, status, target |
| **Session Workbench** | 4-tab operator view for a specific session: Workflow, Findings, Notes, Timeline |
| **Tasks** | Live process management: pause, resume, terminate OS-level tool processes; cancel AI tasks |
| **Reports** | Cross-session reporting: KPI cards, timeline, breakdown by tool/target, severity badges, AI analysis sessions |
| **Run Tool** | Ad-hoc tool execution with favorites, recent targets, run history comparison, and output streaming |
| **Wordlists** | REST-managed wordlist library with fuzzy best-match by criteria |
| **Settings** | LLM provider config, API token, theme, performance mode |

---

## Sessions

Sessions are the core unit of work. Every recon run, pentest, bug bounty engagement, or CTF challenge is a session.

### Creating a Session

NyxStrike supports 7 creation modes:

| Mode | Description |
|---|---|
| `intelligence` | The Intelligent Decision Engine selects and sequences tools from your target + objective description |
| `manual` | Operator picks every tool and step manually |
| `from_template` | Clone a saved session template |
| `ai_recon` | LLM builds a recon pipeline: subdomain enum → live host probing → port scanning → web surface mapping |
| `ai_profiling` | LLM-driven deep technology and service profiling on a known target |
| `ai_vuln` | Vulnerability hunting: high-impact CVEs, SQLi, XSS, RCE — ranked by severity |
| `ai_osint` | OSINT collection: emails, employees, exposed JS secrets, leaked credentials |

### Attack-Chain Preview

Before starting an `intelligence`-mode session, the planner shows the full proposed workflow:

- Total steps and estimated runtime
- Risk level classification
- Per-tool breakdown:
  - Objective match % (how relevant the tool is to your goal)
  - Noise score (detectability)
  - New capabilities unlocked (what artifacts this step produces)

You can accept, tweak individual steps, or regenerate the plan before any tool runs.

---

## Session Workbench

The workbench is a 4-tab interface that appears when you open a session.

### Workflow Tab

- **Live step runner** — execute each tool step-by-step or let the chain run automatically
- **Stop process** — terminate a running tool mid-execution
- **Chain suggestions** — after each step, the engine parses output for artifacts (URLs, IPs, domains, ports) and suggests logical next tools with confidence scores
- **Apply chain** — accept a suggestion to queue the next step automatically
- **Add / remove tools** — modify the plan on the fly
- **Per-tool timeout enforcement** — inactivity watchdog and max runtime cap per step

### Findings Tab

Per-session vulnerability records. Each finding includes:

| Field | Description |
|---|---|
| Title | Short finding name |
| Severity | Critical / High / Medium / Low / Info |
| CVE | Optional CVE identifier |
| Evidence | Raw output or screenshot supporting the finding |
| Recommendation | Suggested remediation |
| Tags | Freeform labels |
| Status | Open / Confirmed / False Positive / Remediated |

Session risk level is auto-recalculated based on the highest active finding severity.

### Notes Tab

Full operator note-taking inside the session:

- Folder-based organisation
- Full-text search across all session notes
- Markdown editor (SimpleMDE) with preview
- Upload `.md` files from disk
- Download individual notes as `.md`
- Notes are also the target for AI-generated session reports

### Timeline Tab

Chronological audit trail of every action taken in the session: tool executions, finding additions, note saves, AI analysis runs, and report generation events.

---

## Artifact Chaining

After a step completes, the **Chain Suggestion Engine** (`sessionDetailUtils.ts`) does the following:

1. Parses tool output with pattern matchers for URLs, IPs, domains, and ports
2. Maps extracted artifacts to compatible parameters on candidate next-step tools
3. Scores each suggestion by confidence (artifact quality × tool relevance)
4. Blocks sensitive parameters (auth tokens, credentials, API keys) from auto-population
5. Presents the ranked suggestions in the Workflow tab for operator approval

You always review and approve before the next step runs.

---

## AI Session Features

### AI Session Analysis

Trigger from the workbench. The LLM reads the full run log for the session and produces structured findings (title, severity, evidence, recommendation) that are stored in the session's Findings tab.

### AI Follow-up Session

After a session completes, you can generate a follow-up session. The LLM:

1. Loads prior session findings and run logs
2. Identifies gaps and high-value attack surface not yet covered
3. Generates a prioritised workflow for a new session — each step includes tool, parameters, and a human-readable reason

The follow-up session is created in the same session list and can be run immediately.

### AI Session Report

Generates a full structured report for the session:

- LLM executive summary
- Per-finding breakdown with severity and evidence
- Recommendations section
- Saved automatically to the session's Notes tab as a `.md` file

A floating **ReportGenerationBubble** tracks generation progress and survives page navigation — you can leave the session workbench while the report generates and return to it.

### Standard Report

Instant structured Markdown report without LLM involvement — aggregates all findings, step logs, and session metadata.

---

## Process Management (Tasks Page)

Every tool execution spawns a tracked OS process. The Tasks page provides live visibility and control:

| Action | What It Does |
|---|---|
| **View** | Live process status, runtime, progress — streamed via SSE |
| **Pause** | Send SIGSTOP to the process |
| **Resume** | Send SIGCONT to resume a paused process |
| **Terminate** | Kill the process immediately |
| **Cancel AI Task** | Cancel an in-flight AI analysis or report generation (separate from tool processes) |

---

## Reports Page

The Reports page provides a cross-session view:

- KPI cards: total sessions, findings by severity, tools run
- Timeline of session activity
- Breakdown by tool, target, and category
- AI analysis sessions with severity badges
- Export options for findings and run summaries

---

## Wordlist Management

Wordlists are managed through a full REST CRUD interface:

- Upload, rename, and delete wordlists
- Fuzzy best-match: given a target type and criteria (e.g. "subdomain bruteforce, large"), the system returns the best-matching wordlist from the library
- Tool parameter optimization uses this matching to auto-select wordlists during intelligence-planned sessions

---

## Theme System

One-click theme switcher with live preview. Some of the available themes:

- Dark Ops
- Candy Pop
- Solarized
- Unicorn
- Forest

---

## Global Command Palette

Press `Ctrl+K` (or `Cmd+K` on macOS) from anywhere in the dashboard to open the command palette:

- Jump to any page instantly
- Trigger tool runs
- Compare previous run outputs
- Search sessions and findings
# Role Intelligence

A work-history analysis skill that reconstructs professional contributions from Slack, GitHub, and Jira.

Role Intelligence looks beyond task completion and code authorship to identify the full range of contributions someone makes at work: ideas, strategic planning, technical direction, initiative ownership, collaboration, and implementation.

It turns evidence from connected work systems into a structured professional profile, project inventory, competency assessment, job-title recommendations, and resume accomplishments.

## What it does

The skill analyzes work activity to produce:

1. **Work inventory** — A normalized record of meaningful activities, with links to supporting evidence.
2. **Project inventory** — Related activities grouped into projects and initiatives.
3. **Competency profile** — Demonstrated technical, strategic, analytical, and leadership capabilities.
4. **Job-title recommendations** — The three job titles that best reflect the user's demonstrated responsibilities and capabilities.
5. **Resume accomplishments** — Evidence-backed resume bullets tailored to each recommended title.
6. **Career analysis** — An explanation of the findings, supporting evidence, uncertainties, and potential gaps.

The skill distinguishes between work personally implemented by the user and work they conceived, shaped, directed, or influenced. It does not assume that the person who wrote the code necessarily originated or led the underlying work.

## Repository structure

```text
role-intelligence/
├── SKILL.md
├── README.md
├── .gitignore
├── config/
│   ├── organization.example.yaml
│   └── organization.local.yaml
├── references/
│   ├── contribution-framework.md
│   ├── competency-framework.md
│   ├── job-title-framework.md
│   └── resume-writing-guide.md
├── schemas/
│   ├── activity.schema.json
│   ├── project.schema.json
│   └── career-profile.schema.json
├── data/
│   └── processed/
└── reports/
```

`organization.example.yaml` documents the configuration structure and can be committed.

`organization.local.yaml` contains the actual organization, repository, channel, and identity settings. It is local-only and must not be committed.

## Setup

### 1. Install or make the skill available

Place the `role-intelligence` directory in a location your agent environment recognizes as a skill directory.

The skill's entry point is `SKILL.md`. The agent should also have access to the `references/` and `schemas/` directories.

The exact installation location depends on the agent environment. Keep the directory structure intact when installing or linking it.

### 2. Connect the source systems

The skill is designed to use connected tools for:

- **Slack:** Searching messages, retrieving thread context, resolving user identity, and obtaining permalinks.
- **GitHub:** Searching repositories, commits, pull requests, reviews, issues, and discussions.
- **Jira:** Searching issues, comments, changelogs, and linked work.

Connect the relevant accounts and confirm that the agent can access the necessary read/search operations.

The skill does not assume that every integration exposes every operation. It should discover available capabilities before attempting an analysis.

### 3. Create the local configuration

Copy the example configuration:

```bash
cp config/organization.example.yaml config/organization.local.yaml
```

Edit `config/organization.local.yaml` with the actual organization and source settings.

The local configuration should look like this:

```yaml
organization:
  name: "Black Wealth Data Center"
  github_slug: "Black-Wealth-Data-Center"
  github_url: "https://github.com/Black-Wealth-Data-Center"
  atlassian_site: "blackwealthdatacenter.atlassian.net"
  domain: "blackwealthdata.org"

identity:
  github_username: null
  git_emails: []

slack:
  channels:
    - design
    - ai-process
    - data

github:
  repositories:
    - name: bwdc-frontend
      local_directory: bwdc-frontend

    - name: bwdc-containers
      local_directory: bwdc-containers

    - name: bwdc-internal-ingestion
      local_directory: bwdc-internal-ingestion

    - name: rwed-dbt
      local_directory: rwed-dbt

local:
  git_root: "$HOME"
```

#### Configuration notes

**Organization**

- `name` is the human-readable organization name.
- `github_slug` is the exact GitHub organization slug.
- `github_url` is the base URL used to construct links to commits and repositories.
- `atlassian_site` identifies the Jira site.
- `domain` can help corroborate the user's Git commit identity.

**Identity**

- `github_username` can be left as `null` if the skill should resolve the authenticated user through the GitHub integration.
- `git_emails` should contain the email addresses associated with the user's local Git commits. Add known work and alternate commit addresses as needed.

**Slack**

List the channels to search in the initial analysis. Use channel names without the `#` prefix.

The initial configuration scopes discovery to:

- `#design`
- `#ai-process`
- `#data`

The skill searches these channels independently and prioritizes messages authored by the user. Relevant thread replies can be retrieved for context.

**GitHub**

Each repository has two fields:

- `name`: The repository name on GitHub.
- `local_directory`: The directory containing its local clone.

These values do not have to match. The local directory is resolved relative to `local.git_root`.

**Local Git**

`git_root` identifies the directory containing local repository clones.

In this configuration, `$HOME` means the user's home directory (`~`). For example, the skill resolves the first repository to:

```text
~/bwdc-frontend/
```

The local Git fallback is used when GitHub integration access is blocked or incomplete. The skill inspects only the repositories explicitly listed in the configuration; it does not recursively search the home directory or inspect unrelated repositories.

### 4. Keep local configuration out of Git

Add this to `.gitignore`:

```gitignore
config/organization.local.yaml
```

Do not commit the populated configuration file. It contains organization-specific information and local filesystem details.

The example configuration should remain in the repository with placeholder values so another user can create their own local configuration.

## Interacting with the skill

Once the skill is available to your agent and the source integrations are connected, interact with it conversationally.

You do not need to provide a manually assembled list of projects or accomplishments. The purpose of the skill is to reconstruct that information from the available evidence.

### Start a comprehensive analysis

A good initial prompt is:

> Use the Role Intelligence skill to reconstruct my professional contributions from Slack, GitHub, and Jira. Follow the full workflow in SKILL.md. Start by checking the configuration and connected source capabilities, then collect evidence, group related work into projects, and build my competency profile. Recommend the three job titles that best reflect my actual capabilities and responsibilities, and generate tailored resume bullets for each.

### Run a focused analysis

You can also ask the skill to investigate a particular area:

**Strategic contributions**

> Review my Slack activity for ideas, strategic recommendations, initiatives, and technical direction that I contributed. Identify examples where I shaped a decision or influenced work that someone else implemented.

**Technical contributions**

> Analyze my GitHub activity and local repository history. Identify the most substantive technical work I personally performed, including architecture, data engineering, automation, and applied AI.

**Project reconstruction**

> Reconstruct the major projects I've contributed to by connecting Slack discussions, Jira issues, and GitHub activity. Identify my role in each project and distinguish between work I originated, directed, collaborated on, and implemented.

**Competency assessment**

> Assess my demonstrated competencies across the available evidence. Evaluate depth, ownership, complexity, scope, recurrence, and impact. Distinguish strong evidence from capabilities that are plausible but not yet established.

**Resume development**

> Use the evidence collected by Role Intelligence to develop resume bullets for senior data engineering, applied AI engineering, and technical strategy roles. Preserve my actual contributions, including strategic and intellectual work, rather than describing everything as implementation.

### Review and correct the results

The analysis is intended to be iterative. You should review the evidence and correct interpretations before treating the outputs as a definitive account of your experience.

Examples:

> You have attributed this implementation to me, but I actually proposed the architecture and directed the work. Update the activity and project records to reflect that distinction.

> This Slack discussion was an early proposal, not an implemented initiative. Correct the project status and make sure the resume language does not imply delivery.

> These two project records are actually part of the same initiative. Consolidate them while preserving their individual evidence links.

> This accomplishment is missing an important outcome. Flag it as a follow-up question rather than inventing a metric.

The skill should preserve user-reviewed corrections in subsequent runs.

## Outputs

When file creation is available, the skill produces:

| File                                    | Contents                                           |
| --------------------------------------- | -------------------------------------------------- |
| `data/processed/work-inventory.json`    | Normalized activities and evidence                 |
| `data/processed/project-inventory.json` | Projects and initiatives                           |
| `data/processed/career-profile.json`    | Competencies and job-title recommendations         |
| `reports/resume-bullets.md`             | Tailored resume accomplishments                    |
| `reports/career-analysis.md`            | Findings, methodology, evidence coverage, and gaps |

These are working artifacts, not automatically verified claims. Review the source evidence before using accomplishments in a resume or other professional materials.

## How the analysis works

The skill follows ten phases:

1. **Discover sources and capabilities** — Load configuration, inspect available integrations, and establish source access.
2. **Collect evidence** — Retrieve relevant Slack, GitHub, and Jira records.
3. **Normalize activities** — Convert meaningful evidence into structured records.
4. **Classify contributions** — Identify thought leadership, strategy, technical direction, ownership, implementation, collaboration, and organizational influence.
5. **Group projects** — Connect related work across systems.
6. **Build a competency profile** — Assess demonstrated professional capabilities.
7. **Recommend job titles** — Score and rank three titles against the evidence.
8. **Generate resume accomplishments** — Produce tailored, defensible bullets.
9. **Produce deliverables** — Create structured data and reports.
10. **Quality assurance and human review** — Check attribution, evidence, uncertainty, and accuracy.

## Important limitations

- Results depend on the permissions and historical access available through connected integrations.
- GitHub MCP access may be restricted by organization policies. Local Git clones provide a fallback for configured repositories, but may not contain complete history.
- Slack and Jira search results may be subject to pagination and API limits.
- The skill cannot reliably infer unrecorded work. Important contributions that never appeared in connected systems may need to be supplied by the user.
- Activity volume is not a measure of professional impact.
- Job-title scores are comparative assessments, not guarantees of qualification.
- Confidential work data should be handled according to the organization's applicable policies.

The skill should always disclose which sources and date ranges it actually reviewed, along with material retrieval limitations.

## Maintenance

When adding or changing source coverage:

1. Update `config/organization.example.yaml` if the configuration structure changes.
2. Update the local `organization.local.yaml` separately.
3. Update the relevant discovery instructions in `SKILL.md`.
4. Preserve the distinction between tracked templates and private configuration.
5. Test the skill's configuration loading and source discovery before conducting a full analysis.

When changing output structures, update the corresponding JSON schemas and the instructions that reference them.

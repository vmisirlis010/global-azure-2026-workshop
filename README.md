# Global Azure 2026 — Live Audience Survey Analytics

> **An AI-built, real-time analytics pipeline in Microsoft Fabric — created live on stage at Global Azure 2026.**

![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/Built_with_Copilot-000000?style=for-the-badge&logo=githubcopilot&logoColor=white)

---

## What Is This?

This repository contains the complete source code and artifacts for a **live coding demo** presented at [Global Azure 2026](https://globalazure.net/) (April 2026). During the session, an **AI agent (GitHub Copilot)** builds an entire end-to-end data analytics pipeline in Microsoft Fabric — from raw survey data to a live Power BI dashboard — in under 45 minutes, on stage, in front of a live audience.

The audience participates by scanning a QR code and filling out a short Microsoft Forms survey. Their responses flow through the pipeline in near real-time and appear on a projected Power BI dashboard with 30-second auto-refresh.

## Why This Exists

### The Premise

> *"What if we let an AI agent build an entire analytics pipeline, live, while the audience watches?"*

This presentation explores the intersection of three trends:

1. **AI-assisted development** — GitHub Copilot and AI agents can now generate, deploy, and orchestrate entire data platforms, not just write code snippets
2. **Microsoft Fabric** — A unified analytics platform that brings together data engineering, data science, and business intelligence in one place
3. **Live audience engagement** — Turning a passive conference talk into an interactive experience where the audience IS the data

### The Goal

Demonstrate that an AI coding agent can:
- Create cloud infrastructure (Fabric workspace, lakehouse)
- Build a data pipeline (medallion architecture with Bronze/Silver/Gold layers)
- Design a semantic model (Direct Lake mode with DAX measures)
- Deploy a Power BI dashboard (12 visuals with KPI cards, charts, and branding)
- Do all of this **live**, using natural language prompts, with real audience data flowing through

### What Makes This Different

Most AI demos show code generation in isolation. This demo shows the **full lifecycle** — from infrastructure provisioning to data transformation to visualization — all orchestrated by an AI agent via REST APIs, with zero pre-built artifacts.

---

## Architecture

```
📋 Microsoft Forms  →  📗 Excel (OneDrive)  →  🏠 Fabric Lakehouse
       ↓                      ↓                        ↓
  Audience fills          Auto-saved             OneLake Shortcut
   out survey             responses               points to file
                                                       ↓
                                              ┌────────────────┐
                                              │ 🟫 Bronze      │  Raw ingestion (append)
                                              │    bronze_raw   │
                                              ├────────────────┤
                                              │ ⬜ Silver       │  Cleaned & deduplicated
                                              │ silver_cleaned  │
                                              ├────────────────┤
                                              │ 🟡 Gold        │  Analytics-ready
                                              │ gold_survey_    │  + computed columns
                                              │ analytics       │
                                              └────────┬───────┘
                                                       ↓
                                              📐 Semantic Model
                                              (Direct Lake + 9 DAX measures)
                                                       ↓
                                              📊 Power BI Dashboard
                                              (12 visuals, 30s auto-refresh)
```

For detailed Mermaid diagrams of the full architecture, see [architecture-overview.md](architecture-overview.md).

---

## Repository Structure

```
├── AGENT-INSTRUCTIONS.md        # Complete playbook for the AI agent to follow during the live demo
├── architecture-overview.md     # Detailed architecture with Mermaid diagrams
├── prompt                       # The initial natural language prompt given to the AI agent
├── README.md                    # You are here
│
├── notebooks/
│   ├── 01_Ingest_and_Clean.ipynb   # Bronze + Silver: Excel → Delta tables
│   └── 02_Build_Gold.ipynb         # Gold: Computed columns + analytics table
│
├── semantic-model/
│   ├── model.bim                   # Tabular Model (TMSL) — Direct Lake, 14 columns, 9 DAX measures
│   └── definition.pbism            # Semantic model connection descriptor
│
├── powerbi/
│   ├── report.json                 # Power BI Enhanced Report Format — 12 visual containers
│   └── definition.pbir             # Report ↔ semantic model binding
│
├── presentation/
│   └── Global-Azure-2026-Workshop.pptx   # Slide deck for the session
│
└── qr-code-with-label.png         # QR code for audience to scan (links to Forms survey)
```

---

## The Pipeline in Detail

### Data Source — Microsoft Forms Survey

A 7-question survey collects responses from the live audience:

| # | Question | Example Responses |
|---|----------|------------------|
| 1 | Primary Role | Developer, Architect, Data Engineer, DevOps |
| 2 | Years of Cloud Experience | 0-1, 1-3, 3-5, 5-10, 10+ |
| 3 | Preferred Cloud Platform | Azure, AWS, GCP, Multi-cloud |
| 4 | Fabric Experience | Never heard of it, Heard of it, Tried it, Use it regularly |
| 5 | AI Excitement Rating | 1–10 scale |
| 6 | Favorite Programming Language | Python, C#, JavaScript, TypeScript, Java, Go |
| 7 | Daily Coffee Consumption | 0, 1-2, 3-4, 5+, Tea only! |

### Medallion Architecture

| Layer | Table | Mode | Purpose |
|-------|-------|------|---------|
| **Bronze** | `bronze_raw` | Append | Raw Excel ingestion with sanitized column names and audit columns |
| **Silver** | `silver_cleaned` | Overwrite | Renamed columns, type casting, deduplication (latest per response) |
| **Gold** | `gold_survey_analytics` | Overwrite | Flat analytics table with 4 computed columns |

**Computed columns added in Gold:**

| Column | Logic |
|--------|-------|
| `response_duration_seconds` | `completion_time - start_time` (in seconds) |
| `is_azure_user` | `"Yes"` if `cloud_platform == "Azure"` |
| `has_fabric_experience` | `"Yes"` if `fabric_experience IN ("Yes", "Tried it", "Use it regularly")` |
| `ai_excitement_level` | `"High"` (≥8), `"Medium"` (≥5), `"Low"` (<5) |

### Semantic Model — Direct Lake

The semantic model connects directly to the Gold Delta table with **zero data copying** (Direct Lake mode). It defines **9 DAX measures**:

| Measure | Description |
|---------|-------------|
| Total Responses | Count of all survey responses |
| Avg AI Excitement | Average score on the 1-10 AI excitement scale |
| Azure Users % | Percentage of respondents using Azure |
| Fabric Experienced % | Percentage who have tried or actively use Fabric |
| High AI Excitement % | Percentage with excitement ≥ 8 |
| Response Count | Reusable count for chart visuals |
| Max/Min AI Excitement | Range boundaries for conditional formatting |
| Avg Response Duration | Average time to complete the survey |

### Power BI Dashboard — 12 Visuals

```
┌──────────────────────────────────────────────────────────────────────┐
│  GLOBAL AZURE 2026 — LIVE AUDIENCE INSIGHTS                ● LIVE  │
├──────────┬──────────┬──────────┬──────────┬──────────┬────────────────┤
│  TOTAL   │  AVG AI  │  AZURE   │ FABRIC   │ HIGH AI  │              │
│RESPONSES │EXCITEMENT│ USERS %  │  EXP %   │EXCITE %  │              │
├──────────┴──────────┴──────────┴──────────┴──────────┘              │
│                                                                      │
│  🥧 Who Is in the Room?     📊 AI Excitement Distribution (1-10)    │
│     (Donut: roles)              (Bar chart: excitement scores)      │
│                                                                      │
│  📊 Cloud Platform by       🥧 Favorite Language    📊 ☕ Coffee     │
│     Experience Level            (Donut)               Consumption   │
└──────────────────────────────────────────────────────────────────────┘
```

**Page size:** 1280×720 (optimized for stage projection)
**Auto-refresh:** Every 30 seconds

---

## How the Live Demo Works

### Timing (~45 minutes)

| Step | Duration | What Happens |
|------|----------|-------------|
| Intro + QR code scan | 5 min | Audience scans QR code, fills out survey |
| Architecture overview | 3 min | Walk through the planned pipeline |
| Create workspace + lakehouse | 3 min | AI agent creates Fabric resources via REST API |
| Create OneLake shortcut | 2 min | Manual step — connect OneDrive Excel to lakehouse |
| Build & run Notebook 1 | 7 min | AI generates Bronze + Silver pipeline |
| Build & run Notebook 2 | 5 min | AI generates Gold analytics layer |
| Create semantic model | 5 min | AI deploys Direct Lake model with DAX |
| Create Power BI report | 5 min | AI deploys dashboard with 12 visuals |
| Live dashboard demo | 5 min | Show real audience data flowing through |
| Q&A | 5 min | Wrap-up and discussion |

### The Agent's Playbook

The file [AGENT-INSTRUCTIONS.md](AGENT-INSTRUCTIONS.md) contains the complete step-by-step instructions that GitHub Copilot follows during the demo. It includes:

- Critical rules (e.g., never use `DefaultAzureCredential` in Fabric notebooks)
- Exact REST API calls for each deployment step
- Notebook code with column mappings
- Semantic model specification (TMSL/TOM format)
- Power BI report JSON with all 12 visual containers
- Troubleshooting guide for common deployment issues
- Lessons learned from rehearsals

---

## Prerequisites

To reproduce this demo, you need:

- **Microsoft Fabric** capacity (trial or paid) — [Get a free trial](https://learn.microsoft.com/en-us/fabric/get-started/fabric-trial)
- **Microsoft Forms** — to create the audience survey
- **OneDrive for Business** — Forms auto-saves responses to an Excel file here
- **Azure CLI** (`az`) — for authenticating and calling Fabric REST APIs
- **VS Code** with [GitHub Copilot](https://github.com/features/copilot) — the AI agent that builds everything
- **Python 3.x** with `openpyxl` — used in Fabric notebooks for reading Excel files

### Quick Setup

1. **Create the survey** in Microsoft Forms with the 7 questions listed above
2. **Clone this repo** to your local machine
3. **Open in VS Code** with Copilot enabled
4. **Authenticate** with Azure CLI: `az login`
5. **Run the demo** by prompting the AI agent with the content in [prompt](prompt)

---

## Key Design Decisions

| Decision | Choice | Why |
|----------|--------|-----|
| Excel reading | `pandas` (`pd.read_excel`) | PySpark cannot read `.xlsx` files directly |
| Column sanitization | Regex: `re.sub(r'[^a-zA-Z0-9_]', '_', col)` | Delta Lake rejects spaces and special characters |
| Bronze write mode | Append | Preserves full history; never loses raw data |
| Silver/Gold write mode | Overwrite | Always rebuilds clean from source of truth |
| Deduplication | `ROW_NUMBER()` by `response_id` | Bronze appends create duplicates across runs |
| Gold schema | Single flat table | No joins needed; simple for dashboard queries |
| Semantic model mode | Direct Lake | Zero-copy, no data movement, always fresh |
| Report auto-refresh | 30 seconds | Near real-time feel for live demo |
| Authentication | `notebookutils.credentials.getToken()` | `DefaultAzureCredential` fails in Fabric notebooks |

---

## Lessons Learned

These are real issues encountered during development and rehearsals:

1. **SQL endpoint URL is NOT the lakehouse GUID.** You must call the Lakehouse API to get the real connection string (a random hash like `fl3hyxb...datawarehouse.fabric.microsoft.com`). Using the wrong URL causes the semantic model to deploy but show zero tables.

2. **`definition.pbism` must be minimal** — just `{"version": "1.0"}`. Adding any extra properties (like `datasetReference`) causes a `Workload_FailedToParseFile` error. The full connection format is only for `.pbir` files (reports).

3. **TakeOver + Full Refresh is mandatory** after deploying a semantic model. Without it, the report shows "Data source credentials missing."

4. **Semantic model partitions need `schemaName: "dbo"`** — without this, Direct Lake cannot find the table.

5. **Notebook API runs can fail silently.** If API-triggered notebook runs don't work, running manually in the Fabric Portal is the reliable fallback.

6. **Column names from Forms are long question texts.** The rename mapping in the Silver layer must handle these dynamically.

---

## Technologies Used

| Technology | Purpose |
|-----------|---------|
| [Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/) | Unified analytics platform (workspace, lakehouse, notebooks) |
| [OneLake](https://learn.microsoft.com/en-us/fabric/onelake/) | Unified data lake with shortcuts to OneDrive |
| [Delta Lake](https://delta.io/) | Open table format for the medallion architecture |
| [PySpark](https://spark.apache.org/docs/latest/api/python/) | Data transformation in Fabric notebooks |
| [Direct Lake](https://learn.microsoft.com/en-us/power-bi/enterprise/directlake-overview) | Zero-copy semantic model mode |
| [DAX](https://learn.microsoft.com/en-us/dax/) | Measures and calculations in the semantic model |
| [Power BI](https://learn.microsoft.com/en-us/power-bi/) | Dashboard visualization with auto-refresh |
| [Fabric REST API](https://learn.microsoft.com/en-us/rest/api/fabric/) | Programmatic deployment of all artifacts |
| [GitHub Copilot](https://github.com/features/copilot) | AI agent that orchestrates the entire build |
| [Microsoft Forms](https://forms.microsoft.com/) | Live audience survey data collection |

---

## Adapting This for Your Own Talk

This project is designed to be reusable. To adapt it for your own presentation:

1. **Create your own Forms survey** — customize the questions for your audience
2. **Update `AGENT-INSTRUCTIONS.md`** — adjust the workspace name, column mappings, and visual specifications
3. **Modify the prompt** — edit the [prompt](prompt) file with your own description
4. **Rehearse!** — The agent instructions were refined over multiple rehearsals. Run through the full demo at least twice before presenting live

---

## Presentation

The slide deck is available at [presentation/Global-Azure-2026-Workshop.pptx](presentation/Global-Azure-2026-Workshop.pptx).

---

## Contributing

This is a conference demo project, but contributions are welcome! If you:

- Found a bug in the notebooks or deployment scripts
- Have suggestions for additional visuals or DAX measures
- Want to adapt this for a different data source or event

Feel free to open an issue or submit a pull request.

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## Author

Built with AI assistance for **Global Azure 2026** — the world's largest community-driven Azure event.

> *"The best way to demo the future is to let the future build the demo."*

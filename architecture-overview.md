# Architecture Overview — Global Azure 2026 Workshop
## Real-Time Audience Survey Analytics Pipeline in Microsoft Fabric

---

## 1. End-to-End Architecture

```mermaid
flowchart LR
    subgraph SOURCE["📋 Data Source"]
        FORMS["Microsoft Forms\n'Global Azure 2026 —\nQuick Audience Survey'\n(7 Questions)"]
        EXCEL["Excel File\n(Auto-saved to OneDrive)"]
    end

    subgraph FABRIC["☁️ Microsoft Fabric — 'Global Azure 2026 Workshop'"]
        subgraph LH["🏠 SurveyLakehouse"]
            SHORTCUT["OneLake Shortcut\n(OneDrive → Files/)"]
            subgraph MEDALLION["🥇 Medallion Architecture (Delta Tables)"]
                BRONZE["🟫 Bronze\nbronze_raw"]
                SILVER["⬜ Silver\nsilver_cleaned"]
                GOLD["🟡 Gold\ngold_survey_analytics"]
            end
        end
        SEMANTIC["📐 Semantic Model\n'Survey Analytics'\n(Direct Lake + DAX)"]
        REPORT["📊 Power BI Report\n'Live Survey Dashboard'\n(Auto-refresh 30s)"]
    end

    FORMS -->|"Auto-save"| EXCEL
    EXCEL -->|"OneLake Shortcut"| SHORTCUT
    SHORTCUT -->|"Notebook 1:\nRead .xlsx with pandas"| BRONZE
    BRONZE -->|"Notebook 1:\nClean & Deduplicate"| SILVER
    SILVER -->|"Notebook 2:\nComputed Columns"| GOLD
    GOLD -->|"Direct Lake"| SEMANTIC
    SEMANTIC -->|"Live Connection"| REPORT

    style FORMS fill:#6264A7,color:#fff,stroke:#6264A7
    style EXCEL fill:#217346,color:#fff,stroke:#217346
    style SHORTCUT fill:#0078D4,color:#fff,stroke:#0078D4
    style BRONZE fill:#8B6914,color:#fff,stroke:#8B6914
    style SILVER fill:#C0C0C0,color:#000,stroke:#808080
    style GOLD fill:#FFD700,color:#000,stroke:#DAA520
    style SEMANTIC fill:#F2C811,color:#000,stroke:#F2C811
    style REPORT fill:#F2C811,color:#000,stroke:#F2C811
```

---

## 2. Data Source — Microsoft Forms Survey

The survey **"Global Azure 2026 — Quick Audience Survey"** collects 7 fields from audience members:

| # | Question | Expected Values | Column Type |
|---|----------|----------------|-------------|
| 1 | **Primary Role** | Developer, Architect, Data Engineer, DevOps, etc. | String |
| 2 | **Years of Cloud Experience** | 0-1, 1-3, 3-5, 5-10, 10+ | String |
| 3 | **Preferred Cloud Platform** | Azure, AWS, GCP, Multi-cloud, Other | String |
| 4 | **Fabric Experience** | Never heard of it, Heard of it, Tried it, Use it regularly | String |
| 5 | **AI Excitement Rating** | 1–10 scale | Integer |
| 6 | **Favorite Programming Language** | Python, C#, JavaScript, TypeScript, Java, Go, etc. | String |
| 7 | **Daily Coffee Consumption** | 0, 1-2, 3-4, 5+, Tea only! | String |

Responses auto-save to an **Excel file** in the presenter's OneDrive. A **OneLake shortcut** in the Fabric lakehouse points to this Excel file, making it accessible from notebooks.

---

## 3. Medallion Architecture — Layer Details

```mermaid
flowchart TB
    subgraph BRONZE_LAYER["🟫 BRONZE — Raw Ingestion"]
        direction TB
        B1["Read .xlsx with pandas\n(Spark can't read Excel)"]
        B2["Sanitize column names\n(remove spaces & special chars)"]
        B3["Add audit columns\n(_load_timestamp, _source_file)"]
        B4["Write as Delta table\nMode: APPEND\n(never lose data)"]
    end

    subgraph SILVER_LAYER["⬜ SILVER — Cleaned & Deduplicated"]
        direction TB
        S1["Rename columns\n(Forms question text → short names)"]
        S2["Cast types\n(ai_excitement→int, timestamps)"]
        S3["Deduplicate by response_id\n(keep latest per _load_timestamp)"]
        S4["Select only business columns"]
        S5["Write as Delta table\nMode: OVERWRITE\n(always clean rebuild)"]
    end

    subgraph GOLD_LAYER["🟡 GOLD — Analytics-Ready"]
        direction TB
        G1["Add computed columns:\n• response_duration_seconds\n• is_azure_user (Yes/No)\n• has_fabric_experience (Yes/No)\n• ai_excitement_level (High/Med/Low)"]
        G2["Write as Delta table\nMode: OVERWRITE\n(always fresh)"]
        G3["ONE flat table\n(no star schema)"]
    end

    BRONZE_LAYER --> SILVER_LAYER --> GOLD_LAYER

    style BRONZE_LAYER fill:#F5E6CC,stroke:#8B6914,stroke-width:2px
    style SILVER_LAYER fill:#E8E8E8,stroke:#808080,stroke-width:2px
    style GOLD_LAYER fill:#FFF8DC,stroke:#DAA520,stroke-width:2px
```

### Column Mapping Through Layers

```mermaid
flowchart LR
    subgraph RAW["📄 Excel (Raw)"]
        R1["ID"]
        R2["Start time"]
        R3["Completion time"]
        R4["Primary Role / What is...?"]
        R5["How many years of cloud...?"]
        R6["Which cloud platform...?"]
        R7["Have you used Microsoft Fabric...?"]
        R8["Rate your excitement about AI..."]
        R9["What's your favorite programming...?"]
        R10["How many cups of coffee/tea...?"]
    end

    subgraph CLEAN["⬜ Silver (Cleaned)"]
        C1["response_id"]
        C2["start_time"]
        C3["completion_time"]
        C4["role"]
        C5["cloud_experience"]
        C6["cloud_platform"]
        C7["fabric_experience"]
        C8["ai_excitement"]
        C9["favorite_language"]
        C10["coffee_count"]
    end

    subgraph GOLD["🟡 Gold (Enriched)"]
        G1["+ response_duration_seconds"]
        G2["+ is_azure_user"]
        G3["+ has_fabric_experience"]
        G4["+ ai_excitement_level"]
    end

    R1 --> C1
    R2 --> C2
    R3 --> C3
    R4 --> C4
    R5 --> C5
    R6 --> C6
    R7 --> C7
    R8 --> C8
    R9 --> C9
    R10 --> C10

    C2 & C3 -->|"completion - start"| G1
    C6 -->|"== 'Azure' ?"| G2
    C7 -->|"Tried/Regular?"| G3
    C8 -->|"≥8:High, ≥5:Med, <5:Low"| G4

    style RAW fill:#FFF5EE,stroke:#8B6914
    style CLEAN fill:#F5F5F5,stroke:#808080
    style GOLD fill:#FFFFF0,stroke:#DAA520
```

---

## 4. Notebooks

### Notebook 1: `01_Ingest_and_Clean`
Handles **Bronze** and **Silver** layers in a single notebook.

```mermaid
flowchart TD
    START(["▶ Run Notebook 1"]) --> C1
    C1["Cell 1: Configuration\nSet Excel path, table names"]
    C1 --> C2
    C2["Cell 2: Bronze — Read & Write\n• pd.read_excel() → pandas DataFrame\n• Sanitize column names (regex)\n• Add _load_timestamp, _source_file\n• spark.createDataFrame()\n• .write.mode('append').saveAsTable('bronze_raw')"]
    C2 --> C3
    C3["Cell 3: Silver — Clean & Deduplicate\n• Rename: question text → short names\n• Cast: ai_excitement→int, timestamps\n• Deduplicate: ROW_NUMBER by response_id\n• Select business columns only\n• .write.mode('overwrite').saveAsTable('silver_cleaned')"]
    C3 --> DONE(["✅ Bronze + Silver Ready"])

    style START fill:#0078D4,color:#fff
    style DONE fill:#00B294,color:#fff
```

### Notebook 2: `02_Build_Gold`
Creates the **Gold** analytics table with computed columns.

```mermaid
flowchart TD
    START(["▶ Run Notebook 2"]) --> C1
    C1["Cell 1: Configuration\nSet Silver/Gold table names"]
    C1 --> C2
    C2["Cell 2: Build Gold Table\n• Read silver_cleaned\n• Add response_duration_seconds\n• Add is_azure_user (Yes/No)\n• Add has_fabric_experience (Yes/No)\n• Add ai_excitement_level (High/Med/Low)\n• .write.mode('overwrite').saveAsTable('gold_survey_analytics')"]
    C2 --> C3
    C3["Cell 3: Quick Stats\n• Total responses\n• Avg AI excitement\n• Role distribution\n• Platform distribution"]
    C3 --> DONE(["✅ Gold Table Ready for BI"])

    style START fill:#0078D4,color:#fff
    style DONE fill:#FFD700,color:#000
```

---

## 5. Semantic Model — `Survey Analytics`

The semantic model uses **Direct Lake mode** — it connects directly to the Gold Delta table in the lakehouse with zero data copying.

```mermaid
flowchart LR
    subgraph LAKEHOUSE["🏠 SurveyLakehouse"]
        DELTA["Delta Table\ngold_survey_analytics\n(16 columns)"]
    end

    subgraph MODEL["📐 Semantic Model: 'Survey Analytics'"]
        TABLE["Table: gold_survey_analytics\n(14 columns — excludes audit)"]
        subgraph MEASURES["DAX Measures (9)"]
            M1["Total Responses\nCOUNTROWS(...)"]
            M2["Avg AI Excitement\nAVERAGE(ai_excitement)"]
            M3["Azure Users %\nDIVIDE(CALCULATE(...), ...)"]
            M4["Fabric Experienced %\nDIVIDE(CALCULATE(...), ...)"]
            M5["High AI Excitement %\nDIVIDE(CALCULATE(...), ...)"]
            M6["Response Count\nCOUNTROWS(...)"]
            M7["Max AI Excitement\nMAX(ai_excitement)"]
            M8["Min AI Excitement\nMIN(ai_excitement)"]
            M9["Avg Response Duration\nAVERAGE(response_duration_seconds)"]
        end
    end

    DELTA -->|"Direct Lake\n(zero copy)"| TABLE
    TABLE --- MEASURES

    style DELTA fill:#FFD700,color:#000,stroke:#DAA520
    style TABLE fill:#F2C811,color:#000,stroke:#F2C811
```

### DAX Measures Detail

| Measure | DAX Expression | Format | Used In |
|---------|---------------|--------|---------|
| **Total Responses** | `COUNTROWS(gold_survey_analytics)` | Integer | KPI Card |
| **Avg AI Excitement** | `AVERAGE(gold_survey_analytics[ai_excitement])` | `0.0` | KPI Card |
| **Azure Users %** | `DIVIDE(CALCULATE(COUNTROWS(...), [is_azure_user]="Yes"), COUNTROWS(...)) * 100` | `0.0"%"` | KPI Card |
| **Fabric Experienced %** | `DIVIDE(CALCULATE(COUNTROWS(...), [has_fabric_experience]="Yes"), COUNTROWS(...)) * 100` | `0.0"%"` | KPI Card |
| **High AI Excitement %** | `DIVIDE(CALCULATE(COUNTROWS(...), [ai_excitement_level]="High"), COUNTROWS(...)) * 100` | `0.0"%"` | KPI Card |
| **Response Count** | `COUNTROWS(gold_survey_analytics)` | Integer | All Charts |
| **Max AI Excitement** | `MAX(gold_survey_analytics[ai_excitement])` | Integer | Conditional Formatting |
| **Min AI Excitement** | `MIN(gold_survey_analytics[ai_excitement])` | Integer | Conditional Formatting |
| **Avg Response Duration** | `AVERAGE(gold_survey_analytics[response_duration_seconds])` | `0.0` | Insight Metric |

---

## 6. Power BI Report — `Live Survey Dashboard`

**Page:** 1280×720 pixels (optimized for projection), auto-refresh every 30 seconds.

### Report Layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  🎤  GLOBAL AZURE 2026 — LIVE AUDIENCE INSIGHTS                  ● LIVE   │
│  ═══════════════════════════════════════════════════════════════════════════ │
│                                                                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │  TOTAL   │  │  AVG AI  │  │  AZURE   │  │  FABRIC  │  │ HIGH AI  │    │
│  │RESPONSES │  │EXCITEMENT│  │ USERS %  │  │  EXP %   │  │EXCITE %  │    │
│  │  #0078D4 │  │  #FFD700 │  │  #00B294 │  │  #FF8C00 │  │  #E81123 │    │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘    │
│                                                                            │
│  ┌────────────────────────┐  ┌────────────────────────────────────────┐    │
│  │   🥧 DONUT CHART       │  │   📊 CLUSTERED BAR CHART               │    │
│  │   "Who Is in the Room?"│  │   "AI Excitement Distribution (1-10)"  │    │
│  │   role → Response Count│  │   ai_excitement → Response Count       │    │
│  │                        │  │                                        │    │
│  └────────────────────────┘  └────────────────────────────────────────┘    │
│                                                                            │
│  ┌────────────────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │   📊 STACKED BAR       │  │   🥧 DONUT CHART  │  │ 📊 COLUMN CHART  │   │
│  │   "Cloud Platform by   │  │   "Favorite       │  │ "☕ Coffee        │   │
│  │    Experience Level"   │  │   Language"        │  │  Consumption"    │   │
│  │   cloud_experience ×   │  │   favorite_language│  │ coffee_count →   │   │
│  │   cloud_platform       │  │   → Response Count │  │ Response Count   │   │
│  └────────────────────────┘  └──────────────────┘  └──────────────────┘   │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Visual Inventory (12 containers)

```mermaid
flowchart TB
    subgraph HEADER["Header Row"]
        V1["📝 Title Textbox\n'GLOBAL AZURE 2026 —\nLIVE AUDIENCE INSIGHTS'\nBG: #0078D4, White text"]
        V2["🔴 Live Badge\n'● LIVE'\nRed dot indicator"]
    end

    subgraph KPIS["KPI Cards Row (5 cards)"]
        V3["🔵 Total Responses\nMeasure: Total Responses\nAccent: #0078D4\nBG: #F0F6FF"]
        V4["🟡 Avg AI Excitement\nMeasure: Avg AI Excitement\nAccent: #FFD700\nBG: #FFFBEA"]
        V5["🟢 Azure Users %\nMeasure: Azure Users %\nAccent: #00B294\nBG: #E6F9F5"]
        V6["🟠 Fabric Exp %\nMeasure: Fabric Experienced %\nAccent: #FF8C00\nBG: #FFF3E0"]
        V7["🔴 High AI Excite %\nMeasure: High AI Excitement %\nAccent: #E81123\nBG: #FDE8EA"]
    end

    subgraph MID["Middle Row (2 charts)"]
        V8["🥧 Donut Chart\n'Who Is in the Room?'\nCategory: role\nValue: Response Count"]
        V9["📊 Clustered Bar\n'AI Excitement Distribution'\nCategory: ai_excitement\nValue: Response Count\nFill: #0078D4"]
    end

    subgraph BOTTOM["Bottom Row (3 charts)"]
        V10["📊 Stacked Bar\n'Cloud Platform by\nExperience Level'\nCategory: cloud_experience\nSeries: cloud_platform"]
        V11["🥧 Donut Chart\n'Favorite Language'\nCategory: favorite_language\nValue: Response Count"]
        V12["📊 Column Chart\n'☕ Coffee Consumption'\nCategory: coffee_count\nValue: Response Count\nFill: #8B4513"]
    end

    HEADER --> KPIS --> MID --> BOTTOM

    style V1 fill:#0078D4,color:#fff
    style V2 fill:#0078D4,color:#fff
    style V3 fill:#F0F6FF,color:#0078D4,stroke:#0078D4
    style V4 fill:#FFFBEA,color:#DAA520,stroke:#FFD700
    style V5 fill:#E6F9F5,color:#00B294,stroke:#00B294
    style V6 fill:#FFF3E0,color:#FF8C00,stroke:#FF8C00
    style V7 fill:#FDE8EA,color:#E81123,stroke:#E81123
    style V12 fill:#FFF5EE,color:#8B4513,stroke:#8B4513
```

### Card Color Scheme

| Card | Accent | Background | Meaning |
|------|--------|------------|---------|
| Total Responses | `#0078D4` Azure Blue | `#F0F6FF` Light Blue | Headline count |
| Avg AI Excitement | `#FFD700` Gold | `#FFFBEA` Light Yellow | Enthusiasm gauge |
| Azure Users % | `#00B294` Teal | `#E6F9F5` Light Green | Azure adoption |
| Fabric Experienced % | `#FF8C00` Orange | `#FFF3E0` Light Orange | Fabric awareness |
| High AI Excitement % | `#E81123` Red | `#FDE8EA` Light Pink | High energy metric |

---

## 7. Deployment Sequence

```mermaid
sequenceDiagram
    participant Agent as 🤖 AI Agent
    participant API as Fabric REST API
    participant Portal as Fabric Portal
    participant NB as Fabric Notebooks

    rect rgb(240, 246, 255)
        Note over Agent,API: Step 1 — Infrastructure
        Agent->>API: POST /workspaces (create "Global Azure 2026 Workshop")
        API-->>Agent: workspace_id
        Agent->>API: POST /workspaces/{id}/items (create SurveyLakehouse)
        API-->>Agent: lakehouse_id
    end

    rect rgb(255, 248, 220)
        Note over Agent,Portal: Step 2 — Data Connection (Manual)
        Agent->>Portal: Instruct: Create OneLake Shortcut
        Portal->>Portal: Files → New Shortcut → OneDrive → Excel file
    end

    rect rgb(245, 230, 204)
        Note over Agent,NB: Step 3 — Notebooks
        Agent->>API: POST /items (deploy 01_Ingest_and_Clean.ipynb)
        Agent->>API: POST /items (deploy 02_Build_Gold.ipynb)
        Agent->>NB: Run Notebook 1 (Bronze + Silver)
        NB-->>Agent: ✅ bronze_raw + silver_cleaned
        Agent->>NB: Run Notebook 2 (Gold)
        NB-->>Agent: ✅ gold_survey_analytics
    end

    rect rgb(255, 251, 234)
        Note over Agent,API: Step 4 — Semantic Model
        Agent->>API: POST /items (model.bim + definition.pbism)
        API-->>Agent: 202 Accepted + operation URL
        loop Poll until Succeeded
            Agent->>API: GET /operations/{id}
            API-->>Agent: status: Running / Succeeded
        end
    end

    rect rgb(242, 200, 17)
        Note over Agent,API: Step 5 — Power BI Report
        Agent->>API: POST /items (report.json + definition.pbir)
        API-->>Agent: 202 Accepted + operation URL
        loop Poll until Succeeded
            Agent->>API: GET /operations/{id}
            API-->>Agent: status: Succeeded
        end
    end

    Note over Agent,Portal: 🎉 Dashboard live with 30s auto-refresh!
```

---

## 8. Data Flow Summary

```mermaid
flowchart TB
    A["🙋 Audience Member\nscans QR code"] -->|"Fills out survey"| B["📋 Microsoft Forms"]
    B -->|"Auto-save"| C["📗 Excel in OneDrive"]
    C -->|"OneLake Shortcut"| D["📂 Lakehouse Files/"]
    D -->|"pandas read_excel()"| E["🟫 Bronze: bronze_raw\n(append, raw, sanitized cols)"]
    E -->|"rename, cast, dedup"| F["⬜ Silver: silver_cleaned\n(overwrite, clean, 10 columns)"]
    F -->|"add computed cols"| G["🟡 Gold: gold_survey_analytics\n(overwrite, 14 business cols)"]
    G -->|"Direct Lake"| H["📐 Semantic Model\n9 DAX measures"]
    H -->|"Live connection"| I["📊 Power BI Dashboard\n12 visuals, 30s refresh"]
    I -->|"Projected on screen"| J["🎤 Live Presentation"]

    style A fill:#6264A7,color:#fff
    style B fill:#6264A7,color:#fff
    style C fill:#217346,color:#fff
    style D fill:#0078D4,color:#fff
    style E fill:#8B6914,color:#fff
    style F fill:#C0C0C0,color:#000
    style G fill:#FFD700,color:#000
    style H fill:#F2C811,color:#000
    style I fill:#F2C811,color:#000
    style J fill:#0078D4,color:#fff
```

---

## 9. Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Excel reading** | pandas (`pd.read_excel`) | PySpark cannot read `.xlsx` files directly |
| **Column sanitization** | `re.sub(r'[^a-zA-Z0-9_]', '_', col)` | Delta Lake rejects spaces and special characters |
| **Bronze mode** | Append | Preserve history; never lose raw data |
| **Silver/Gold mode** | Overwrite | Always rebuild clean from source of truth |
| **Deduplication** | `ROW_NUMBER()` partitioned by `response_id` | Bronze appends create duplicates across runs |
| **Gold schema** | Single flat table | Simple to query; no joins needed for dashboard |
| **Semantic model** | Direct Lake | Zero-copy, no data movement, always fresh |
| **Report refresh** | 30-second auto-refresh | Real-time feel for live demo |
| **Notebook deployment** | Fabric Items API (JSON format) | Standard Jupyter JSON with lakehouse metadata |
| **Authentication** | `notebookutils.credentials.getToken()` | `DefaultAzureCredential` fails in Fabric notebooks |

---

## 10. Approval Checklist

Please review and confirm:

- [ ] **Workspace name:** "Global Azure 2026 Workshop"
- [ ] **Lakehouse name:** SurveyLakehouse
- [ ] **Medallion layers:** Bronze (append) → Silver (overwrite) → Gold (overwrite)
- [ ] **Gold table:** Single flat table with 4 computed columns
- [ ] **Semantic model:** 9 DAX measures via Direct Lake
- [ ] **Report:** 12 visuals — 2 textboxes, 5 KPI cards, 2 donuts, 2 bar charts, 1 column chart
- [ ] **Report size:** 1280×720 (projection-optimized)
- [ ] **Auto-refresh:** 30 seconds
- [ ] **Color scheme:** Azure Blue / Gold / Teal / Orange / Red accent cards

> **Once approved, I'll start building everything step by step in Fabric using the REST APIs.**

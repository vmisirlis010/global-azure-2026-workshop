# Agent Instructions — Global Azure 2026
## Complete Playbook for Building the Demo Live

> **PURPOSE:** These are instructions for the AI agent (GitHub Copilot) to follow
> when the presenter asks it to build the entire demo architecture during the live
> presentation. The agent should be able to execute all steps correctly in sequence
> when prompted.

---

## Overview

The presenter will ask you to build a real-time audience survey analytics pipeline
in Microsoft Fabric. You need to create:

1. A Fabric workspace and lakehouse
2. An OneLake shortcut to the survey Excel file
3. Two notebooks implementing a simplified medallion architecture
4. A semantic model with DAX measures
5. A Power BI report

**The data source is a Microsoft Forms survey that auto-saves to an Excel file in
OneDrive. A OneLake shortcut points to that Excel file in the lakehouse.**

---

## CRITICAL RULES (Never Violate)

1. **Workspace name:** something along the lines of `Global Azure 2026` check the actual user prompt
2. **Lakehouse name:** `SurveyLakehouse`
3. **NEVER use `DefaultAzureCredential`** in Fabric notebooks — it fails
4. **Use `notebookutils.credentials.getToken()`** for any authentication needs
5. **Always put `%pip install` cells FIRST** — they restart the kernel
6. **Use `pandas` to read Excel** — PySpark cannot read `.xlsx` directly
7. **Use `append` mode for Bronze**, `overwrite` for Silver and Gold
8. **Column names from Forms are long question texts** — you must rename them
9. **The Gold layer is ONE flat table** — no star schema, no dimension tables
10. **Semantic model uses Direct Lake mode** — connects directly to Delta tables
11. **SANITIZE column names BEFORE writing to Delta** — Delta Lake rejects spaces and special chars like ` ,;{}()\n\t=` in column names. Use `re.sub(r'[^a-zA-Z0-9_]', '_', col)` on pandas columns immediately after reading Excel, BEFORE converting to Spark DataFrame
12. **Notebook format must be standard Jupyter JSON** — when deploying via API, use `nbformat`/`cells` JSON structure, NOT VS Code XML cell format. Include `trident.lakehouse` and `dependencies.lakehouse` metadata with lakehouse ID
13. **Assign workspace to a Fabric capacity** — include `capacityId` in the workspace creation body, otherwise notebooks cannot run
14. **MAXIMUM EFFORT on every artifact** — deploy ALL 12 visuals in the Power BI report, ALL 9 DAX measures in the semantic model, and ALL notebook cells. Never skip items or deploy partial implementations. The presenter is on stage — half-built artifacts are unacceptable.
15. **Semantic model SQL endpoint must use the ACTUAL connection string** — do NOT use `<lakehouse-guid>.datawarehouse.fabric.microsoft.com`. You MUST call the Lakehouse API to get `properties.sqlEndpointProperties.connectionString` which looks like `<random-string>.datawarehouse.fabric.microsoft.com`. Using the wrong URL causes blank tables.
16. **Semantic model partition must include `schemaName: "dbo"`** — without this, Direct Lake cannot find the table
17. **After deploying a semantic model, you MUST: (a) TakeOver the dataset, (b) trigger a Full refresh** — this binds the credentials. Without these steps, the report shows "Data source credentials missing"
18. **DAX measures must match ACTUAL survey response values** — the Forms survey uses `"Yes"/"No"` for Fabric experience, NOT `"Tried it"/"Use it regularly"`. Always use `IN {"Yes", "Tried it", "Use it regularly"}` to handle all possible formats
19. **Notebook API runs may fail silently** — if the notebook fails via API `RunNotebook`, tell the presenter to run it manually in the Fabric Portal instead. API-triggered runs have reliability issues with lakehouse attachment.

---

## Step-by-Step Build Instructions

### STEP 1: Create Fabric Workspace

**When the presenter says:** "Create a workspace for our demo"

```bash
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces" \
  --resource "https://api.fabric.microsoft.com" \
  --body '{
    "displayName": "Global Azure 2026 V3",
    "description": "Live audience survey demo — built by AI agent"
  }'
```

Save the returned workspace ID.

If the workspace already exists, list workspaces and find it:
```bash
az rest --method GET \
  --url "https://api.fabric.microsoft.com/v1/workspaces" \
  --resource "https://api.fabric.microsoft.com" \
  --query "value[?displayName=='Global Azure 2026 V3'].id" -o tsv
```

### STEP 2: Create Lakehouse

**When the presenter says:** "Create a lakehouse"

```bash
WORKSPACE_ID="<from step 1>"
az rest --method POST \
  --url "https://api.fabric.microsoft.com/v1/workspaces/$WORKSPACE_ID/items" \
  --resource "https://api.fabric.microsoft.com" \
  --body '{
    "displayName": "SurveyLakehouse",
    "type": "Lakehouse"
  }'
```

### STEP 3: Create OneLake Shortcut (Manual)

**When the presenter says:** "Connect our data source"

> **NOTE:** This step CANNOT be automated via API. Tell the presenter:
> 1. Open `SurveyLakehouse` in Fabric Portal
> 2. Go to **Files** → click **...** → **New shortcut**
> 3. Select **OneDrive** as the source
> 4. Navigate to the Forms Excel file
> 5. Create the shortcut

The Excel file path after shortcut creation will be:
```
/lakehouse/default/Files/<shortcut-folder>/Global Azure 2026 — Quick Audience Survey.xlsx
```

### STEP 3B: Get Lakehouse SQL Endpoint Connection String

**CRITICAL — Do this immediately after creating the lakehouse. You need it for the semantic model later.**

```powershell
$lhProps = az rest --method GET \
  --url "$apiBase/workspaces/$WS/lakehouses/$LAKEHOUSE_ID" \
  --resource "https://api.fabric.microsoft.com" | ConvertFrom-Json

$SQL_ENDPOINT_URL = $lhProps.properties.sqlEndpointProperties.connectionString
# This returns something like: fl3hyxbgeife3lwaxzvr3rsj3q-2caxtue5kdtuxkmhp2g2arpyvy.datawarehouse.fabric.microsoft.com
# Do NOT use the lakehouse GUID — that URL format does NOT work!
```

> **⚠️ LESSON LEARNED:** The SQL endpoint connection string is NOT `<lakehouse-id>.datawarehouse.fabric.microsoft.com`.
> It is a random hash like `fl3hyxbgeife3lwaxzvr3rsj3q-xxx.datawarehouse.fabric.microsoft.com`.
> Using the wrong URL causes the semantic model to deploy successfully but show ZERO tables.
> Always call the Lakehouse API to get the real connection string.

---

### STEP 4: Create Notebook 1 — Ingest and Clean

**When the presenter says:** "Create the ingestion notebook" or "Build the data pipeline"

> **⚠️ CRITICAL — LAKEHOUSE BINDING:**
> When deploying notebooks via the Fabric Items API, you MUST include lakehouse
> metadata in the notebook JSON. Without this, the notebook cannot access the
> lakehouse tables or files and will fail to run.
>
> The notebook JSON metadata MUST contain BOTH:
> 1. `metadata.trident.lakehouse` — with `default_lakehouse`, `default_lakehouse_name`,
>    `default_lakehouse_workspace_id`, and `known_lakehouses`
> 2. `metadata.dependencies.lakehouse` — with `default_lakehouse`, `default_lakehouse_name`,
>    and `default_lakehouse_workspace_id`
>
> Example metadata block:
> ```json
> "metadata": {
>   "trident": {
>     "lakehouse": {
>       "default_lakehouse": "<LAKEHOUSE-ID>",
>       "default_lakehouse_name": "SurveyLakehouse",
>       "default_lakehouse_workspace_id": "<WORKSPACE-ID>",
>       "known_lakehouses": [{"id": "<LAKEHOUSE-ID>"}]
>     }
>   },
>   "dependencies": {
>     "lakehouse": {
>       "default_lakehouse": "<LAKEHOUSE-ID>",
>       "default_lakehouse_name": "SurveyLakehouse",
>       "default_lakehouse_workspace_id": "<WORKSPACE-ID>"
>     }
>   },
>   "kernel_info": {"name": "synapse_pyspark"},
>   "kernelspec": {"name": "synapse_pyspark", "display_name": "Synapse PySpark"}
> }
> ```
>
> **If notebooks still fail via API RunNotebook**, tell the presenter to run them
> manually in the Fabric Portal. API-triggered runs have known reliability issues.

Create notebook `01_Ingest_and_Clean` with these cells:

#### Cell 1: Configuration
```python
# ============================================
# NOTEBOOK 1: Ingest and Clean Survey Data
# ============================================
# Bronze: Raw Excel → Delta (append)
# Silver: Clean, rename, deduplicate (overwrite)

EXCEL_PATH = "/lakehouse/default/Files/Documents/Global Azure 2026 — Quick Audience Survey.xlsx"
BRONZE_TABLE = "bronze_raw"
SILVER_TABLE = "silver_cleaned"
```

#### Cell 2: Bronze — Read Excel and Write Raw
```python
import pandas as pd
import re
from pyspark.sql.functions import current_timestamp, lit

# Read Excel file (pandas required — Spark can't read xlsx)
print("📥 Reading Excel file...")
df_pd = pd.read_excel(EXCEL_PATH, engine='openpyxl')
print(f"✅ Read {len(df_pd)} rows from Excel")
print(f"📋 Original columns: {list(df_pd.columns)}")

# ⚠️ CRITICAL: Sanitize column names BEFORE converting to Spark
# Delta Lake rejects spaces and special chars in column names
df_pd.columns = [re.sub(r'[^a-zA-Z0-9_]', '_', c).strip('_') for c in df_pd.columns]
print(f"📋 Sanitized columns: {list(df_pd.columns)}")

# Convert to Spark and add audit columns
df_bronze = spark.createDataFrame(df_pd) \
    .withColumn("_load_timestamp", current_timestamp()) \
    .withColumn("_source_file", lit(EXCEL_PATH))

# Write to Bronze (append — never lose data)
df_bronze.write.format("delta") \
    .mode("append") \
    .option("mergeSchema", "true") \
    .saveAsTable(BRONZE_TABLE)

row_count = spark.table(BRONZE_TABLE).count()
print(f"✅ Bronze table '{BRONZE_TABLE}' now has {row_count} total rows")
display(spark.table(BRONZE_TABLE).limit(5))
```

#### Cell 3: Silver — Clean and Deduplicate
```python
from pyspark.sql.functions import col, to_timestamp, when, row_number
from pyspark.sql.window import Window

print("🧹 Cleaning data...")
df = spark.table(BRONZE_TABLE)

# Rename columns: Forms uses question text as column names
# We need to map them to short, clean names
cols = df.columns
print(f"📋 Source columns: {cols}")

# Build rename mapping dynamically
# NOTE: Column names are already sanitized (spaces → underscores)
# So match on underscored versions like "start_time" not "start time"
rename_map = {}
for c in cols:
    cl = c.lower()
    if cl == "id":
        rename_map[c] = "response_id"
    elif "start" in cl and "time" in cl:
        rename_map[c] = "start_time"
    elif "completion" in cl and "time" in cl:
        rename_map[c] = "completion_time"
    elif "role" in cl:
        rename_map[c] = "role"
    elif "years" in cl or "cloud_experience" in cl or ("experience" in cl and "fabric" not in cl):
        rename_map[c] = "cloud_experience"
    elif "platform" in cl or "which_cloud" in cl:
        rename_map[c] = "cloud_platform"
    elif "fabric" in cl:
        rename_map[c] = "fabric_experience"
    elif "ai" in cl and "excitement" in cl:
        rename_map[c] = "ai_excitement"
    elif "language" in cl or "programming" in cl:
        rename_map[c] = "favorite_language"
    elif "coffee" in cl:
        rename_map[c] = "coffee_count"
    elif c.startswith("_"):
        rename_map[c] = c  # keep audit columns

for old_name, new_name in rename_map.items():
    df = df.withColumnRenamed(old_name, new_name)

# Type conversions (use guards in case columns were renamed differently)
if "ai_excitement" in df.columns:
    df = df.withColumn("ai_excitement", col("ai_excitement").cast("int"))
if "start_time" in df.columns:
    df = df.withColumn("start_time", to_timestamp("start_time"))
if "completion_time" in df.columns:
    df = df.withColumn("completion_time", to_timestamp("completion_time"))
if "response_id" in df.columns:
    df = df.withColumn("response_id", col("response_id").cast("string"))

# Deduplicate (Bronze appends, so we keep only latest per response)
window = Window.partitionBy("response_id").orderBy(col("_load_timestamp").desc())
df = df.withColumn("_rn", row_number().over(window)) \
       .filter(col("_rn") == 1) \
       .drop("_rn")

# Keep only the columns we need  
keep_cols = ["response_id", "start_time", "completion_time", "role", 
             "cloud_experience", "cloud_platform", "fabric_experience",
             "ai_excitement", "favorite_language", "coffee_count", 
             "_load_timestamp"]
df = df.select([c for c in keep_cols if c in df.columns])

# Write Silver (overwrite — always clean rebuild)
df.write.format("delta") \
    .mode("overwrite") \
    .option("overwriteSchema", "true") \
    .saveAsTable(SILVER_TABLE)

print(f"✅ Silver table '{SILVER_TABLE}' has {df.count()} clean rows")
display(spark.table(SILVER_TABLE).limit(5))
```

### STEP 5: Create Notebook 2 — Build Gold

**When the presenter says:** "Create the analytics layer" or "Build the gold table"

Create notebook `02_Build_Gold` with these cells:

#### Cell 1: Configuration
```python
# ============================================
# NOTEBOOK 2: Build Gold Analytics Table
# ============================================
# One flat table — no star schema needed
# Simple, clean, ready for Power BI

SILVER_TABLE = "silver_cleaned"
GOLD_TABLE = "gold_survey_analytics"
```

#### Cell 2: Create Gold Table
```python
from pyspark.sql.functions import col, current_timestamp, when, datediff, unix_timestamp

print("🏆 Building Gold analytics table...")
df = spark.table(SILVER_TABLE)

# Add computed columns for analytics
df_gold = df \
    .withColumn("response_duration_seconds",
        (unix_timestamp("completion_time") - unix_timestamp("start_time")).cast("int")) \
    .withColumn("is_azure_user",
        when(col("cloud_platform") == "Azure", "Yes").otherwise("No")) \
    .withColumn("has_fabric_experience",
        when(col("fabric_experience").isin("Yes", "Tried it", "Use it regularly"), "Yes").otherwise("No")) \
    .withColumn("ai_excitement_level",
        when(col("ai_excitement") >= 8, "High")
        .when(col("ai_excitement") >= 5, "Medium")
        .otherwise("Low")) \
    .withColumn("_gold_timestamp", current_timestamp())

# Write Gold table (overwrite — always fresh)
df_gold.write.format("delta") \
    .mode("overwrite") \
    .option("overwriteSchema", "true") \
    .saveAsTable(GOLD_TABLE)

print(f"✅ Gold table '{GOLD_TABLE}' has {df_gold.count()} rows")
print(f"📊 Columns: {df_gold.columns}")
display(spark.table(GOLD_TABLE).limit(10))
```

#### Cell 3: Quick Stats (visual confirmation)
```python
# Quick stats for the presenter to talk about
print("📊 Quick Stats:")
print(f"  Total responses: {spark.table(GOLD_TABLE).count()}")

from pyspark.sql.functions import avg, count, countDistinct

stats = spark.table(GOLD_TABLE).agg(
    count("*").alias("total"),
    avg("ai_excitement").alias("avg_ai_excitement"),
    countDistinct("role").alias("unique_roles"),
    countDistinct("cloud_platform").alias("unique_platforms")
).collect()[0]

print(f"  Avg AI excitement: {stats['avg_ai_excitement']:.1f}")
print(f"  Unique roles: {stats['unique_roles']}")
print(f"  Cloud platforms: {stats['unique_platforms']}")

# Show distribution breakdowns
print("\n👥 Role distribution:")
display(spark.table(GOLD_TABLE).groupBy("role").count().orderBy(col("count").desc()))

print("\n☁️ Cloud platform distribution:")
display(spark.table(GOLD_TABLE).groupBy("cloud_platform").count().orderBy(col("count").desc()))
```

### STEP 6: Create Semantic Model

**When the presenter says:** "Create the semantic model" or "Set up the data model"

> **PREREQUISITE:** The `gold_survey_analytics` Delta table MUST exist in the lakehouse
> before deploying the semantic model. Run both notebooks first. Direct Lake mode
> validates that referenced tables exist during creation.

#### 6A: Prepare model.bim

The `model.bim` file is in `semantic-model/model.bim`. It defines:
- **1 table:** `gold_survey_analytics` (Direct Lake partition pointing to `dbo.gold_survey_analytics`)
- **14 columns** matching the Gold table schema
- **9 DAX measures** (see below)
- **1 M expression** (`DatabaseQuery`) connecting to the SQL endpoint of `SurveyLakehouse`

**CRITICAL — The M expression in model.bim must reference the correct SQL endpoint:**
```
let
    Source = Sql.Database("<SQL-ENDPOINT-CONNECTION-STRING>", "SurveyLakehouse")
in
    Source
```

> **⚠️ LESSON LEARNED:** The SQL endpoint URL is NOT `<lakehouse-guid>.datawarehouse.fabric.microsoft.com`.
> You MUST get the real connection string from the Lakehouse API (see Step 3B).
> It looks like: `fl3hyxbgeife3lwaxzvr3rsj3q-xxx.datawarehouse.fabric.microsoft.com`

To find the SQL endpoint URL of your lakehouse:
```powershell
# CORRECT way — use Lakehouse API:
$lhProps = az rest --method GET \
  --url "$apiBase/workspaces/$WS/lakehouses/$LH" \
  --resource "https://api.fabric.microsoft.com" | ConvertFrom-Json
$SQL_ENDPOINT = $lhProps.properties.sqlEndpointProperties.connectionString
# Returns: fl3hyxbgeife3lwaxzvr3rsj3q-xxx.datawarehouse.fabric.microsoft.com

# WRONG — this does NOT work:
# <lakehouse-guid>.datawarehouse.fabric.microsoft.com
```

**Also add `schemaName: "dbo"` to the partition source:**
```json
"partitions": [{
  "name": "gold_survey_analytics",
  "mode": "directLake",
  "source": {
    "type": "entity",
    "entityName": "gold_survey_analytics",
    "schemaName": "dbo",
    "expressionSource": "DatabaseQuery"
  }
}]
```

#### 6B: Prepare definition.pbism

The Fabric Items API requires **TWO files** for semantic model creation:
1. `model.bim` — the actual model definition (TMSL/TOM format)
2. `definition.pbism` — a minimal connection descriptor

**CRITICAL FORMAT for definition.pbism:**
```json
{"version": "1.0"}
```

> **⚠️ LESSON LEARNED:** The PBISM file must be minimal — just `{"version": "1.0"}`.
> Adding `datasetReference`, `byConnection`, or any other properties causes a
> `Workload_FailedToParseFile` error: *"Property 'datasetReference' has not been
> defined and the schema does not allow additional properties"*
>
> Do NOT use the older PBISM format with `pbiServiceXmlaStyleLive` connection strings.
> That format is for `.pbir` files (reports), not `.pbism` files (semantic models).

#### 6C: Deploy via Fabric Items API

```powershell
$WS = "<workspace-id>"
$apiBase = "https://api.fabric.microsoft.com/v1"

# 1. Read model.bim and base64 encode
$modelPath = "semantic-model/model.bim"
$modelContent = Get-Content $modelPath -Raw -Encoding UTF8
$base64Model = [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes($modelContent))

# 2. Create minimal definition.pbism and base64 encode
$pbismContent = '{"version": "1.0"}'
$base64Pbism = [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes($pbismContent))

# 3. Build the payload with BOTH files
$payload = @{
    displayName = "Survey Analytics"
    type = "SemanticModel"
    definition = @{
        parts = @(
            @{
                path = "model.bim"
                payload = $base64Model
                payloadType = "InlineBase64"
            },
            @{
                path = "definition.pbism"
                payload = $base64Pbism
                payloadType = "InlineBase64"
            }
        )
    }
} | ConvertTo-Json -Depth 10

# 4. Write payload to temp file (az rest body size limits)
$payloadFile = Join-Path $env:TEMP "sem_payload.json"
[System.IO.File]::WriteAllText($payloadFile, $payload)

# 5. POST to create — this returns 202 (async)
$result = az rest --method POST `
    --url "$apiBase/workspaces/$WS/items" `
    --resource "https://api.fabric.microsoft.com" `
    --body "@$payloadFile" `
    --headers "Content-Type=application/json" `
    --verbose 2>&1

# 6. Extract the operation URL from verbose output
$locationLine = $result | Select-String -Pattern "Location" | Select-Object -First 1
# Location will be like: https://...analysis.windows.net/v1/operations/<GUID>
```

#### 6D: Poll for Completion

The Items API returns **HTTP 202** for semantic model creation — it's an async operation.
You MUST poll the operation URL until it succeeds:

```powershell
# Extract operation ID from the Location header
$operationUrl = "https://api.fabric.microsoft.com/v1/operations/<operation-guid>"

# Poll every 5 seconds
do {
    Start-Sleep 5
    $status = az rest --method GET `
        --url $operationUrl `
        --resource "https://api.fabric.microsoft.com" | ConvertFrom-Json
    Write-Host "Status: $($status.status) ($($status.percentComplete)%)"
} while ($status.status -notin @("Succeeded", "Failed"))

if ($status.status -eq "Failed") {
    Write-Host "ERROR: $($status.error.message)"
}
```

**Common failure:**
- `Workload_FailedToParseFile` → Wrong `definition.pbism` format. Use `{"version": "1.0"}` only.

#### 6D-POST: TakeOver + Refresh (MANDATORY after deploy)

After the semantic model is created/updated, you **MUST** perform these steps or
the report will show "Data source credentials missing":

```powershell
# 1. Get Power BI token
$token = az account get-access-token --resource "https://analysis.windows.net/powerbi/api" --query accessToken -o tsv
$headers = @{ "Authorization" = "Bearer $token"; "Content-Type" = "application/json" }

# 2. TakeOver — binds dataset to current user identity
$takeoverUri = "https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets/$MODEL_ID/Default.TakeOver"
Invoke-RestMethod -Uri $takeoverUri -Headers $headers -Method POST

# 3. Full Refresh — establishes Direct Lake credential binding
$refreshUri = "https://api.powerbi.com/v1.0/myorg/groups/$WS/datasets/$MODEL_ID/refreshes"
Invoke-RestMethod -Uri $refreshUri -Headers $headers -Method POST -Body '{"type":"Full"}'
```

> **⚠️ LESSON LEARNED:** Without TakeOver + Refresh, the semantic model deploys
> successfully but the report shows "Data source credentials missing" and no tables
> appear. This is NOT optional — it must happen every time you deploy or update
> the semantic model.

#### 6E: Update an Existing Semantic Model

If the model already exists and you need to update measures or columns:

```powershell
$modelId = "<semantic-model-id>"

$payload = @{
    definition = @{
        parts = @(
            @{ path = "model.bim"; payload = $base64Model; payloadType = "InlineBase64" },
            @{ path = "definition.pbism"; payload = $base64Pbism; payloadType = "InlineBase64" }
        )
    }
} | ConvertTo-Json -Depth 10

$payloadFile = Join-Path $env:TEMP "sem_update.json"
[System.IO.File]::WriteAllText($payloadFile, $payload)

az rest --method POST `
    --url "$apiBase/workspaces/$WS/semanticModels/$modelId/updateDefinition" `
    --resource "https://api.fabric.microsoft.com" `
    --body "@$payloadFile" `
    --headers "Content-Type=application/json"
```

#### 6F: DAX Measures Reference

The semantic model contains **9 DAX measures**:

| Measure | DAX Expression | Format | Purpose |
|---------|---------------|--------|---------|
| **Total Responses** | `COUNTROWS(gold_survey_analytics)` | Integer | KPI card — headline number |
| **Avg AI Excitement** | `AVERAGE(gold_survey_analytics[ai_excitement])` | `0.0` | KPI card — average score |
| **Azure Users %** | `DIVIDE(CALCULATE(COUNTROWS(...), [is_azure_user]="Yes"), COUNTROWS(...)) * 100` | `0.0"%"` | KPI card — Azure adoption |
| **Fabric Experienced %** | `DIVIDE(CALCULATE(COUNTROWS(...), [fabric_experience] IN {"Yes", "Tried it", "Use it regularly"}), COUNTROWS(...)) * 100` | `0.0"%"` | KPI card — Fabric awareness |
| **High AI Excitement %** | `DIVIDE(CALCULATE(COUNTROWS(...), [ai_excitement_level]="High"), COUNTROWS(...)) * 100` | `0.0"%"` | KPI card — enthusiasm |
| **Response Count** | `COUNTROWS(gold_survey_analytics)` | Integer | Reusable count for charts |
| **Max AI Excitement** | `MAX(gold_survey_analytics[ai_excitement])` | Integer | Conditional formatting |
| **Min AI Excitement** | `MIN(gold_survey_analytics[ai_excitement])` | Integer | Conditional formatting |
| **Avg Response Duration** | `AVERAGE(gold_survey_analytics[response_duration_seconds])` | `0.0` | Insight metric |

---

### STEP 7: Create Power BI Report

**When the presenter says:** "Create the dashboard" or "Visualize the data"

> **PREREQUISITE:** The semantic model "Survey Analytics" must exist and be deployed
> before creating the report. Get its ID from the workspace items list.

#### 7A: Report Design Concept

**Page:** "Live Survey Dashboard" — 1280×720 pixels (optimized for projection)

**Design Principles:**
- Light background with colored accent cards for maximum stage visibility
- Blue header banner (#0078D4) with "LIVE" badge for conference branding
- Each card has a unique accent color for visual distinction
- Rounded borders (8px radius) for modern feel
- Data labels enabled on all charts for readability at distance

#### 7B: Report Layout Blueprint

```
┌──────────────────────────────────────────────────────────────────────────┐
│  🎤  GLOBAL AZURE 2026 — LIVE AUDIENCE INSIGHTS              ● LIVE   │
│  ═══════════════════════════════════════════════════════════════════════ │
│                                                                        │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐  │
│  │ TOTAL      │  │ AVG AI     │  │ AZURE      │  │ FABRIC     │  │ HIGH AI    │  │
│  │ RESPONSES  │  │ EXCITEMENT │  │ USERS %    │  │ EXP %      │  │ EXCITE %   │  │
│  │  ▲ Card    │  │  ▲ Card    │  │  ▲ Card    │  │  ▲ Card    │  │  ▲ Card    │  │
│  └────────────┘  └────────────┘  └────────────┘  └────────────┘  └────────────┘  │
│                                                                        │
│  ┌──────────────────────────┐  ┌──────────────────────────────────────┐ │
│  │  🥧 DONUT CHART          │  │  📊 CLUSTERED BAR CHART              │ │
│  │  "Who Is in the Room?"   │  │  "AI Excitement Distribution (1-10)" │ │
│  │  role → Response Count   │  │  ai_excitement → Response Count      │ │
│  └──────────────────────────┘  └──────────────────────────────────────┘ │
│                                                                        │
│  ┌──────────────────────────┐  ┌────────────────────┐  ┌─────────────┐ │
│  │  📊 CLUSTERED BAR        │  │  🥧 DONUT CHART     │  │ 📊 COLUMN   │ │
│  │  "Cloud Platform by      │  │  "Favorite Language" │  │ "☕ Coffee"  │ │
│  │   Experience Level"      │  │  favorite_language   │  │ coffee_count │ │
│  │  cloud_experience ×      │  │  → Response Count    │  │ → Resp Count │ │
│  │  cloud_platform legend   │  │                      │  │             │ │
│  └──────────────────────────┘  └────────────────────┘  └─────────────┘ │
└──────────────────────────────────────────────────────────────────────────┘
```

#### 7C: Visual Specifications (12 Visual Containers)

| # | Visual Type | Name | Position (x,y) | Size (w×h) | Data Fields | Style |
|---|-------------|------|-----------------|------------|-------------|-------|
| 1 | **textbox** | `titleTextbox` | 0, 0 | 1280×56 | Text: "GLOBAL AZURE 2026 — LIVE AUDIENCE INSIGHTS" | BG: #0078D4, Font: Segoe UI Semibold 20px white |
| 2 | **textbox** | `liveBadge` | 1180, 8 | 90×40 | Text: "● LIVE" | BG: #0078D4, Font: 14px, Color: #FF4444 (red) |
| 3 | **card** | `cardTotalResponses` | 20, 70 | 200×100 | Measure: `Total Responses` | Value: 28pt #0078D4, BG: #F0F6FF, Border: #0078D4 |
| 4 | **card** | `cardAvgAI` | 235, 70 | 200×100 | Measure: `Avg AI Excitement` | Value: 28pt #FFD700, BG: #FFFBEA, Border: #FFD700 |
| 5 | **card** | `cardAzureUsers` | 450, 70 | 200×100 | Measure: `Azure Users %` | Value: 28pt #00B294, BG: #E6F9F5, Border: #00B294 |
| 6 | **card** | `cardFabricExp` | 665, 70 | 200×100 | Measure: `Fabric Experienced %` | Value: 28pt #FF8C00, BG: #FFF3E0, Border: #FF8C00 |
| 7 | **card** | `cardHighAI` | 880, 70 | 200×100 | Measure: `High AI Excitement %` | Value: 28pt #E81123, BG: #FDE8EA, Border: #E81123 |
| 8 | **donutChart** | `donutRole` | 20, 185 | 400×250 | Category: `role`, Value: `Response Count` | Title: "Who Is in the Room?", Legend: Right, Labels: Both |
| 9 | **clusteredBarChart** | `histogramAI` | 440, 185 | 820×250 | Category: `ai_excitement`, Value: `Response Count` | Title: "AI Excitement Distribution (1-10)", Fill: #0078D4, Sorted ascending |
| 10 | **clusteredBarChart** | `stackedBarCloud` | 20, 450 | 400×250 | Category: `cloud_experience`, Value: `Response Count`, Series: `cloud_platform` | Title: "Cloud Platform by Experience Level", Legend: Top |
| 11 | **donutChart** | `donutLanguage` | 440, 450 | 400×250 | Category: `favorite_language`, Value: `Response Count` | Title: "Favorite Programming Language", Legend: Right, Labels: Both |
| 12 | **clusteredColumnChart** | `barCoffee` | 860, 450 | 400×250 | Category: `coffee_count`, Value: `Response Count` | Title: "☕ Coffee Consumption", Fill: #8B4513 (brown) |

#### 7D: Card Color Scheme

| Card | Accent Color | Background | Hex Codes |
|------|-------------|------------|-----------|
| Total Responses | Azure Blue | Light blue | Accent: #0078D4, BG: #F0F6FF |
| Avg AI Excitement | Gold | Light yellow | Accent: #FFD700, BG: #FFFBEA |
| Azure Users % | Teal | Light green | Accent: #00B294, BG: #E6F9F5 |
| Fabric Experienced % | Orange | Light orange | Accent: #FF8C00, BG: #FFF3E0 |
| High AI Excitement % | Red | Light pink | Accent: #E81123, BG: #FDE8EA |

#### 7E: Report.json Structure

The `report.json` file follows the Power BI Enhanced Report Format. Key structure:

```json
{
  "config": "{\"version\":\"5.53\", ...theme config...}",
  "layoutOptimization": 0,
  "publicCustomVisuals": [],
  "resourcePackages": [],
  "sections": [
    {
      "displayName": "Live Survey Dashboard",
      "displayOption": 1,
      "height": 720,
      "width": 1280,
      "name": "page1",
      "ordinal": 0,
      "visualContainers": [
        // ... 12 visual container objects (see 7F below)
      ]
    }
  ]
}
```

#### 7F: Visual Container JSON Pattern

Each visual container follows this pattern. Here is the **card** pattern as example:

```json
{
  "x": 20,
  "y": 70,
  "z": 10,
  "width": 200,
  "height": 100,
  "config": "<escaped-JSON-string>"
}
```

Inside the `config` escaped JSON string:

```json
{
  "name": "cardTotalResponses",
  "layouts": [{"id": 0, "position": {"x": 20, "y": 70, "z": 10, "width": 200, "height": 100}}],
  "singleVisual": {
    "visualType": "card",
    "projections": {
      "Values": [{"queryRef": "gold_survey_analytics.Total Responses"}]
    },
    "prototypeQuery": {
      "Version": 2,
      "From": [{"Name": "g", "Entity": "gold_survey_analytics", "Type": 0}],
      "Select": [{
        "Measure": {
          "Expression": {"SourceRef": {"Source": "g"}},
          "Property": "Total Responses"
        },
        "Name": "gold_survey_analytics.Total Responses"
      }]
    },
    "objects": {
      "labels": [{"properties": {"fontSize": {"expr": {"Literal": {"Value": "28D"}}}, "color": {"solid": {"color": "#0078D4"}}}}],
      "categoryLabels": [{"properties": {"show": {"expr": {"Literal": {"Value": "true"}}}}}]
    },
    "vcObjects": {
      "title": [{"properties": {"show": {"expr": {"Literal": {"Value": "true"}}}, "text": {"expr": {"Literal": {"Value": "'Total Responses'"}}}}}],
      "background": [{"properties": {"show": {"expr": {"Literal": {"Value": "true"}}}, "color": {"solid": {"color": "#F0F6FF"}}}}],
      "border": [{"properties": {"show": {"expr": {"Literal": {"Value": "true"}}}, "color": {"solid": {"color": "#0078D4"}}, "radius": {"expr": {"Literal": {"Value": "8L"}}}}}]
    }
  }
}
```

**Key patterns for different visual types:**

For **donut charts** — use `projections.Category` + `projections.Y`:
```json
"projections": {
  "Category": [{"queryRef": "gold_survey_analytics.role"}],
  "Y": [{"queryRef": "gold_survey_analytics.Response Count"}]
}
```

For **bar/column charts** — use `projections.Category` + `projections.Y`:
```json
"projections": {
  "Category": [{"queryRef": "gold_survey_analytics.ai_excitement"}],
  "Y": [{"queryRef": "gold_survey_analytics.Response Count"}]
}
```

For **stacked bar charts** — add `projections.Series`:
```json
"projections": {
  "Category": [{"queryRef": "gold_survey_analytics.cloud_experience"}],
  "Y": [{"queryRef": "gold_survey_analytics.Response Count"}],
  "Series": [{"queryRef": "gold_survey_analytics.cloud_platform"}]
}
```

For **textbox** visuals — use `objects.general.paragraphs`:
```json
"objects": {
  "general": [{
    "properties": {
      "paragraphs": [{
        "textRuns": [{
          "value": "GLOBAL AZURE 2026",
          "textStyle": {"fontFamily": "Segoe UI Semibold", "fontSize": "20px", "color": "#FFFFFF"}
        }]
      }]
    }
  }]
}
```

#### 7G: Prepare definition.pbir

The report needs a `definition.pbir` file that binds it to the semantic model.

**CRITICAL FORMAT for definition.pbir (reports):**
```json
{
  "version": "1.0",
  "datasetReference": {
    "byPath": null,
    "byConnection": {
      "connectionString": null,
      "pbiServiceModelId": null,
      "pbiModelVirtualServerName": "sobe_wowvirtualserver",
      "pbiModelDatabaseName": "<SEMANTIC-MODEL-ID>",
      "name": "EntityDataSource",
      "connectionType": "pbiServiceXmlaStyleLive"
    }
  }
}
```

> **⚠️ KEY DIFFERENCE:**
> - `definition.pbism` (for semantic models) → minimal: `{"version": "1.0"}`
> - `definition.pbir` (for reports) → full: includes `datasetReference.byConnection`
>   with `pbiModelDatabaseName` set to the semantic model's GUID
>
> Mixing these up will cause deployment failures!

#### 7H: Deploy Report via Fabric Items API

```powershell
$WS = "<workspace-id>"
$modelId = "<semantic-model-id>"  # From Step 6 deployment
$apiBase = "https://api.fabric.microsoft.com/v1"

# 1. Read report.json and base64 encode
$reportPath = "powerbi/report.json"
$reportContent = Get-Content $reportPath -Raw -Encoding UTF8
$base64Report = [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes($reportContent))

# 2. Create definition.pbir with semantic model binding
$pbirContent = @{
    version = "1.0"
    datasetReference = @{
        byPath = $null
        byConnection = @{
            connectionString = $null
            pbiServiceModelId = $null
            pbiModelVirtualServerName = "sobe_wowvirtualserver"
            pbiModelDatabaseName = $modelId
            name = "EntityDataSource"
            connectionType = "pbiServiceXmlaStyleLive"
        }
    }
} | ConvertTo-Json -Depth 5
$base64Pbir = [Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes($pbirContent))

# 3. Build payload with BOTH files
$payload = @{
    displayName = "Live Survey Dashboard"
    type = "Report"
    definition = @{
        parts = @(
            @{
                path = "report.json"
                payload = $base64Report
                payloadType = "InlineBase64"
            },
            @{
                path = "definition.pbir"
                payload = $base64Pbir
                payloadType = "InlineBase64"
            }
        )
    }
} | ConvertTo-Json -Depth 10

# 4. Write to temp file
$payloadFile = Join-Path $env:TEMP "report_payload.json"
[System.IO.File]::WriteAllText($payloadFile, $payload)

# 5. POST to create — returns 202 (async)
$result = az rest --method POST `
    --url "$apiBase/workspaces/$WS/items" `
    --resource "https://api.fabric.microsoft.com" `
    --body "@$payloadFile" `
    --headers "Content-Type=application/json" `
    --verbose 2>&1

# 6. Extract operation URL and poll
$locationLine = $result | Select-String -Pattern "Location" | Select-Object -First 1
# Poll until status is "Succeeded" (same pattern as Step 6D)
```

#### 7I: Update an Existing Report

```powershell
$reportId = "<report-id>"

$payload = @{
    definition = @{
        parts = @(
            @{ path = "report.json"; payload = $base64Report; payloadType = "InlineBase64" },
            @{ path = "definition.pbir"; payload = $base64Pbir; payloadType = "InlineBase64" }
        )
    }
} | ConvertTo-Json -Depth 10

$payloadFile = Join-Path $env:TEMP "report_update.json"
[System.IO.File]::WriteAllText($payloadFile, $payload)

az rest --method POST `
    --url "$apiBase/workspaces/$WS/reports/$reportId/updateDefinition" `
    --resource "https://api.fabric.microsoft.com" `
    --body "@$payloadFile" `
    --headers "Content-Type=application/json"
```

#### 7J: Verify Report Deployment

```powershell
# List all items and confirm report appears
az rest --method GET `
    --url "$apiBase/workspaces/$WS/items" `
    --resource "https://api.fabric.microsoft.com" `
    --query "value[?type=='Report']" -o json

# Open in browser
Write-Host "Report URL: https://app.fabric.microsoft.com/groups/$WS"
```

Set auto-refresh to **30 seconds** in the Fabric Portal for live demo effect:
1. Open the report in Fabric Portal
2. Click **Format** → **Page refresh** → Set to **30 seconds**

---

### STEP 8: Full Deployment Script (All-in-One)

For convenience, the complete flow can be run via `scripts/deploy-all.ps1`:

```powershell
# This script deploys notebooks + semantic model + report in sequence
.\scripts\deploy-all.ps1 -WorkspaceId "<id>" -LakehouseId "<id>"
```

The deploy script:
1. Reads all `.ipynb` files from `notebooks/` and deploys them with lakehouse metadata
2. Reads `semantic-model/model.bim` and deploys with `definition.pbism` (`{"version": "1.0"}`)
3. Reads `powerbi/report.json` and deploys with `definition.pbir` bound to the semantic model
4. Polls async operations for completion before proceeding
5. Supports both create and update (detects existing items automatically)

---

### Deployment Architecture Summary

```
┌──────────────────────────────────────────────────────────────────────┐
│                    FABRIC ITEMS API DEPLOYMENT                       │
│                                                                      │
│  ┌─────────────┐     ┌─────────────────────┐                        │
│  │ model.bim   │────▶│  POST /items         │──▶ SemanticModel      │
│  │ + .pbism    │     │  type: SemanticModel  │   (returns model ID)  │
│  └─────────────┘     └─────────────────────┘                        │
│                              │ model ID                              │
│                              ▼                                       │
│  ┌─────────────┐     ┌──────────────────────┐                       │
│  │ report.json │────▶│  POST /items          │──▶ Report             │
│  │ + .pbir     │     │  type: Report         │   (bound to model)   │
│  │ (has model  │     └──────────────────────┘                       │
│  │  ID in pbir)│                                                     │
│  └─────────────┘                                                     │
│                                                                      │
│  KEY INSIGHT:                                                        │
│  • .pbism = {"version":"1.0"} (minimal, for semantic models)         │
│  • .pbir  = {"version":"1.0", "datasetReference": {...}}             │
│  •          (includes byConnection with model GUID)                  │
│  • Both return HTTP 202 — you MUST poll the operation URL            │
│  • model.bim can use ConvertTo-Json -Depth 30 for PowerShell        │
│  • Payload must be written to temp file for az rest --body "@file"   │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting Quick Reference

| Problem | Solution |
|---------|----------|
| Excel file not found | Check shortcut path — navigate Files in lakehouse |
| `openpyxl` not installed | Add `%pip install openpyxl` as first cell |
| Empty DataFrame | Submit test response in Forms first |
| Column names don't match | Print `df.columns` and adjust rename mapping |
| **DELTA_INVALID_CHARACTERS** | Column names have spaces/special chars — add `re.sub(r'[^a-zA-Z0-9_]', '_', c)` sanitization BEFORE `spark.createDataFrame()` |
| Notebook won't attach | Select `SurveyLakehouse` from lakehouse dropdown |
| Notebook won't attach (API deploy) | Ensure notebook JSON has BOTH `trident.lakehouse` AND `dependencies.lakehouse` metadata blocks with the correct lakehouse ID, name, and workspace ID |
| Notebook API RunNotebook fails instantly | API-triggered runs have reliability issues — tell presenter to run manually in Fabric Portal instead |
| Kernel restart after pip | Expected — re-run from Cell 2 onwards |
| Semantic model won't connect | Ensure Gold table exists in lakehouse Tables |
| Semantic model shows zero tables | Wrong SQL endpoint URL — use Lakehouse API to get `properties.sqlEndpointProperties.connectionString`, NOT the lakehouse GUID |
| Semantic model: "Data source credentials missing" | Must run TakeOver + Full Refresh after deploy (see Step 6D-POST) |
| Semantic model: partition not found | Add `"schemaName": "dbo"` to the partition source in model.bim |
| Fabric Experienced % is blank | The DAX measure must check raw `fabric_experience` column with `IN {"Yes", "Tried it", "Use it regularly"}` — not just `has_fabric_experience = "Yes"` |
| Notebook fails instantly (API run) | Notebook format is wrong — must be standard Jupyter JSON with `trident.lakehouse` metadata, not VS Code XML cells |
| Semantic model API returns 400 | Semantic models require Gold tables to exist first — run notebooks before creating semantic model |
| `az rest` POST returns 202 but no body | Expected for async operations — extract operation URL from `Location` response header using `--verbose` flag, then poll with GET |
| Semantic model: `Workload_FailedToParseFile` | Wrong `definition.pbism` format. Use `{"version": "1.0"}` ONLY — no `datasetReference` property |
| Semantic model: `definition.pbism` required | You MUST include both `model.bim` AND `definition.pbism` in the parts array — model.bim alone fails |
| Report: `definition.pbir` required | Reports need `report.json` AND `definition.pbir` with the semantic model GUID in `pbiModelDatabaseName` |
| Report visuals show nothing | Check that `prototypeQuery.From[].Entity` matches the table name `gold_survey_analytics` exactly |
| Report: measure not found | Ensure the measure name in `queryRef` matches exactly (e.g., `gold_survey_analytics.Total Responses`) |
| Items API: paginated results | Workspace listing returns max 50 items per page — check `continuationUri` in response |
| Semantic model already exists | Use `updateDefinition` endpoint instead of creating new — `POST /semanticModels/{id}/updateDefinition` |
| Report already exists | Use `updateDefinition` endpoint — `POST /reports/{id}/updateDefinition` |
| Report deployed with missing visuals | NEVER deploy a partial report — always include ALL 12 visual containers as specified in 7C |

---

## MAXIMUM EFFORT CHECKLIST

**Before marking any step as complete, verify ALL items are present:**

### Notebooks (2 notebooks)
- [ ] Both notebooks have `trident.lakehouse` AND `dependencies.lakehouse` metadata
- [ ] Notebook 1 has 3 cells: pip install, config, Bronze+Silver
- [ ] Notebook 2 has 3 cells: config, Gold build, quick stats
- [ ] `has_fabric_experience` checks `"Yes"`, `"Tried it"`, AND `"Use it regularly"`

### Semantic Model
- [ ] SQL endpoint uses REAL connection string from Lakehouse API (NOT lakehouse GUID)
- [ ] Partition has `schemaName: "dbo"`
- [ ] All 14 columns defined
- [ ] All 9 DAX measures defined
- [ ] `Fabric Experienced %` uses `fabric_experience IN {"Yes", "Tried it", "Use it regularly"}`
- [ ] TakeOver executed after deploy
- [ ] Full Refresh executed after deploy
- [ ] Verify with DAX query that all measures return values (not blank)

### Power BI Report (12 visuals — ALL REQUIRED)
- [ ] V1: Title textbox — blue #0078D4 banner, white Segoe UI Semibold 20px
- [ ] V2: LIVE badge — red dot indicator
- [ ] V3: Card — Total Responses (blue #0078D4, BG #F0F6FF)
- [ ] V4: Card — Avg AI Excitement (gold #FFD700, BG #FFFBEA)
- [ ] V5: Card — Azure Users % (teal #00B294, BG #E6F9F5)
- [ ] V6: Card — Fabric Experienced % (orange #FF8C00, BG #FFF3E0)
- [ ] V7: Card — High AI Excitement % (red #E81123, BG #FDE8EA)
- [ ] V8: Donut — "Who Is in the Room?" (role, legend right)
- [ ] V9: Clustered Bar — "AI Excitement Distribution (1-10)" (blue fill, sorted)
- [ ] V10: Clustered Bar — "Cloud Platform by Experience Level" (series: cloud_platform, legend top)
- [ ] V11: Donut — "Favorite Programming Language" (legend right)
- [ ] V12: Column — "☕ Coffee Consumption" (brown #8B4513 fill)
- [ ] All visuals have 8px rounded borders, data labels enabled
- [ ] Page size: 1280×720 (projection-optimized)

---

## Presenter Prompts Cheat Sheet

These are the exact prompts the presenter can give the agent during the demo:

1. **"Create a Fabric workspace called Global Azure 2026 V3 and a lakehouse called SurveyLakehouse"**
2. **"Create a notebook that reads the Excel file from the lakehouse shortcut, loads it as Bronze, then cleans and deduplicates it as Silver"**
3. **"Create a second notebook that builds a Gold analytics table from the Silver data with computed columns for AI excitement level and Azure usage"**
4. **"Create a semantic model on the Gold table with measures for total responses, average AI excitement, and Azure user percentage"**
5. **"Create a Power BI report with KPI cards, a donut chart of roles, a bar chart for AI excitement distribution, and a coffee consumption chart"**

---

## Expected Timing

| Step | Duration | Cumulative |
|------|----------|------------|
| Intro + QR code | 5 min | 0:05 |
| Architecture overview | 3 min | 0:08 |
| Create workspace + lakehouse (agent) | 3 min | 0:11 |
| Create OneLake shortcut (manual) | 2 min | 0:13 |
| Build Notebook 1 (agent) | 5 min | 0:18 |
| Run Notebook 1 | 2 min | 0:20 |
| Build Notebook 2 (agent) | 3 min | 0:23 |
| Run Notebook 2 | 2 min | 0:25 |
| Create semantic model | 5 min | 0:30 |
| Create Power BI report | 5 min | 0:35 |
| Show live dashboard + interact | 5 min | 0:40 |
| Wrap-up + Q&A | 5 min | 0:45 |

---

## Column Reference (Forms → Clean Names)

The Forms survey produces these columns in Excel:

| Forms Column (Raw) | After Sanitization | Clean Name | Type |
|--------------------|-------------------|------------|------|
| ID | ID | response_id | string |
| Start time | Start_time | start_time | timestamp |
| Completion time | Completion_time | completion_time | timestamp |
| Primary Role / What is your primary role? | Primary_Role____What_is_your_primary_role_ | role | string |
| How many years of cloud experience... | How_many_years_of_cloud_experience___ | cloud_experience | string |
| Which cloud platform do you primarily use? | Which_cloud_platform_do_you_primarily_use_ | cloud_platform | string |
| Have you used Microsoft Fabric before? | Have_you_used_Microsoft_Fabric_before_ | fabric_experience | string |
| Rate your excitement about AI... | Rate_your_excitement_about_AI___ | ai_excitement | int |
| What's your favorite programming language? | What_s_your_favorite_programming_language_ | favorite_language | string |
| How many cups of coffee/tea... | How_many_cups_of_coffee_tea___ | coffee_count | string |

---

## Gold Table Schema

The Gold Delta table has **16 columns** (14 business + 2 audit).
The semantic model (`model.bim`) exposes **14 columns** (excludes the 2 audit columns `_load_timestamp` and `_gold_timestamp`).

| Column | Type | Source | In model.bim? |
|--------|------|--------|---------------|
| response_id | string | Silver | ✅ |
| start_time | timestamp | Silver | ✅ |
| completion_time | timestamp | Silver | ✅ |
| role | string | Silver | ✅ |
| cloud_experience | string | Silver | ✅ |
| cloud_platform | string | Silver | ✅ |
| fabric_experience | string | Silver | ✅ |
| ai_excitement | int | Silver | ✅ |
| favorite_language | string | Silver | ✅ |
| coffee_count | string | Silver | ✅ |
| response_duration_seconds | int | Computed | ✅ |
| is_azure_user | string | Computed | ✅ |
| has_fabric_experience | string | Computed | ✅ |
| ai_excitement_level | string | Computed (High/Medium/Low) | ✅ |
| _load_timestamp | timestamp | Audit | ❌ (excluded) |
| _gold_timestamp | timestamp | Audit | ❌ (excluded) |

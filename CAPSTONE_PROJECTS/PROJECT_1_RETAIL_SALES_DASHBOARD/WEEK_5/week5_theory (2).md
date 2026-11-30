# Week 5 – Pipeline Automation with Azure DevOps (Theory)

**Project:** Retail Sales Performance Dashboard
**Tool:** Azure DevOps (Azure Pipelines)

> **Note:** Azure DevOps access was not available for this project, so Week 5 is completed
> theoretically as instructed. The pipeline file (`azure-pipelines.yml`) is fully written and
> its logic was tested locally, but it was not run inside Azure DevOps.
> `sales_insights_report.md` is a sample of the output the pipeline would produce.

---

## 1. Goal of Week 5

In Weeks 1–4 the analysis was run manually. In Week 5 the goal is to **automate it**, so that:

1. The full analysis runs **every week** without anyone starting it.
2. The results are saved to **CSV and log files**.
3. The **5 lowest performing stores** are logged (or emailed) every week.

---

## 2. What is Azure DevOps and a pipeline?

**Azure DevOps** is a Microsoft service for managing code and automating work. **Azure Pipelines**
is the part that runs automated jobs. A pipeline is a list of steps, written in a YAML file, that
Azure runs on a machine in the cloud.

| Term | Meaning |
|---|---|
| **Pipeline** | The full automated job, defined in `azure-pipelines.yml` |
| **Trigger / Schedule** | What starts the pipeline (here: a weekly timer) |
| **Agent / Pool** | The cloud machine that runs the steps (here: `ubuntu-latest`) |
| **Step** | One action, such as installing a library or running a script |
| **Task** | A ready-made step provided by Azure (for example `UsePythonVersion`) |
| **Artifact** | The output files saved and made downloadable after a run |

---

## 3. Flow of the weekly pipeline

```mermaid
flowchart TD
    A[Monday 6 AM UTC schedule] --> B[Checkout code from repo]
    B --> C[Set up Python and check Java]
    C --> D[Install pandas, numpy, pyspark]
    D --> E[Week 2: sales_analysis.py<br/>clean data, revenue, profit]
    E --> F[Week 3: store_insights.py<br/>underperforming products, store summary]
    F --> G[Find 5 lowest performing stores]
    G --> H[Write bottom5_stores.csv and .log]
    H --> I[Optional: email the log]
    I --> J[Publish output files as artifact]
```

---

## 4. The pipeline step by step

The file is `azure-pipelines.yml`. Each part is explained below.

### 4.1 Trigger and schedule
```yaml
trigger: none
pr: none
schedules:
  - cron: "0 6 * * 1"
    branches: { include: [main] }
    always: true
```
- `trigger: none` means the pipeline does **not** run on every code push.
- The `cron` value `0 6 * * 1` reads as: minute 0, hour 6, any day of month, any month, **Monday**.
  So it runs every Monday at 06:00 UTC.
- `always: true` makes it run every week even when there are no new code changes.

### 4.2 Agent
```yaml
pool:
  vmImage: ubuntu-latest
```
A Microsoft-hosted Linux machine is created for each run and deleted afterwards. It already has Java
installed, which PySpark needs.

### 4.3 Setup steps
1. **Checkout** – downloads the repository onto the agent.
2. **UsePythonVersion** – installs Python 3.11.
3. **Check Java** – runs `java -version` to confirm Java is available.
4. **Install libraries** – `pip install pandas numpy pyspark`.

### 4.4 Analysis steps
5. **Week 2 script** – runs `sales_analysis.py`, which cleans the data and calculates revenue,
   discount, profit and margin, and saves `cleaned_sales.csv`.
6. **Week 3 script** – runs `store_insights.py`, which uses PySpark to find underperforming products
   and calculate each store's average monthly revenue.

### 4.5 Top 5 lowest performing stores
7. A short Python script reads `store_summary.csv`, sorts stores by **average monthly revenue**
   from lowest to highest, and keeps the first 5 (`nsmallest(5, ...)`). It writes:
   - `bottom5_stores.csv` – the data
   - `bottom5_stores.log` – a readable log with the date and a ranked list

   This is also printed in the pipeline run log, so it can be read directly in Azure DevOps.

> This project has only 5 stores, so the "bottom 5" is all of them, ranked lowest to highest.
> With more stores, only the 5 lowest would appear.

### 4.6 Email step (optional)
Azure DevOps has **no built-in email task**. The file contains a commented-out step that sends the
log with Python's `smtplib`. To use it, an SMTP server and three secret variables
(`SMTP_HOST`, `SMTP_USER`, `SMTP_PASSWORD`) would be added in the pipeline settings. Passwords are
stored as secret variables and never written in the YAML. The task allows "email **or** log", so the
log file is the main output.

### 4.7 Saving the output
8. **CopyFiles** gathers the result files in one folder.
9. **PublishPipelineArtifact** uploads them as an artifact named `weekly-sales-insights`.
   After each run they can be downloaded from the run's page.

Files published each week:

| File | Content |
|---|---|
| `cleaned_sales.csv` | Cleaned dataset with calculated fields |
| `underperforming_products.csv` | Products with low sales or high returns |
| `store_summary.csv` | Average monthly revenue per store |
| `bottom5_stores.csv` | 5 lowest performing stores |
| `bottom5_stores.log` | Log of the 5 lowest performing stores |

---

## 5. How it would be set up in Azure DevOps

1. Push the project, including `Week_5/azure-pipelines.yml`, to a repository (Azure Repos or GitHub).
2. In Azure DevOps open **Pipelines → New pipeline**.
3. Choose where the code is stored (Azure Repos Git or GitHub).
4. Select **Existing Azure Pipelines YAML file** and pick `/Week_5/azure-pipelines.yml`.
5. Click **Run** once to test it manually. After that the Monday schedule takes over.
6. To read the results, open a run and download the `weekly-sales-insights` artifact, or read the
   log of the step "Log top 5 lowest performing stores".

A new Azure DevOps organization may need to request free hosted-agent time before its first run.

---

## 6. Benefits of this automation

- **Repeatable:** the same steps run the same way every week.
- **No manual work:** nobody has to remember to run the scripts.
- **Traceable:** every run keeps its logs and output files.
- **Early warning:** weak stores are listed every week, so action can be taken quickly.

## 7. Limitations of this project's pipeline

- It was not run in Azure DevOps, because no access was available.
- It re-runs on the sample data in the repository. In a real system, the pipeline would first
  load the latest sales data from the database or Databricks.
- The email step needs an SMTP server and was left as an optional example.

---

## 8. Files in this folder

| File | Purpose |
|---|---|
| `week5_theory.md` | This document |
| `azure-pipelines.yml` | The pipeline code |
| `sales_insights_report.md` | Sample of the weekly output |

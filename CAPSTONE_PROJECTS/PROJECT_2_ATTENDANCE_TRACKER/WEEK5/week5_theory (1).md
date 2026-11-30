# Week 5 – Automation via Azure DevOps (Theoretical Guide)

## Objective
Set up an Azure DevOps pipeline to automate weekly attendance processing,
schedule it to run every Monday, and generate a report with top 5 absentees
and lowest performing departments.

---

## Tools Used
- Azure DevOps
- Azure Pipelines
- Python (PySpark)
- Azure Databricks
- YAML

---

## Step 1: Create an Azure DevOps Account
1. Go to https://dev.azure.com
2. Sign in with your Microsoft account
3. Click **New Organization** and create one
4. Click **New Project** and name it `EmployeeAttendanceTracker`
5. Set visibility to **Private**
6. Click **Create**

---

## Step 2: Connect GitHub Repository to Azure DevOps
1. In your project, click **Pipelines** in the left sidebar
2. Click **Create Pipeline**
3. Select **GitHub** as the source
4. Authorize Azure DevOps to access your GitHub account
5. Select your repository `EmployeeAttendanceTracker`
6. Click **Approve and Install**

---

## Step 3: Create the YAML Pipeline File
1. In your repository, create a new file called `azure-pipelines.yml`
2. This file tells Azure DevOps:
   - When to run (every Monday)
   - What to run (Python script)
   - Where to run (Ubuntu agent)
3. The YAML file contains:
   - **Trigger**: Scheduled every Monday at 8:00 AM
   - **Pool**: Ubuntu latest agent
   - **Steps**: Install Python, install dependencies, run script

---

## Step 4: Set Up the Pipeline Schedule
1. In `azure-pipelines.yml` add a schedule trigger:
   - Cron expression: `0 8 * * 1` (every Monday at 8 AM)
2. This means every Monday at 8:00 AM the pipeline will:
   - Automatically start
   - Run the attendance analysis script
   - Generate the report
   - Save the output

---

## Step 5: Connect Azure Databricks to the Pipeline
1. In Azure DevOps, go to **Project Settings**
2. Click **Service Connections**
3. Click **New Service Connection**
4. Select **Azure Resource Manager**
5. Connect to your Azure subscription
6. This allows the pipeline to trigger Databricks jobs automatically

---

## Step 6: Run the Pipeline
1. Go to **Pipelines** in Azure DevOps
2. Click **Run Pipeline**
3. Select the branch (main)
4. Click **Run**
5. The pipeline will:
   - Install all dependencies
   - Run `attendance_spark.py`
   - Generate attendance metrics
   - Save report as `attendance_report.md`

---

## Step 7: View the Report
1. After the pipeline runs successfully
2. Go to **Pipelines → Runs**
3. Click the latest run
4. Download the published artifacts
5. Open `attendance_report.md` to see:
   - Top 5 absentees
   - Lowest performing departments
   - Latest attendance metrics

---

## Final Outcome
A fully automated system that:
- ✅ Tracks employee hours, tasks and productivity
- ✅ Runs every Monday automatically
- ✅ Generates actionable HR insights
- ✅ Uses MySQL + MongoDB + Python + PySpark + Databricks + Azure DevOps

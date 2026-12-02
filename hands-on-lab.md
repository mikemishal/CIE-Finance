<p align="center">
  <img src="images/handson-lab-banner.png" alt="Clean Up Your Weekly Sales Data — Sales + Finance, 25-Minute Hands-On Lab" width="100%">
</p>

<p align="center">
  <img alt="Duration" src="https://img.shields.io/badge/%E2%8F%B1%EF%B8%8F%20Duration-25%20minutes-blue">
  <img alt="Track" src="https://img.shields.io/badge/%F0%9F%8E%AF%20Track-Sales%20%2B%20Finance-8A3FFC">
  <img alt="Level" src="https://img.shields.io/badge/%F0%9F%93%88%20Level-Intermediate-E0479E">
  <img alt="Tools" src="https://img.shields.io/badge/%F0%9F%9B%A0%EF%B8%8F%20Tools-Copilot%20Chat%20%7C%20Excel%20%7C%20Agent%20Builder-success">
</p>

# 🧹 Hands-On Lab: Clean Up Your Weekly Sales Data

**Session:** Sales + Finance
**Theme:** Automate data cleansing, collection, analysis, and recurring
reporting across Excel, Access, and other large data sources.

> [!TIP]
> This lab builds on the demo you just watched: **one-off check → reusable
> Skill → knowledge-grounded Agent**. Now it's your turn to climb that same
> ladder yourself, on a brand-new scenario.

## 📑 Contents

- [🎬 Scenario](#-scenario)
- [📂 Required files](#-required-files)
- [🧰 Required applications](#-required-applications)
- [🧼 Task 1 — Clean and validate this week's export](#-task-1--clean-and-validate-this-weeks-export-5-min)
- [🧩 Task 2 — Choose your path: Skill or Agent](#-task-2--choose-your-path-build-a-reusable-skill-or-a-knowledge-grounded-agent-12-min)
- [📝 Task 3 — Report it and draft the update](#-task-3--turn-the-clean-data-into-a-report-and-a-draft-update-8-min)
- [🚀 Stretch goal: Try it in Power BI](#-stretch-goal-try-it-in-power-bi-optional-after-the-25-minute-lab)
- [✅ Completion checklist](#-completion-checklist)
- [🤔 Reflection](#-reflection)

---

## 🎬 Scenario

You're in Sales Operations at **Fabrikam**. Every week, your team's legacy
dealer system exports raw sales data — and every week, it's messy: duplicate
orders, inconsistent region names, missing values, and sale dates in three
different formats. Right now, someone manually cleans it before it goes into
the weekly performance report. Today you'll automate that cleanup into
something reusable.

```mermaid
flowchart LR
    A["🧼 Task 1<br/>Clean &amp; Validate"] --> B{"🧩 Task 2<br/>Choose Your Path"}
    B -->|Path A| C["⚡ Build a<br/>Reusable Skill"]
    B -->|Path B| D["🤖 Build an<br/>Agent"]
    C --> E["📝 Task 3<br/>Report &amp; Draft Update"]
    D --> E
    E -. optional .-> F["🚀 Stretch Goal<br/>Try it in Power BI"]

    style A fill:#2575FC,color:#fff,stroke:#1b1033
    style B fill:#6A42C2,color:#fff,stroke:#1b1033
    style C fill:#8A3FFC,color:#fff,stroke:#1b1033
    style D fill:#8A3FFC,color:#fff,stroke:#1b1033
    style E fill:#C0449E,color:#fff,stroke:#1b1033
    style F fill:#E0479E,color:#fff,stroke:#1b1033,stroke-dasharray: 4 3
```

This is **one connected workflow, not three separate exercises**: what you
find in Task 1 becomes the thing your Skill or Agent is built to catch, and
what it finds feeds directly into the report and update you draft in Task 3.

## 📂 Required files

Download these files, then upload them to your own OneDrive:

| 📄 File | Used for |
| --- | --- |
| [📊 Fabrikam_Weekly_Sales_Export.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Weekly_Sales_Export.xlsx) | Task 1, and to build your Skill/Agent in Task 2 |
| [📊 Fabrikam_Weekly_Sales_Export_Week2.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Weekly_Sales_Export_Week2.xlsx) | Task 2 — a fresh, single-week follow-up file to prove your Skill/Agent works on new data, not just the file it was built from |
| [📘 Fabrikam_Sales_Reporting_Standards.docx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Sales_Reporting_Standards.docx) | Task 2, Path B only (Agent) |

> [!IMPORTANT]
> Files downloaded from GitHub may open in Microsoft Office **Protected View**
> because they came from the internet. Select **Enable Editing**, then save
> the file to your OneDrive or another trusted location before using Copilot.
> If Windows still blocks the file, right-click the downloaded file, select
> **Properties**, check **Unblock**, and then select **Apply**.

## 🧰 Required applications

- 💬 Microsoft 365 Copilot Chat
- 📊 Excel (web or desktop)
- 🤖 Agent Builder (for Path B)
- 📈 *(Optional stretch goal)* Power BI Desktop or the Power BI service, using
  your own subscription

> [!NOTE]
> Keep this generalized if you adapt it to your own team's data — don't
> bring your organization's real customer names, dealer names, or revenue
> figures into the room.

---

## 🧼 Task 1 — Clean and validate this week's export (~5 min)

Using Copilot Chat or Copilot in Excel, cross-reference the **Raw Export**
sheet against the **Data Quality Rules** sheet in
`Fabrikam_Weekly_Sales_Export.xlsx`.

**💬 Sample prompt:**

```text
Using the "Raw Export" sheet and the "Data Quality Rules" sheet in this
workbook, identify every duplicate Order ID, every Region value that doesn't
match the five standard names, every row missing Region, Customer Name, Units
Sold, or Revenue, and every Sale Date that isn't already in YYYY-MM-DD format.
Summarize what needs to be fixed before this data can go into a report. Mark
the output "DRAFT - REQUIRES SALES OPERATIONS REVIEW."
```

✅ Save this output — you'll reuse it in Task 3. **This is also exactly the
instruction you'll turn into a Skill or Agent in Task 2**, so pay attention to
what you had to tell Copilot to get a good answer.

> [!TIP]
> If the first answer misses some of the inconsistent region spellings, ask
> Copilot explicitly: *"List every distinct Region value in this sheet and
> which standard name each one should map to."*

---

## 🧩 Task 2 — Choose your path: build a reusable Skill or a knowledge-grounded Agent (~12 min)

Pick **one** path. Both turn Task 1's one-off check into something reusable —
that's the point of the exercise, not which one you pick.

### ⚡ Path A — Build a Skill (lighter-weight, faster)

Best if you want a fast, repeatable check you can re-run on next week's export.

1. In Copilot Chat, describe the repeatable workflow — not just the one-off
   prompt — including the outcome, the rules to apply, and the output format:

   ```text
   I want to turn this into a reusable skill: analyze a weekly sales export
   workbook with a "Raw Export" sheet and a "Data Quality Rules" sheet,
   identify duplicate Order IDs, Region values that don't match the five
   standard names, rows missing required fields, and Sale Dates not in
   YYYY-MM-DD format, summarize what needs to be fixed, and always mark the
   output "DRAFT - REQUIRES SALES OPERATIONS REVIEW." Create a skill from this.
   ```

2. Review the draft in the skill builder (Name, Description, Instructions,
   Workflow, Included files). Trim anything vague. Save it.
3. Test it on new data: attach `Fabrikam_Weekly_Sales_Export_Week2.xlsx` —
   next week's fresh export, not the file the skill was built from — and
   either select your skill explicitly, or just describe the need in plain
   language and see if Copilot picks it up automatically.
4. **Expected finding:** `SO-10101` appears twice (a duplicate), one row is
   missing Region and another is missing Customer Name and Units Sold, and
   the Sale Date formats are still inconsistent. This proves the skill
   genuinely works on new, unseen data, not just the file it was built from.

> [!WARNING]
> Skills require **Microsoft Copilot (Premium)**. If this isn't available on
> your license, choose Path B instead.

### 🤖 Path B — Build an Agent (more durable, grounded in your team's standards)

Best if you want something a teammate could also ask questions of, not just
run a fixed check.

1. Go to [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) →
   **New agent** → **Skip to configure**.
2. Describe the agent:

   ```text
   You're a sales data cleansing assistant for Fabrikam Sales Operations. You
   help the team validate and standardize the weekly sales export using the
   definitions in the Sales Reporting Standards guide as your source of truth.
   If something is ambiguous, say so rather than guessing.
   ```

3. Name it (e.g. `Sales Data Cleansing Assistant`). Under **Knowledge**, add
   `Fabrikam_Sales_Reporting_Standards.docx`.
4. In **Preview**, test it with a question like:
   `What should I do with a row that's missing Revenue but has everything else filled in?`

🤔 **Either way — stop and reflect for a moment:** which path did you pick, and
why? That's the judgment call from the demo: picking the simplest tool that
solves your actual problem.

---

## 📝 Task 3 — Turn the clean data into a report and a draft update (~8 min)

Using the output from Task 1 (or a fresh run of your Skill/Agent from Task 2):

1. **📊 Reporting + documentation:** ask Copilot to turn the cleaned data into
   a short "Weekly Sales Performance Report" — grouped by standardized Region,
   per the Sales Reporting Standards format.
2. **✍️ Content creation:** ask Copilot to draft a short Teams message or
   email to your sales team summarizing the top region and any data quality
   issues that need follow-up, in a conversational tone.

   ```text
   Draft a short Teams message to my sales team summarizing this week's top
   performing region and any data issues that still need follow-up. Keep it
   conversational, not a formal report. Do not send this — I will review and
   send it myself.
   ```

> [!CAUTION]
> **Do not send it.** This stays a draft for review — say that part out loud to
> your table/breakout if working with others.

---

## 🚀 Stretch goal: Try it in Power BI (optional, after the 25-minute lab)

If you have access to Power BI Desktop or your own Power BI subscription, try
pointing it at `Fabrikam_Weekly_Sales_Export.xlsx` as a natural next step:

1. Open Power BI Desktop and select **Get Data** → **Excel workbook**, then
   choose the file (uploaded to your OneDrive, or a local copy).
2. Load the **Raw Export** sheet and build a simple visual — for example, a
   bar chart of Revenue by Region, after cleaning the data.
3. Ask Copilot in Power BI (if available on your license) to help you build or
   explain a visual, the same way you asked Copilot in Excel in Task 1.

> [!NOTE]
> This isn't part of the scored 25-minute lab — it's here so you can keep
> exploring the same scenario in a tool you may already use day to day.

## ✅ Completion checklist

You've completed the lab when you have:

- [ ] One validated findings list from Task 1 (duplicates, region mismatches, missing data, date inconsistencies)
- [ ] One Skill **or** Agent built and tested on the export file
- [ ] One short sales performance report
- [ ] One draft team update (not sent)

## 🤔 Reflection

1. 🧭 Did you pick a Skill or an Agent — and would you make the same choice for
   your own team's data?
2. 💬 Where did Copilot need more specific instructions before it gave you a
   useful answer?
3. 🔧 What would you change before using this on your real sales data?
4. 🌱 Where else in your own role could this exact pattern — clean, automate,
   report, communicate — apply?

---

<p align="center">🎉 <b>Nice work — you just automated your first weekly data cleanup.</b> 🎉</p>

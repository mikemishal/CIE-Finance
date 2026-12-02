# Demo: Sales + Finance

**Theme:** Use agents and copilots for policy answers, applications, workflow
orchestration, Excel support, scenario analysis, communications, and
presentations.

**Scenario:** You're part of the Fabrikam Finance Operations team. Every
quarter you review Travel & Expense (T&E) spend across departments against
budget, and every week you field the same recurring questions from employees
about T&E policy. Right now, each budget review starts from scratch, and
policy questions go to whichever finance analyst happens to be free. This demo
fixes both problems — and connects the fixes into one workflow that ends with
a real stakeholder communication.

This is **one continuous demo**, not disconnected exercises: the output of
each step becomes the input or the justification for the next.

## Demo setup

Files needed (all fictional data):

| File | Used in |
| --- | --- |
| [Fabrikam_Quarterly_TE_Budget.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Quarterly_TE_Budget.xlsx) | Step 1, and to build the Skill in Step 2 |
| [Fabrikam_Quarterly_TE_Budget_Q1_2027.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Quarterly_TE_Budget_Q1_2027.xlsx) | Step 2 — a fresh, single-quarter follow-up file to prove the Skill works on new data |
| [Fabrikam_Travel_and_Expense_Policy.docx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_Travel_and_Expense_Policy.docx) | Step 3 |
| [Fabrikam_TE_Policy_FAQ.docx](https://raw.githubusercontent.com/mikemishal/CIE-Finance/main/Fabrikam_TE_Policy_FAQ.docx) | Step 3 |

> [!IMPORTANT]
> Files downloaded from GitHub may open in Microsoft Office **Protected View**
> because they came from the internet. Select **Enable Editing**, then save
> the file to your OneDrive or another trusted location before using Copilot.
> If Windows still blocks the file, right-click the downloaded file, select
> **Properties**, check **Unblock**, and then select **Apply**.

> [!NOTE]
> Upload all four files to your OneDrive at least 10 minutes before using them
> so they're indexed and available to Copilot and Agent Builder.

## Required applications

- Microsoft 365 Copilot Chat
- Analyst (for a more rigorous pass in Step 1)
- Microsoft Copilot **Skills** — requires Microsoft Copilot (Premium). If this
  isn't on your license, you can still follow along with Step 1 and Step 3.
- Agent Builder
- Copilot in PowerPoint (for the Step 3 communications/presentation wrap)

---

## Step 1 — Copilot/Analyst: budget variance and scenario analysis (~10 min)

**Goal:** Prove the value of Copilot cross-referencing spend against budget
and surfacing a trend before it becomes a problem — not just reporting what
already went wrong.

1. Open Microsoft 365 Copilot Chat (or **Analyst** for a more rigorous pass).
2. Attach or reference `Fabrikam_Quarterly_TE_Budget.xlsx`.
3. Enter this prompt:

   ```text
   Using the "Budget vs Actual" sheet and the "Variance Rules" sheet in this
   workbook, identify any department that is Over Budget, showing Trending
   Risk, or had a One-Time Spike, per the definitions in Variance Rules. Flag
   which departments should be escalated per the Escalate rule. Summarize by
   department across all four quarters. Mark the output
   "DRAFT - REQUIRES FINANCE REVIEW."
   ```

4. Expected finding: with 40 departments across 4 quarters (160 rows) to
   review, **North America Sales** shows Actual Spend climbing as a share of
   its budget every quarter (84% → 93% → 98% → 109%), crossing over budget
   only in Q4 2026 — the "catch the trend before it becomes a failure"
   moment. **EMEA Sales** shows a one-time spike in Q3 2026 (a single quarter
   well above its normal pattern) but returns to its usual spend in Q4 — a
   one-time event, not a trend, for contrast. The other 38 departments are
   clean across all four quarters. Finding these two specific patterns by
   manually scanning 40 departments would take real time — Copilot surfaces
   them in one pass.
5. This is a draft finding, not an automatic budget cut or escalation — a
   Finance Operations lead decides what gets raised with department leadership.

> [!TIP]
> If Copilot doesn't distinguish the trend from the spike on the first
> prompt, ask a follow-up: *"Which of these departments shows a consistent
> trend across quarters versus a single unusual quarter?"* Refining a prompt
> is normal, not a failure.

---

## Step 2 — Build a reusable Skill, not just a saved prompt (~8–10 min)

**Goal:** Demonstrate Microsoft Copilot **Skills** — a distinct, documented
capability for turning a repeatable task into a reusable workflow. This is
*not* the same as saving a prompt: a Skill has a name, description, structured
instructions, a defined workflow, and can include supporting files. Copilot
can invoke it automatically when relevant, or you can select it explicitly.
(Reference: Microsoft Support, "Create and edit skills with Copilot.")

1. In Copilot Chat, describe the repeatable workflow you want turned into a
   Skill — not just the one-off prompt. Include the outcome, the rules to
   apply, and the output format:

   ```text
   I want to turn this into a reusable skill: analyze a quarterly T&E budget
   workbook with a "Budget vs Actual" sheet and a "Variance Rules" sheet,
   identify any department that is Over Budget, showing Trending Risk, or had
   a One-Time Spike per the Variance Rules definitions, flag departments for
   escalation per the Escalate rule, summarize by department, and always mark
   the output "DRAFT - REQUIRES FINANCE REVIEW." Create a skill from this.
   ```

2. Copilot drafts the skill. Open the **skill builder** and review each part:
   - **Name** — e.g. `Quarterly T&E Variance Check`
   - **Description** — what it does and when to use it
   - **Instructions** — the structured version of what you described
   - **Workflow** — the steps it will follow
   - **Included files** — any reference files it should draw on
3. Trim anything vague or broader than this one job. **Save** the skill.
4. **Explicit invocation — you choose the skill by name:**
   1. Start a new Copilot Chat conversation.
   2. Attach `Fabrikam_Quarterly_TE_Budget_Q1_2027.xlsx` — this quarter's fresh
      follow-up file, not the file the skill was built from.
   3. Open **Agents & Skills** and select your saved skill by name, e.g.
      `Quarterly T&E Variance Check`.
   4. **What you'll see:** Copilot usually acknowledges the file and the skill
      first, then offers a short menu of suggested actions (e.g. "Run the
      quarterly variance check," "Summarize exceptions"). **This is normal,
      not an error** — select the action that matches the skill's main job.
   5. **Expected finding:** North America Sales is now clearly over budget by
      more than 10% in Q1 2027 ($142,000 actual vs. $125,000 budget) —
      continuing the trend flagged in Step 1 and now meeting the Escalate
      threshold. All other departments are back in line. This proves the
      skill genuinely works on new, unseen data.
5. **Automatic invocation — you don't name the skill at all:**
   1. Start a new conversation and attach the same file.
   2. Describe the outcome in plain language instead of naming the skill,
      e.g.: *"Check this quarter's T&E spend against budget and flag anything
      that needs finance review."*
   3. If **"Let Copilot use this skill automatically"** is on for that skill,
      Copilot recognizes the match and applies it on its own.
   4. If it doesn't pick the skill up automatically, that's a teaching moment
      about wording match, not a failure — fall back to explicit selection.

**Key takeaway:** This is still a lighter-weight building block than a full
agent — no persistent knowledge grounding, just a reusable, structured
workflow. Notice the ladder: a one-off prompt, a reusable Skill, and — next —
a knowledge-grounded agent.

---

## Step 3 — Agent Builder: a persistent, policy-answering agent (~15 min)

**Goal:** Go one rung higher — build something that doesn't just run a fixed
check, but can answer open-ended policy questions by drawing on real T&E
policy documents. This directly answers "policy answers" and "applications."

1. Go to [m365.cloud.microsoft/chat](https://m365.cloud.microsoft/chat) and
   select **New agent** → **Skip to configure**.
2. Describe the agent:

   ```text
   You're a T&E policy assistant for Fabrikam Finance Operations. You help
   employees and department leads understand travel and expense policy,
   approval thresholds, and what happens when a department is trending toward
   its budget limit, using the T&E Policy and the Policy FAQ as your source
   of truth. If you don't know the answer, say so and recommend contacting
   Finance Operations directly.
   ```

3. Name it: `T&E Policy Assistant`
4. Tone: "Clear, concise, and practical — avoid long answers."
5. Under **Knowledge**, add both files:
   - `Fabrikam_Travel_and_Expense_Policy.docx`
   - `Fabrikam_TE_Policy_FAQ.docx`
6. Select **Preview** and test it live with:
   - `What's the approval threshold for a single expense, and who approves international travel?`
   - `I lost a receipt for a $60 expense — what do I do?`
   - `What happens if my department has been trending toward its budget limit for a few quarters but hasn't gone over yet?`
7. **Connect it back to Step 1:** the North America Sales trend from Step 1 is
   *exactly* the scenario the Policy FAQ's "What happens if my department is
   trending over budget?" entry covers — the agent should describe the
   proactive check-in from Finance, not wait for an over-budget notice.
8. Select **Create**, then **Change share settings** → **Anyone in your
   organization**, and share the link in Teams.

---

## Step 3b — Communications and presentations wrap (~5 min)

**Goal:** Close the loop on the rest of the demo theme — turning the same
findings into the formats stakeholders actually consume: an email and a slide.

1. **Communications:** ask Copilot to draft a short stakeholder email:

   ```text
   Draft a short email to department leadership summarizing this quarter's
   T&E variance findings. Call out North America Sales specifically, note
   that it's now over its Q1 2027 budget by more than 10%, and recommend a
   proactive check-in rather than a budget cut. Keep the tone constructive,
   not punitive. Do not send this — mark it as a draft for Finance Operations
   review.
   ```

2. **Presentations:** ask Copilot to turn the same findings into a one-slide
   executive summary — in Copilot Chat or Copilot in PowerPoint:

   ```text
   Create a one-slide executive summary from this quarter's T&E variance
   findings, highlighting the Over Budget and Trending Risk departments and
   the recommended next step for each.
   ```

3. **Point out explicitly:** the same underlying finding — one Copilot
   analysis — now exists in three formats: a structured report, an email, and
   a slide. That's the "communications and presentations" half of today's
   theme, and it didn't require redoing the analysis.

---

## Close

Notice the ladder we just climbed: a one-off prompt, a reusable Skill, and a
knowledge-grounded agent — and then the same finding, repackaged into an
email and a slide without re-doing the work. Pick the simplest tool that
solves your problem, and remember that one good analysis can serve many
audiences. This demo doesn't hand you a finished system, but it shows the
approach to build your own.

## Key takeaways

1. Connected workflow, not isolated features — output chains forward, and one
   finding can become multiple deliverables.
2. Reusable Skills are a distinct, lighter-weight building block than a full
   agent — structured, named, and reusable without persistent knowledge grounding.
3. No-code agent building is genuinely accessible for policy Q&A and other
   persistent, knowledge-grounded needs.
4. Review-before-trust is non-negotiable — every draft is reviewed by a
   qualified finance lead before anything reaches department leadership.
5. Transferable pattern: analyze → validate → capture → communicate.

## Guardrails

- No live ERP/accounting-system integration — this demo uses an exported
  file, which is the recommended approach if you want to connect a live
  system of your own.
- The agent is not fully autonomous — every output above is marked DRAFT and
  requires human review before anything is shared with department leadership.
- If you adapt this to your own workflow, keep examples generalized — discuss
  the shape of your process, not real company or department budget figures.

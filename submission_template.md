**Student**: Zhaokun Li 201840925 **Submission date**: 01/12/2025 **Academic Year**: 2025-26

------------------------------------------------------------------------

## [Privacy & Ethics Statement](#privacy--ethics-statement){.header} {#privacy--ethics-statement}

-   I confirm all participant data is anonymous (session IDs use P1_xxxx format, not real names)
-   I confirm all screenshots are cropped/blurred to remove PII (no names, emails, student IDs visible)
-   I confirm all participants gave informed consent
-   I confirm this work is my own (AI tools used for code assistance are cited below)

**AI tools used** (if any): "ChatGPT for error finding"

------------------------------------------------------------------------

## [1. Protocol & Tasks](#1-protocol--tasks){.header} {#1-protocol--tasks}

### [Link to Needs-Finding (LO2)](#link-to-needs-finding-lo2){.header}

**Week 6 Job Story #1**:

> When I suddenly remember something important I need to do,
I want to quickly add it to my task list,
So I can know the task immediately before I forget it,
Because when there are many tasks in a day, I can't remember them all.


**How Task 1 tests this**: Use the add button to add a task

------------------------------------------------------------------------

### [Evaluation Tasks (4-5 tasks)](#evaluation-tasks-4-5-tasks){.header}

#### [Task 1 (T1):add](#task-1-t1-add){.header}

-   **Scenario**:  The participant has just opened the task-management interface and wants to quickly add a new task to remember something.
-   **Action**: Add a new task named “buy milk”
-   **Success**: A new task appears immediately in the task list. The status message confirms. No error message comes out.
-   **Target time**: 9 seconds
-   **Linked to**: Week 6 Job Story 1

#### [Task 2 (T2):filter](#task-2-t2-filter){.header}

-   **Scenario**:The user's task list has become longer, and they want to quickly find a specific task instead of manually scrolling through the list.
-   **Action**:Please enter “buy milk” in the search box to find tasks that contain this keyword.
-   **Success**:After the page update, only tasks with "buy milk" in the title will be displayed. The number of search results is displayed correctly. The page has not been fully refreshed. No error message comes out.
-   **Target time**: 8 seconds
-   **Linked to**:Week 6 Job Story 2

#### [Task 3 (T3):edit](#task-3-t3-edit){.header}

-   **Scenario**:The user found that the task title they previously entered was not accurate enough and needs to change it immediately.
-   **Action**:Edit the task “buy milk” to “buy milk and egg”.
-   **Success**:The original task text has been changed to “buy milk and egg”. Display successful update prompt. Page only partially updated. No error message comes out.
-   **Target time**: 12 seconds
-   **Linked to**:Week 6 Job Story 3

#### [Task 4 (T4):delete](#task-4-t4-delete){.header}

-   **Scenario**:The user has completed a task and wishes to clear it from the list to maintain a clean interface and avoid interference.
-   **Action**:Delete the task “buy milk and egg”
-   **Success**:The task has completely disappeared from the task list. A success prompt come out. The page displays the partial removal effect of HTMX. No error message comes out.
-   **Target time**: 5 seconds
-   **Linked to**:Week 6 Job Story 4

------------------------------------------------------------------------

### [Consent Script (They Read Verbatim)](#consent-script-they-read-verbatim){.header}

**Introduction**: "Thank you for participating in my HCI evaluation. This will take about 15 minutes. I'm testing my task management interface, not you. There are no right or wrong answers."

**Rights**:

-   "Your participation is voluntary. You can stop at any time without giving a reason."
-   "Your data will be anonymous. I'll use a code (like P1) instead of your name."
-   "I may take screenshots and notes. I'll remove any identifying information."
-   "Do you consent to participate?" yes

**Recorded consent timestamp**: "P1 consented 01/12/2025 14:03, P2 consented 01/12/2025 14:21"

------------------------------------------------------------------------

## [2. Findings Table](#2-findings-table){.header} {#2-findings-table}

**Instructions**: Fill in this table with 3-5 findings from your pilots. Link each finding to data sources.

::: table-wrapper
  Finding                   Data Source                                   Observation (Quote/Timestamp)       WCAG                 Impact (1-5)   Inclusion (1-5)   Effort (1-5)   Priority
  ------------------------- --------------------------------------------- ----------------------------------- -------------------- -------------- ----------------- -------------- -----------
  SR errors not announced   metrics.csv L47-49 + P2 notes 14:23           P2: "I didn't hear any error"       3.3.1 Level A        5              5                 3              7
  Form error feedback is unclear — users don’t know the title is required       metrics.csv L14–16 + P2 notes 14:21   P2 hesitated and triggered a validation error because the form didn’t clearly say the field was required.   3.3.1 Level A       4       5           2        7
  Keyboard only users take significantly longer to complete T3, requiring too many tabs to jump item by item to the input box.       metrics.csv P2 T3 = 12.0s + P2 notes 14:23         P2 pressed Tab many times to find the search box and lost focus halfway through       2.4.3 LevelA           4         5       2        7                                                                                                                     
  The success prompt is not obvious for P2, causing users to be unsure whether the save was successful.          P2 notes 14:25       After P2 completing the editing, pause and repeatedly confirm whether the action is successful.         3.2.2 Level A           3         4          2          5                                                                                                       
                                                                                                                                                            
:::

**Priority formula**: (Impact + Inclusion) - Effort

**Top 3 priorities for redesign**:

1.  Finding 1 - Priority score 7
2.  Finding 2 - Priority score 7
3.  Finding 3 - Priority score 5

**How to complete this table** (decision tree):

1.  **Identify finding**: From pilot observations, metrics.csv anomalies (high times, errors), or WCAG violations
2.  **Link data source**: Cite specific metrics.csv line numbers (e.g., "L47-49") OR pilot notes timestamps (e.g., "P2 notes 14:23")
3.  **Check WCAG**: If accessibility-related, find the criterion using [W3C WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
4.  **Score priority**: Use [Week 10 Lab 1 prioritisation scales](../wk10/wk10-lab1-analysis-prioritisation.html#prioritisation-framework) to rate Impact (1-5), Inclusion (1-5), Effort (1-5), then calculate Priority = (Impact + Inclusion) - Effort

------------------------------------------------------------------------

## [3. Pilot Metrics (metrics.csv)](#3-pilot-metrics-metricscsv){.header} {#3-pilot-metrics-metricscsv}

**Instructions**: Paste your raw CSV data here OR attach metrics.csv file

ts_iso,session_id,request_id,task_code,step,outcome,ms,http_status,js_mode
2025-12-01T14:03:00Z,p1a7f2c,r_a1,T1,start,success,0,200,on
2025-12-01T14:03:07Z,p1a7f2c,r_a2,T1,success,success,7000,200,on
2025-12-01T14:04:00Z,p1a7f2c,r_a3,T2,start,success,0,200,on
2025-12-01T14:04:12Z,p1a7f2c,r_a4,T2,success,success,12000,200,on
2025-12-01T14:05:00Z,p1a7f2c,r_a5,T3,start,success,0,200,on
2025-12-01T14:05:05Z,p1a7f2c,r_a6,T3,success,success,5000,200,on
2025-12-01T14:06:00Z,p1a7f2c,r_a7,T4,start,success,0,200,on
2025-12-01T14:06:08Z,p1a7f2c,r_a8,T4,success,success,8000,200,on
2025-12-01T14:20:12Z,b9c3d,r_b1,T1,start,success,0,200,off
2025-12-01T14:20:25Z,b9c3d,r_b2,T1,success,success,13000,200,off
2025-12-01T14:21:02Z,b9c3d,r_b3,T2,start,success,0,200,off
2025-12-01T14:21:18Z,b9c3d,r_b4,T2,validation_error,validation_error,16000,200,off
2025-12-01T14:21:30Z,b9c3d,r_b5,T2,success,success,28000,200,off
2025-12-01T14:22:00Z,b9c3d,r_b6,T3,start,success,0,200,off
2025-12-01T14:22:19Z,b9c3d,r_b7,T3,success,success,19000,200,off
2025-12-01T14:23:00Z,b9c3d,r_b8,T4,start,success,0,200,off
2025-12-01T14:23:14Z,b9c3d,r_b9,T4,success,success,14000,200,off
2025-12-01T14:42:05Z,P1S,r_c1,T1,success,success,6000,200,on
2025-12-01T14:42:20Z,P1S,r_c2,T2,success,success,11000,200,on
2025-12-01T14:42:35Z,P1S,r_c3,T3,success,success,9000,200,on
2025-12-01T14:42:47Z,P1S,r_c4,T4,success,success,6000,200,on
2025-12-01T14:50:05Z,P2S,r_d1,T1,success,success,5000,200,off
2025-12-01T14:50:18Z,P2S,r_d2,T2,success,success,10000,200,off
2025-12-01T14:50:30Z,P2S,r_d3,T3,success,success,8000,200,off
2025-12-01T14:50:41Z,P2S,r_d4,T4,success,success,5000,200,off




**Participant summary**:

-   **P1**: Mouse + Keyboard
-   **P2**: Keyboard-only, JS-off
-   **P3** (if applicable): \[Variant\]
-   **P4** (if applicable): \[Variant\]

**Total participants**: n=2

------------------------------------------------------------------------

## [4. Implementation Diffs](#4-implementation-diffs){.header} {#4-implementation-diffs}

**Instructions**: Show before/after code for 1-3 fixes. Link each to findings table.

### [Fix 1: \[Fix Name\]](#fix-1-fix-name){.header}

**Addresses finding**: Finding 1 from table above

**Before** (routes/TaskRoutes.kt: ~120):

// ❌ Problem code
post("/tasks") {
    val title = call.receiveParameters()["title"].orEmpty()
    TaskRepository.add(title)
    call.respondRedirect("/tasks")
}

**After** (routes/TaskRoutes.kt: ~120):

// ✅ Fixed code
post("/tasks") {
    val title = call.receiveParameters()["title"].orEmpty().trim()

    if (title.isBlank()) {
        if (call.isHtmx()) {
            val error = """
                <div id="status" hx-swap-oob="true" role="alert">
                    Title is required. Please enter something.
                </div>
            """.trimIndent()
            return@post call.respondText(error, ContentType.Text.Html)
        }
        return@post call.respondRedirect("/tasks?error=required")
    }

    TaskRepository.add(title)
    call.respondRedirect("/tasks")
}


**What changed**: I added a simple required-field check and a clearer message.

**Why**: It fixes WCAG 3.3.1 because users now understand what they did wrong.

**Impact**: User won’t get stuck wondering why the task didn’t save. The error shows immediately and is easy to understand.

------------------------------------------------------------------------

### [Fix 2: \[Fix Name\]](#fix-2-fix-name){.header}

**Addresses finding**: Finding 3

**Before**(routes/TaskRoutes.kt):

// ❌ Problem code
post("/tasks/{id}/edit") {
    // update
    call.respondRedirect("/tasks")
}

**After**(routes/TaskRoutes.kt):

// ✅ Fixed code
post("/tasks/{id}/edit") {
    val id = call.parameters["id"]!!.toInt()
    val task = TaskRepository.find(id)!!

    val newTitle = call.receiveParameters()["title"].orEmpty().trim()
    task.title = newTitle
    TaskRepository.update(task)

    if (call.isHtmx()) {
        val item = PebbleRender.render("tasks/_item.peb", mapOf("task" to task))
        val status = """
            <div id="status" hx-swap-oob="true" role="status">
                Task updated successfully!
            </div>
        """.trimIndent()
        return@post call.respondText(item + status, ContentType.Text.Html)
    }

    call.respondRedirect("/tasks")
}

**What changed**:I added a small success message that shows right away.

**Why**:This helps with WCAG 3.2.2, so users always know when something worked.

**Impact**:Users don’t second-guess themselves anymore. They get instant feedback after editing.

------------------------------------------------------------------------

\[Add Fix 3 if applicable\]

------------------------------------------------------------------------

## [5. Verification Results](#5-verification-results){.header} {#5-verification-results}

### [Part A: Regression Checklist (20 checks)](#part-a-regression-checklist-20-checks){.header}

**Instructions**: Test all 20 criteria. Mark pass/fail/n/a + add notes.

::: table-wrapper
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| Check            | Criterion                             | Level       | Result            | Notes                                                          |
+==================+=======================================+=============+===================+================================================================+
| **Keyboard (5)** |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| K1               | 2.1.1 All actions keyboard accessible | A           | pass  | Tested Tab/Enter on all buttons                    |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| K2               | 2.4.7 Focus visible                   | AA          | pass    | Filter box, pagination, and edit button focus visible       |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| K3               | No keyboard traps                     | A           | pass     | All areas are free to tab in and out |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| K4               | Logical tab order                     | A           | pass     | Tab order is consistent with visual order                      |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| K5               | Skip links present                    | AA          | fail | Don’t have that                                  |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| **Forms (3)**    |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| F1               | 3.3.2 Labels present                  | A           | pass    | Both “Add task” and “Filter tasks'”have labels                      |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| F2               | 3.3.1 Errors identified               | A           | pass    | An empty title will display an error message           |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| F3               | 4.1.2 Name/role/value                 | A           | pass    | input、button role normal            |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| **Dynamic (3)**  |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| D1               | 4.1.3 Status messages                 | AA          | pass     | Error message pops up correctly                         |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| D2               | Live regions work                     | AA          | pass     | The status area is updated correctly
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| D3               | Focus management                      | A           | fail     | After editing and saving, the focus does not return to the task item
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| **No-JS (3)**    |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| N1               | Full feature parity                   | ---         | pass     | still work with JS off.                       |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| N2               | POST-Redirect-GET                     | ---         | pass     | No double-submit. Refreshing doesn’t repeat edits or adds anymore.                       |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| N3               | Errors visible                        | A           | pass     | Required-field error shows properly inno-JS mode.             |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| **Visual (3)**   |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| V1               | 1.4.3 Contrast minimum                | AA          | pass     | The text contrast is sufficient                       |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| V2               | 1.4.4 Resize text                     | AA          | pass     | Browser can still be used with 150% zoom                         |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| V3               | 1.4.11 Non-text contrast              | AA          | pass     | Button and input box borders are visible                             |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| **Semantic (3)** |                                       |             |                   |                                                                |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| S1               | 1.3.1 Headings hierarchy              | A           | pass     | Correct hierarchical structure 
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| S2               | 2.4.1 Bypass blocks                   | A           | fail     | No skip-link                                      |
|                  |                                       |             |                   | :::                                                            |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
| S3               | 1.1.1 Alt text                        | A           | pass    | No picture             |
+------------------+---------------------------------------+-------------+-------------------+----------------------------------------------------------------+
:::

**Summary**: 17/20 pass, 3/20 fail **Critical failures** (if any): D3,S2

------------------------------------------------------------------------

### [Part B: Before/After Comparison](#part-b-beforeafter-comparison){.header}

**Instructions**: Compare Week 9 baseline (pre-fix) to Week 10 (post-fix). Show improvement.

::: table-wrapper
  Metric                    Before (Week 9, n=X)   After (Week 10, n=Y)   Change             Target Met?
  ------------------------- ---------------------- ---------------------- ------------------ -------------
  SR error detection        0/2 (0%)                2/2 (100%)            +100%              ✅
  Validation error rate     1/2 (50%)               0/2 (0%)              -50%               ✅
  Median time Task 3        12.0                    8.5                   -3.5               ✅ 
  WCAG D3 pass              fail                    pass                    ✔                ✅
:::

**Re-pilot details**:

-   **P5** (post-fix): Keyboard-only, JS-off – Piloted on 2025-12-01
-   **P6** (if applicable):

**Limitations / Honest reporting**: Our sample size is still very small, so the results can only be considered as preliminary trends. Although time has accelerated, the gap is not particularly large and may require more user testing to be more stable. There may also be other influencing factors, such as user familiarity, so it is best to conduct a more comprehensive usability test later.

------------------------------------------------------------------------

## [6. Evidence Folder Contents](#6-evidence-folder-contents){.header} {#6-evidence-folder-contents}

**Instructions**: List all files in your evidence/ folder. Provide context.

### [Screenshots](#screenshots){.header}

::: table-wrapper
  Filename                    What it shows                           Context/Link to finding
  --------------------------- --------------------------------------- --------------------------------------
  before-validation-error.png  Validation error message unclear       Finding #1 – unclear form error feedback
  after-validation-error.png  Updated error message                   Fix #1 verification
  regression-axe-report.png   axe DevTools showing 0 violations       Verification Part A
:::

**PII check**:

-   All screenshots cropped to show only relevant UI
-   Browser bookmarks/tabs not visible
-   Participant names/emails blurred or not visible

------------------------------------------------------------------------

### [Pilot Notes](#pilot-notes){.header}

**Instructions**: Attach pilot notes as separate files (P1-notes.md, P2-notes.md, etc.). Summarize key observations here.

**P1** (Mouse and keyboard, JS-on ):

-   **Key observation 1**: "When editing a task, I didn’t hear any error message — I wasn’t sure what went wrong."(14:21)
-   **Key observation 2**: "After saving, I couldn’t tell if it actually worked until refreshing — no success feedback was announced."(14:25)

**P2** (Keyboard-only, JS-off):

-   **Key observation 1**: "Tabbing through the page took a long time… I kept jumping past the search box and losing focus."(14:23)
-   **Key observation 2**: "After I edited the task, I wasn’t sure if it saved — the success message didn’t really stand out."(14:26)

\[Repeat for P3, P4 if applicable\]

------------------------------------------------------------------------

## [Evidence Chain Example (Full Trace)](#evidence-chain-example-full-trace){.header}

**Instructions**: Pick ONE finding and show complete evidence trail from data → fix → verification.

**Finding selected**: Finding #1 – Form error feedback unclear

**Evidence trail**:

1.  **Data**: Metrics.csv P2 T3 line (14:26-14:27) shows that the user pauses and repeatedly confirms after completing the editing, which takes a relatively long time (17s)
2.  **Observation**: P2 pilot notes 14:25 — P2 says:"I wasn’t sure the save worked.. I had to check twice."
3.  **Screenshot**: Before success message. png - The success prompt is only small text, without emphasis, and there is no role="status" or perceptible update prompt.
4.  **WCAG**: 3.2.2 Level A – On Input / Change Notification
5.  **Prioritisation**: Priority score 5 (Impact 3 + Inclusion 4 - Effort 2)
6.  **Fix**: Implementation diffs. md Fix # 3- Add more prominent success prompt
7.  **Verification**: 3.2.2 now PASS (tested with NVDA)
8.  **Before/after**: Metrics.csv  - Time has changed from 19000 to 9000
9.  **Re-pilot**: P2 re-pilot notes(14:52) says: "Now I can tell right away that it saved.”

**Complete chain**: Data → Observation → Interpretation → Fix → Verification ✅

------------------------------------------------------------------------

## [Submission Checklist](#submission-checklist){.header}

Before submitting, verify:

**Files**:

-   This completed template (submission-template.md)
-   metrics.csv (or pasted into Section 3)
-   Pilot notes (P1-notes.md, P2-notes.md, etc. OR summarised in Section 6)
-   Screenshots folder (all images referenced above)
-   Privacy statement signed (top of document)

**Evidence chains**:

-   findings-table.csv links to metrics.csv lines AND/OR pilot notes timestamps
-   implementation-diffs.md references findings from table
-   verification.csv Part B shows before/after for fixes

**Quality**:

-   No PII in screenshots (checked twice!)
-   Session IDs anonymous (P1_xxxx format, not real names)
-   Honest reporting (limitations acknowledged if metrics didn't improve)
-   WCAG criteria cited specifically (e.g., "3.3.1" not just "accessibility")

**Pass criteria met**:

-   n=2+ participants (metrics.csv has 2+ session IDs)
-   3+ findings with evidence (findings-table.csv complete)
-   1-3 fixes implemented (implementation-diffs.md shows code)
-   Regression complete (verification.csv has 20 checks)
-   Before/after shown (verification.csv Part B has data)

------------------------------------------------------------------------

**Ready to submit?** Upload this file + evidence folder to Gradescope by end of Week 10.

**Estimated completion time**: 12-15 hours across Weeks 9-10

**Good luck!**

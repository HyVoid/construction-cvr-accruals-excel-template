# Construction Monthly Cost Value Reconciliation (CVR) & Accruals Excel Template (WIP, Variation Risk & EAC Forecasting)

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Access: Free Early Access ($0+ PWYW)](https://img.shields.io/badge/Access-Free%20Early%20Access%20($0%2B)-217346.svg)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README)
![Platform: Browser Trial + Excel 365 / 2024](https://img.shields.io/badge/Platform-Browser%20Trial%20%2B%20Excel%20365%20%2F%202024-2251FF.svg)

A **Free Early Access (`$0+` Pay What You Want) Monthly Construction Cost Value Reconciliation (CVR) and Site Accruals Excel Workbook (`.xlsx`)** built for SMB contractors, Quantity Surveyors (QS), project managers, site engineers, and project accountants. It reconciles certified interim valuations, evidence-weighted pending variations, booked accounts-payable (AP) ledger costs, unbilled site accruals, and remaining Cost to Complete (CTC) to calculate package-level **Estimate at Completion (EAC)**, forecast margin drift, and prioritized commercial control actions inside one offline workbook.

> **Early Access Free Release (`$0+` Pay What You Want):** The full, unlocked 7-worksheet Excel workbook is currently available completely free during Early Access—enter **`$0`** in the Workshop to download it locally (or optionally contribute what you want to support development). Because this is an Early Access release, real-world QS and project feedback directly informs upcoming refinements.

**Try the workflow:** [Open the Interactive Browser Trial Experience](https://hyvoid.github.io/construction-cvr-accruals-excel-template/). Explore a representative single-scenario CVR and accruals workflow in your browser to see how variation weighting, site accruals, and EAC interact. This browser trial demonstrates the problem-solving logic; it does not include the full seven-worksheet Excel architecture, multi-package consolidation, or prioritized claims and procurement control sheets.

**Use the Excel workbench (Free Early Access):** [Get the Monthly Construction CVR & Accruals Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README). Enter `$0` to download the complete offline `.xlsx` file, paste your project ledgers and QS valuation schedules locally, and archive monthly CVR packs across multiple projects.

---

## Browser Demo vs. Excel Workbook at a Glance

The **Browser Demo** (hosted via GitHub Pages) is a lightweight trial experience designed to walk through single-scenario CVR math before you download the spreadsheet. The **Excel Workbook (`.xlsx`)** is the complete, free Early Access offline tool structured across seven interconnected worksheets (`00_Global Parameters` through `06_Claims & Procurement Control Orders`).

| Capability / Component | Browser Demo (Trial Experience) | Excel Workbook (`.xlsx` — Free Early Access) |
| :--- | :--- | :--- |
| **Best For** | Testing how accruals, variation weighting, and CTC affect forecast margin on one scenario | Running recurring monthly CVR closes across active multi-package construction projects |
| **Access & Format** | Free browser walkthrough (no installation or signup required) | Complete local Microsoft Excel `.xlsx` workbook (free `$0+` Pay What You Want via [Theseus Workshop](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README)) |
| **Privacy & Offline Use** | Runs in a web browser; use synthetic test figures only | Runs fully offline on your local computer; subcontract values, margins, and claims stay in your own files |
| **Save & Monthly Period Archiving** | Session-based trial only; resets on reload | Save dated local snapshots every month across unlimited projects |
| **Centralized Cut-Off & Risk Rules** | Representative preset parameters | Dedicated `00_Global Parameters` sheet governing cut-off date, A/B/C variation weights, drift alerts, and accrual thresholds |
| **Multi-Package Consolidation** | Single scenario only | Dynamic `04_Package CVR Engine` consolidating all trade packages automatically by package code (default up to 5,000 source rows, extendable) |
| **Cut-Off Filtered Inputs (`01`–`03`)** | Manual single-package entry | Dedicated paste zones for `01_Value & Variation Register`, `02_Booked Cost Ledger`, and `03_Site Accruals & CTC` |
| **Profit Reality & Margin Drift Dashboard** | Summary output only | Dedicated `05_Profit Reality & Margin Drift Dashboard` comparing book vs. CVR profit, accrual health, and ranked drift exceptions |
| **Claims & Procurement Control Orders** | — | Dedicated `06_Claims & Procurement Control Orders` listing high-value unsubstantiated claims and red-alert packages |
| **Formula Transparency & Macro-Free Design** | Fixed web interface | Inspectable native modern Excel formulas (`UNIQUE`, `TOCOL`, `CHOOSECOLS`, `FILTER`, `SORT`, `LET`, `XLOOKUP`, `SUMIFS`); zero VBA macros |

*Alternative Access Note: Prefer a Google Sheets copy? Request access instructions through [GitHub Discussions — Questions](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions) (please avoid posting personal email addresses or confidential project details in public threads). Note that importing the workbook into Google Sheets may render certain modern dynamic-array functions (`TOCOL`, `CHOOSECOLS`, `LET`) differently—open the `.xlsx` file in Microsoft Excel for full functionality.*

---

## What It Helps You Track

Standard accounting ledgers track processed invoices rather than physical site progress, which routinely overstates monthly profit until late supplier bills and disputed variations hit final account. This workbook resolves six recurring **commercial control and QS reporting** bottlenecks:

| User Question / Cost Control Pain Point | What the Workbook Handles | Result or Decision Supported |
| :--- | :--- | :--- |
| **Is our accounting profit hiding unbilled site costs (WIP overstatement)?** | Reconciles financially reported profit against cut-off-aligned certified value, unbilled site accruals, and remaining Cost to Complete (CTC). | Separates real forecast profit from artificial book profit caused by lagging accounts payable (AP). |
| **How much unbilled site liability is missing from this month's ledger?** | Captures unbilled equipment/plant hire, unsettled site labor hours, and QS-approved subcontract valuation variances in `03_Site Accruals & CTC`. | Brings real site liabilities into month-end cost totals immediately rather than waiting weeks for invoices. |
| **Are disputed or weakly evidenced variations inflating our revenue?** | Discounts pending change orders by configurable evidence tiers (`A`, `B`, `C`) in `01_Value & Variation Register` instead of booking $100\%$ face value. | Prevents shaky claims from inflating forecast WIP revenue and flags high-value claims needing substantiation. |
| **Which individual subcontract packages are losing margin behind project totals?** | Compares original baseline target margin against current forecast CVR margin per trade package in `04_Package CVR Engine`. | Exposes **package-level margin drift** before profitable trades mask MEP, civil, facade, or fit-out blowouts. |
| **What will each trade package actually cost by completion (EAC)?** | Combines cut-off valid booked costs, site accruals, and remaining CTC into a package-level **Estimate at Completion (EAC)**. | Grounds monthly reviews in projected final job profitability while there is still time to intervene. |
| **Which claims and over-budget packages need action this week?** | Filters high-value non-Level-A variations and red-alert drift packages automatically into `06_Claims & Procurement Control Orders`. | Converts monthly variance metrics into concrete commercial follow-ups for claim evidence and cost reviews. |

---

## Quick Start Workflow

The workbook uses a one-directional commercial pipeline—**Global Parameters -> Cut-Off Filtered Inputs -> Package CVR Engine -> Management Dashboard & Control Orders**—so you can run monthly closes in four steps:

### Step 1: Set Monthly Cut-Off & Commercial Rules (`00_Global Parameters`)
Open `00_Global Parameters` and configure your 11 centralized assumptions (`C4:C14`): currency symbol, monthly **cut-off date**, comparison financial variation recognition factor, Level A / B / C variation confidence factors (illustrative defaults: $85\%$, $50\%$, $10\%$), yellow and red margin-drift thresholds ($-3.0\%$ / $-5.0\%$), accrual warning threshold ($15.0\%$), claim follow-up threshold (`100,000`), and project target gross margin ($12.0\%$).

### Step 2: Paste Valuation, Booked Ledger & Site Accrual Records (`01`–`03`)
Paste values from your QS registers and accounting exports into the three input sheets without overwriting calculated columns:
- **`01_Value & Variation Register`:** Package codes, names, subcontractors, baseline revenue/cost, certified interim valuations with certification dates, and pending variation amounts with evidence levels (`A`, `B`, or `C`).
- **`02_Booked Cost Ledger`:** Financial ledger transactions including both posting date and **business actual occurrence date** (cut-off filtering relies on business actual date).
- **`03_Site Accruals & CTC`:** Unbilled equipment hire, unsettled labor, QS subcontract valuation differences, and remaining Cost to Complete (CTC) estimates dated to the reporting cut-off.

### Step 3: Review Automated Package Reconciliation (`04_Package CVR Engine`)
Open `04_Package CVR Engine`. Dynamic arrays extract every unique package code automatically and compute baseline target margin, comparison financial revenue vs. risk-adjusted CVR revenue, booked cost, accruals, actual incurred cost, CTC, **EAC**, forecast profit, forecast margin, margin drift (percentage points), and control status (`NORMAL`, `YELLOW ALERT - MARGIN DECLINE`, or `RED ALERT - FREEZE PROCUREMENT`).

### Step 4: Inspect Profit Reality & Execute Commercial Actions (`05` & `06`)
- Open **`05_Profit Reality & Margin Drift Dashboard`** to inspect total book profit vs. forecast CVR profit, the reconciliation adjustment gap, accrual-to-incurred health ratio, project gross margin status, and the sorted non-normal package exception matrix.
- Open **`06_Claims & Procurement Control Orders`** to review high-value claims lacking Level A evidence alongside red-alert packages flagged for commercial, procurement, and payment review. Save a dated local workbook copy for each reporting month.

> **Browser Demo vs. Full Excel Scope:** You can test a simplified single-package version of Steps 1–3 in the [Interactive Browser Trial Experience](https://hyvoid.github.io/construction-cvr-accruals-excel-template/). Multi-package consolidation, cut-off date filtering across three ledgers, ranked exception matrices, and `06_Claims & Procurement Control Orders` require the free Early Access [Excel Workbook (`.xlsx`)](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind Construction CVR & Accruals (and 4 Costly Blind Spots)

> **Core Principle:** Project profit must be measured using **reasonably supportable revenue** and the **full expected cost required to complete the entire scope**—locked to a single monthly cut-off date, never just the invoices processed in accounts payable so far.

Construction contractors and project teams frequently discover job losses in the final two months of a project because traditional ledger reporting suffers from four structural blind spots:

#### 1. The "Invoice Lag Illusion" Blind Spot (Invoiced Cost vs. Incurred Cost)
- **What happens in practice:** *Illustrative example:* A subcontract package reports $1{,}000{,}000$ in certified revenue against $700{,}000$ in booked AP costs, displaying $300{,}000$ in apparent profit.
- **Why the common approach fails:** Site labor, plant hire, and completed subcontract work occur weeks before vendor invoices are approved and posted. If $180{,}000$ of unbilled site liabilities already exist at cut-off, actual incurred cost is $880{,}000$—reducing incurred profit to $120{,}000$ before remaining work is even counted.
- **The consequence:** Bleeding trade packages look healthy on the monthly P&L until late invoices wipe out project cash.
- **How this workbook addresses it:** `03_Site Accruals & CTC` and `04_Package CVR Engine` aggregate cut-off-valid booked costs and operational site accruals into **Actual Incurred Cost**:
  $$\text{Actual Incurred Cost} = \text{Booked Cost} + \text{Site Accruals}$$

#### 2. The "100% Claim Trap" Blind Spot (Face-Value Variations)
- **What happens in practice:** A project submits $200{,}000$ in pending change orders and counts $100\%$ of face value as revenue despite partial evidence or active dispute.
- **Why the common approach fails:** A submitted variation is not guaranteed recoverable entitlement. Under an illustrative Level B evidence rating ($50\%$ confidence factor), only $100{,}000$ is reflected in the risk-adjusted forecast.
- **The consequence:** Uncertain claims inflate Work in Progress (WIP) revenue mid-project and trigger sharp write-downs at final account.
- **How this workbook addresses it:** `01_Value & Variation Register` weights every pending variation by configurable evidence tier (`A`, `B`, or `C`) while keeping the comparison financial recognition factor separate so the revenue gap stays transparent:
  $$\text{Risk-Adjusted Variation} = \text{Submitted Variation Amount} \times \text{Confidence Factor}$$

#### 3. The "Sunk Cost Only" Blind Spot (Ignoring Remaining Cost to Complete)
- **What happens in practice:** *Illustrative example:* Against $1{,}000{,}000$ in risk-adjusted revenue, booked costs are $600{,}000$ and accruals are $100{,}000$ ($700{,}000$ incurred), leaving $300{,}000$ of apparent margin—yet $250{,}000$ of work remains to finish the package.
- **Why the common approach fails:** Evaluating costs incurred to date ignores the remaining expenditure needed to reach practical completion. Adding $250{,}000$ of Cost to Complete (CTC) raises **Estimate at Completion (EAC)** to $950{,}000$, cutting true forecast profit to $50{,}000$.
- **The consequence:** Teams postpone commercial intervention because to-date spend appears below budget.
- **How this workbook addresses it:** `04_Package CVR Engine` calculates package-level EAC directly:
  $$\text{EAC} = \text{Booked Cost} + \text{Site Accruals} + \text{Remaining CTC}$$

#### 4. The "Portfolio Averaging" Blind Spot (Project Totals Masking Losing Trades)
- **What happens in practice:** Management reviews a single consolidated project gross margin, where a $+15\%$ gain on concrete hides a $-25\%$ overrun on MEP or facade subcontracting.
- **Why the common approach fails:** Aggregate job totals conceal package-level margin fade until the losing trade is already built and commercial leverage over payments or procurement is gone.
- **The consequence:** Cost overruns compound silently across monthly payment cycles.
- **How this workbook addresses it:** `04_Package CVR Engine` computes **Margin Drift** ($\text{Forecast CVR Margin} - \text{Baseline Target Margin}$) per package, ranking all non-normal packages on `05_Profit Reality & Margin Drift Dashboard` and routing red alerts to `06_Claims & Procurement Control Orders`.

### Why Understanding CVR Is Easy — But Applying It Yourself Breaks Down

Individually, adding accruals and CTC to booked cost is simple arithmetic. Running a clean monthly CVR across 10 to 50+ trade packages inside an ad-hoc spreadsheet breaks down because six operational controls must stay synchronized simultaneously:

| Interacting Factor | What Goes Wrong in a DIY Spreadsheet / Manual Process | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Single Monthly Cut-Off Enforcement** | Mixing invoices posted in early November with October valuations and mid-month site accruals corrupts monthly margin comparisons. | Filters certified valuations, booked costs (by business actual date), accruals, and CTC dynamically against one `00_Global Parameters!$C$5` cut-off date. |
| **Package-Code Aggregation Across 3 Ledgers** | Adding a new subcontract package forces manually inserting rows, updating `SUMIFS` ranges across multiple tabs, and fixing broken links. | Extracts unique package codes dynamically via `=UNIQUE(TOCOL(...))` in `04_Package CVR Engine`, pulling revenue, ledger costs, accruals, and CTC automatically. |
| **Comparing Book Reality vs. CVR Reality** | Overwriting reported revenue with risk-adjusted revenue hides *why* commercial forecasts differ from accounting reports during finance reviews. | Computes both Financially Reported Profit and Forecast CVR Profit side by side, quantifying the exact adjustment gap on `05_Profit Reality & Margin Drift Dashboard`. |
| **Dynamic Threshold & Alert Governance** | Hard-coding variation weights ($85\%/50\%/10\%$) and drift triggers ($-3\%/-5\%$) inside individual rows makes policy changes slow and error-prone. | Centralizes all 11 parameters in `00_Global Parameters!C4:C14` so threshold updates cascade across CVR statuses, dashboard diagnostics, and control orders immediately. |
| **Converting Exceptions into Action Lists** | Highlighting red cells inside a 40-package table still leaves QS and procurement leads manually copying claims and red-alert trades into meeting agendas. | Uses `FILTER()` and `CHOOSECOLS()` in `06_Claims & Procurement Control Orders` to extract high-value unsubstantiated claims and red-alert packages automatically. |
| **Text-Formatted Exports & Spill Hygiene** | Pasting ERP exports containing text-formatted dates or numbers breaks date comparisons (`<= Cut-off`) silently or triggers `#VALUE!` / `#SPILL!` errors. | Documents explicit input validation rules and troubleshooting checks for cut-off dates, paste-values discipline, and unobstructed dynamic spill ranges. |

### Traditional Ledger Reporting & Manual Spreadsheets vs. This Workbook

An experienced Quantity Surveyor can assemble a CVR pack manually each month given enough time. The practical difference is repeatability, cut-off discipline, and immediate exception visibility:

| Real-World Challenge | Traditional Ledger & Ad-Hoc Spreadsheets | How This Workbook Handles It |
| :--- | :--- | :--- |
| **AP Invoice Lag & Site Accruals** | Month-end P&L overstates profit because unbilled plant, labor, and subcontract variances have not hit AP yet. | Captures unbilled site liabilities explicitly in `03_Site Accruals & CTC` and monitors the accrual-to-incurred ratio against `00_Global Parameters!$C$12`. |
| **Disputed Change Orders & WIP** | Submitted variations are booked at $100\%$ face value or adjusted inconsistently in off-sheet notes. | Applies centralized A/B/C evidence confidence tiers while isolating high-value claims lacking Level A support. |
| **Package-Level EAC & Drift Tracking** | Consolidated project summaries mask individual trade losses and ignore remaining Cost to Complete. | Evaluates EAC, forecast margin, and percentage-point margin drift per trade package automatically. |
| **Turning Monthly Reviews into Action** | Static CVR tables sit in folders without prioritized follow-up lists for claims or procurement controls. | Generates prioritized claim follow-up and red-alert review instructions in `06_Claims & Procurement Control Orders`—while leaving contractual entitlement, payment notices, and formal procurement freezes firmly under your team's legal and commercial governance. |

---

## Who Uses It & Supported Scenarios

### Intended Users

- **Early-Career & Rising Quantity Surveyors (QS):** Run structured monthly package-level valuations, variation risk adjustments, and EAC reconciliations without building complex spreadsheet engines from scratch.
- **Project Managers & Site Engineers:** Connect unbilled site liabilities and remaining Cost to Complete (CTC) directly to package margins in clear commercial terms.
- **Small-to-Midsize Contractors & Owners:** Gain structured trade-package visibility across residential, commercial fit-out, civil, facade, and MEP projects without adopting heavyweight enterprise construction ERP suites.
- **Project Accountants & Cost Controllers:** Bridge the timing gap between accounts-payable general ledger postings and physical site progress at a single monthly cut-off.
- **Subcontract & Procurement Coordinators:** Identify packages drifting below target margin early enough to trigger commercial cost reviews, valuation verifications, and payment checks.

### Supported Scenarios

- **Multi-Package Month-End CVR Closes:** Reconciling 10 to 50+ subcontract packages across civil, structural, MEP, facade, and interior fit-out scopes.
- **Variation-Heavy Commercial Projects:** Separating Level A substantiated claims from Level B/C disputed or weakly evidenced change orders before reporting project margin.
- **Graduating from Basic Invoice Logs:** Moving from ad-hoc cost trackers to a repeatable monthly CVR and accruals cadence with auditable cut-off controls.

### Scope Boundaries & Limitations

This workbook is an **offline monthly package-level CVR, accruals, and EAC decision-support workbook** in Microsoft Excel (currently offered as a **Free Early Access** release). Out of the box, it is **not** intended as:

- A transactional construction ERP, statutory accounting ledger, or formal IFRS 15 / ASC 606 revenue-recognition engine (confidence factors are configurable management assumptions, not statutory accounting standards or contractual approval probabilities).
- A legal entitlement determination or automated contractual suspension/payment-withholding notice (instructions generated in `06_Claims & Procurement Control Orders` are internal management prompts that must be verified against subcontract terms, local construction payment legislation, and internal approval authority).
- A multi-user concurrent database (avoid simultaneous editing of dynamic spill areas during monthly close; a controlled single-editor workflow is recommended).
- **Excel Compatibility & Row Scale:** Relies on modern Excel dynamic-array and array-shaping functions (`UNIQUE`, `TOCOL`, `CHOOSECOLS`, `FILTER`, `SORT`, `LET`, `XLOOKUP`, `SUMIFS`). Requires **Microsoft 365**, **Excel 2024**, or **Excel for the Web** (or a compatible WPS version supporting `TOCOL` and `CHOOSECOLS`). Excel 2016, Excel 2019, and **perpetual Excel 2021** (which does not natively support `TOCOL` or `CHOOSECOLS`) are not compatible. Default source ranges cover up to **5,000 rows** per input sheet (administrators can extend ranges; recommended routine volume is below **50,000 rows** per table).

---

## Technical Details

<details>
<summary>For technical reviewers, quantity surveyors, and Excel practitioners — expand for architecture, worked scenario, formula reference, validation rules, operating procedure, and troubleshooting.</summary>

### Workbook Architecture (7 Worksheets Across 4 Layers)

| Layer | Sheet | Primary Responsibility |
| :--- | :--- | :--- |
| **Global Control** | `00_Global Parameters` | 11 centralized parameters (`C4:C14`): currency symbol, cut-off date, financial variation factor, A/B/C confidence factors, yellow/red drift thresholds, accrual warning threshold, claim follow-up threshold, target gross margin |
| **Data Inputs** | `01_Value & Variation Register` | Package baseline revenue/cost, certified value and dates, pending variations and A/B/C evidence levels |
| **Data Inputs** | `02_Booked Cost Ledger` | Financial cost ledger records with posting date and business actual occurrence date |
| **Data Inputs** | `03_Site Accruals & CTC` | Unbilled equipment hire, unsettled labor, QS subcontract valuation differences, and remaining CTC estimates |
| **Calculation Engine** | `04_Package CVR Engine` | Dynamic unique package list, revenue reconciliation, cost/accrual aggregation, EAC, forecast profit/margin, margin drift, and alert status |
| **Management Output** | `05_Profit Reality & Margin Drift Dashboard` | Book vs. CVR profit reconciliation, accrual health & project margin diagnostics, ranked non-normal exception matrix |
| **Action Output** | `06_Claims & Procurement Control Orders` | High-value non-Level-A claim follow-up list and red-alert procurement/payment review instructions |

#### Data Flow

```text
                   GLOBAL PARAMETERS
             Cut-off / Risk / Thresholds
                          |
        +-----------------+-----------------+
        |                 |                 |
        v                 v                 v
  VALUE & VO         BOOKED COST       SITE ACCRUALS
  REGISTER            LEDGER              & CTC
        |                 |                 |
        +-----------------+-----------------+
                          |
                          v
                 PACKAGE CVR ENGINE
                          |
          +---------------+---------------+
          |                               |
          v                               v
   MANAGEMENT DASHBOARD           ACTION INSTRUCTION SHEETS
   Profit & Margin Drift          Claims / Procurement / Payment
```

### Browser Trial Architecture vs. Excel Workbook

The GitHub Pages trial (`https://hyvoid.github.io/construction-cvr-accruals-excel-template/`) provides a lightweight browser walkthrough demonstrating single-scenario accruals, variation weighting, and EAC mechanics. It does not replicate the seven-worksheet multi-package Excel architecture, cut-off date filtering across three ledgers, ranked margin-drift exception matrix, `06_Claims & Procurement Control Orders`, or offline `.xlsx` monthly archiving.

### Illustrative Worked Example

*The following scenario uses illustrative figures (not actual project results) to demonstrate package-level CVR reconciliation at a monthly cut-off:*

| Input Item | Illustrative Amount |
| :--- | ---: |
| Baseline Contract Revenue | `1,200,000` |
| Baseline Target Cost | `1,050,000` |
| Certified Revenue (on or before cut-off) | `850,000` |
| Pending Variations (Evidence Level `B`, default $50\%$) | `200,000` |
| Booked Ledger Cost (valid business actual date) | `720,000` |
| Unbilled Equipment & Labor Accruals | `80,000` |
| QS Subcontract Valuation Difference | `40,000` |
| Remaining Cost to Complete (CTC) | `260,000` |

**Step-by-Step Reconciliation:**
1. **Baseline Target Margin:** $(1{,}200{,}000 - 1{,}050{,}000) / 1{,}200{,}000 = 12.5\%$.
2. **Risk-Adjusted CVR Revenue:** $850{,}000 + (200{,}000 \times 50\%) = 950{,}000$.
3. **Actual Incurred Cost:** $720{,}000 + 80{,}000 + 40{,}000 = 840{,}000$.
4. **Estimate at Completion (EAC):** $840{,}000 + 260{,}000 = 1{,}100{,}000$.
5. **Forecast Profitability & Drift:**
   - **Forecast CVR Profit:** $950{,}000 - 1{,}100{,}000 = -150{,}000$
   - **Forecast CVR Margin:** $-150{,}000 / 950{,}000 = -15.8\%$
   - **Margin Drift:** $-15.8\% - 12.5\% = -28.3\text{ percentage points}$ (triggers `RED ALERT - FREEZE PROCUREMENT`)

### Formula Reference

#### 1. `00_Global Parameters` (`C4:C14`)

| Cell | Parameter | Illustrative Default |
| :--- | :--- | :--- |
| `C4` | Currency Symbol | User-defined |
| `C5` | Cut-off Date | `2026-10-31` |
| `C6` | Financial Variation Recognition Factor | `100%` |
| `C7` / `C8` / `C9` | Level A / B / C Variation Confidence Factors | `85%` / `50%` / `10%` |
| `C10` / `C11` | Margin Drift Yellow / Red Thresholds | `-3.0%` / `-5.0%` |
| `C12` | Accrual Warning Threshold | `15.0%` |
| `C13` | Claim Follow-up Amount Threshold | `100,000` |
| `C14` | Project Target Gross Margin | `12.0%` |

#### 2. Input Sheets (`01`–`03`)

```excel
' 01_Value & Variation Register
' J5 (Cut-off Valid Certified Revenue):
=IF(A5:A5000="", "", IF(G5:G5000<='00_Global Parameters'!$C$5, F5:F5000, 0))
' K5 (Variation Confidence Factor):
=IF(A5:A5000="", "", IF(I5:I5000="A", '00_Global Parameters'!$C$7, IF(I5:I5000="B", '00_Global Parameters'!$C$8, '00_Global Parameters'!$C$9)))
' L5 (Risk-Adjusted Variation Value):
=IF(A5:A5000="", "", H5:H5000 * K5#)
' M5 (Comparison Financially Recognized Pending Variation):
=IF(A5:A5000="", "", H5:H5000 * '00_Global Parameters'!$C$6)

' 02_Booked Cost Ledger (filtered by Business Actual Date in Col C)
' G5: =IF(A5:A5000="", "", IF(C5:C5000<='00_Global Parameters'!$C$5, "Included", "Excluded - Future Period"))
' H5: =IF(A5:A5000="", "", IF(C5:C5000<='00_Global Parameters'!$C$5, F5:F5000, 0))

' 03_Site Accruals & CTC (Equipment D + Labor E + QS Variance F; CTC in G)
' H5: =IF(A5:A5000="", "", IF(C5:C5000<='00_Global Parameters'!$C$5, "Included", "Excluded - Future Period"))
' I5: =IF(A5:A5000="", "", IF(C5:C5000<='00_Global Parameters'!$C$5, D5:D5000 + E5:E5000 + F5:F5000, 0))
' J5: =IF(A5:A5000="", "", IF(C5:C5000<='00_Global Parameters'!$C$5, G5:G5000, 0))
```

#### 3. `04_Package CVR Engine`

```excel
' A5 (Unique Package Codes):
=UNIQUE(TOCOL('01_Value & Variation Register'!A5:A5000, 1))

' B5 (Package Name):
=XLOOKUP(A5#, '01_Value & Variation Register'!A5:A5000, '01_Value & Variation Register'!B5:B5000, "")

' C5 (Baseline Target Margin):
=LET(
    rev, SUMIFS('01_Value & Variation Register'!D5:D5000, '01_Value & Variation Register'!A5:A5000, A5#),
    cost, SUMIFS('01_Value & Variation Register'!E5:E5000, '01_Value & Variation Register'!A5:A5000, A5#),
    IF(rev=0, 0, (rev - cost) / rev)
)

' D5 (Financially Reported Revenue) & E5 (Risk-Adjusted CVR Revenue):
=SUMIFS('01_Value & Variation Register'!J5#, '01_Value & Variation Register'!A5:A5000, A5#) + SUMIFS('01_Value & Variation Register'!M5#, '01_Value & Variation Register'!A5:A5000, A5#)
=SUMIFS('01_Value & Variation Register'!J5#, '01_Value & Variation Register'!A5:A5000, A5#) + SUMIFS('01_Value & Variation Register'!L5#, '01_Value & Variation Register'!A5:A5000, A5#)

' F5 (Booked Cost), G5 (Accruals), H5 (Incurred Cost), I5 (CTC), J5 (EAC):
=SUMIFS('02_Booked Cost Ledger'!H5#, '02_Booked Cost Ledger'!D5:D5000, A5#)
=SUMIFS('03_Site Accruals & CTC'!I5#, '03_Site Accruals & CTC'!B5:B5000, A5#)
=F5# + G5#
=SUMIFS('03_Site Accruals & CTC'!J5#, '03_Site Accruals & CTC'!B5:B5000, A5#)
=H5# + I5#

' K5 (Book Profit), L5 (CVR Profit), M5 (CVR Margin), N5 (Margin Drift), O5 (Control Status):
=D5# - F5#
=E5# - J5#
=IF(E5#=0, 0, L5# / E5#)
=M5# - C5#
=IF(N5#<='00_Global Parameters'!$C$11, "RED ALERT - FREEZE PROCUREMENT", IF(N5#<='00_Global Parameters'!$C$10, "YELLOW ALERT - MARGIN DECLINE", "NORMAL"))
```

#### 4. `05_Profit Reality & Margin Drift Dashboard` & `06_Claims & Procurement Control Orders`

```excel
' 05_Dashboard — Book Profit (C5), CVR Profit (C6), Adjustment Gap (C7), Warning (D7)
=SUM('04_Package CVR Engine'!K5#)
=SUM('04_Package CVR Engine'!L5#)
=C5-C6
="Warning: Reported profit exceeds the CVR forecast by "&'00_Global Parameters'!$C$4&TEXT(C7,"#,##0.00")&", primarily due to incomplete accruals and variation recognition assumptions."

' 05_Dashboard — Accrual Health & Margin Diagnostic (C8)
=LET(
    accr_rate, SUM('04_Package CVR Engine'!G5#) / SUM('04_Package CVR Engine'!H5#),
    real_gpm, SUM('04_Package CVR Engine'!L5#) / SUM('04_Package CVR Engine'!E5#),
    accr_msg, IF(accr_rate>'00_Global Parameters'!$C$12, "【Accrual Warning: "&TEXT(accr_rate,"0.0%")&" exceeds threshold】", "【Accrual Health: "&TEXT(accr_rate,"0.0%")&"】"),
    gpm_msg, IF(real_gpm<'00_Global Parameters'!$C$14, "【Project margin below target: "&TEXT(real_gpm,"0.0%")&" < "&TEXT('00_Global Parameters'!$C$14,"0.0%")&"】", "【Project margin meets target: "&TEXT(real_gpm,"0.0%")&"】"),
    accr_msg & " | " & gpm_msg
)

' 05_Dashboard — Sorted Margin Drift Exception Matrix (A12)
=SORT(
    FILTER(
        '04_Package CVR Engine'!A5:O5000,
        ('04_Package CVR Engine'!A5:A5000<>"")*('04_Package CVR Engine'!O5:O5000<>"NORMAL"),
        "All packages are currently within control thresholds"
    ),
    14, 1
)

' 06_Control Orders — Claim Follow-up List (A5) & Red Alert List (G5)
=FILTER(
    CHOOSECOLS('01_Value & Variation Register'!A5:I5000, 1, 2, 8, 9),
    ('01_Value & Variation Register'!A5:A5000<>"")*('01_Value & Variation Register'!H5:H5000>='00_Global Parameters'!$C$13)*('01_Value & Variation Register'!I5:I5000<>"A"),
    "No claims meet the follow-up threshold"
)

=FILTER(
    CHOOSECOLS('04_Package CVR Engine'!A5:O5000, 1, 2, 12, 14),
    ('04_Package CVR Engine'!A5:A5000<>"")*('04_Package CVR Engine'!N5:N5000<='00_Global Parameters'!$C$11),
    "No package has reached the red alert threshold"
)
```

*(Action instructions in `E5` and `K5` on `06_Claims & Procurement Control Orders` wrap `INDEX(A5#, 0, ...)` and `XLOOKUP()` in `LET()` to produce structured commercial review prompts.)*

### Validation Rules & Design Integrity Cross-Check

* **Key Input Rules:** Package Codes must match identically across `01`, `02`, and `03`; all dates (Cut-off, Certification Date, Posting Date, Business Actual Date, Accrual Date) must be valid Excel dates (not text); Variation Level must be `A`, `B`, or `C`; all revenue, cost, accrual, and CTC fields must be numeric; dynamic spill areas must remain unobstructed; Excel calculation mode should stay set to **Automatic**.
* **Specification Mapping Check:** Design cross-check maps **26 input fields**, **33 key output fields**, **11 global parameters**, **15 CVR engine output columns**, **5 dashboard output groups**, and **4 action-sheet output groups** (design-level mapping verification; always test your own populated project file before relying on outputs).

### Monthly Operating Procedure & Data Maintenance

1. Update the monthly **Cut-off Date** and review thresholds in `00_Global Parameters`.
2. Paste values into `01_Value & Variation Register` (QS valuations & variations), `02_Booked Cost Ledger` (finance ledger exports), and `03_Site Accruals & CTC` (site accruals & remaining CTC). Do not overwrite calculated columns.
3. Verify cut-off classification columns in Sheets `02` and `03` to confirm future-period records are excluded.
4. Review `04_Package CVR Engine` for package EAC, forecast margin, and drift status.
5. Review `05_Profit Reality & Margin Drift Dashboard` for profit reconciliation, accrual health, and exception rankings.
6. Review `06_Claims & Procurement Control Orders` and validate all proposed commercial/payment actions against contracts and company approval procedures before issuing instructions.

*Adding a new trade package:* Add its Package Code and Name in `01_Value & Variation Register`; `04_Package CVR Engine` incorporates it automatically via `UNIQUE(TOCOL(...))`.

### Compatibility, Scale & Troubleshooting

* **Required Spreadsheet Environment:** **Microsoft 365**, **Excel 2024**, or **Excel for the Web** (or a compatible WPS version supporting `TOCOL()` and `CHOOSECOLS()`). Excel 2016, Excel 2019, and perpetual Excel 2021 (which lacks native `TOCOL` and `CHOOSECOLS`) are not compatible. Zero VBA macros (`.xlsx`).
* **Formula Capacity:** Default source ranges cover up to **5,000 rows** (`5:5000`); administrators can extend ranges (recommended routine volume below **50,000 rows** per table).
* **`#SPILL!` errors:** Clear blocking text, spaces, or merged cells inside the highlighted spill range without deleting the anchor formula.
* **Costs do not aggregate:** Verify Business Actual Date is on or before Cut-off Date, Package Code matches `01_Value & Variation Register`, amounts/dates are not stored as text, and calculation mode is Automatic.
* **`#VALUE!` errors after import:** Convert text-formatted numbers or dates from ERP exports into valid numeric/date formats using Paste Values.
* **Currency symbol mismatch:** Updating `00_Global Parameters!C4` updates text prompts/labels; synchronize Excel number-format currency symbols on monetary columns if switching project currencies.

</details>

---

## Questions, Feedback & Ongoing Product Updates

Because this workbook is released as **Free Early Access**, practical QS and project-team feedback is especially valuable for catching edge cases and refining future revisions. Use the channels below:

- **Questions & workflow fit:** [Ask a question](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Share an idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or calculation issue:** [Open the bug report form](https://github.com/HyVoid/construction-cvr-accruals-excel-template/issues/new?template=bug-report.yml) *(include your workbook version, Excel version, affected worksheet or formula, expected vs. actual result, and reproducible steps)*
- **Product updates & changelog:** [Follow product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

*Privacy & data handling reminder: Share synthetic or adequately de-identified examples only. Do not publish raw workbooks, live client contracts, subcontractor pricing, interim valuation certificates, disputed claim correspondence, personal email addresses, or confidential project margins in public GitHub issues or discussions. For browser-based tools, do not infer data storage, transmission, or retention behavior from the user interface alone—use synthetic data whenever uncertain.*

---

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook (Free / Pay What You Want):** [View Construction Monthly CVR & Accruals Workbook in the Workshop](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

If your monthly CVR process connects to tender estimating, AIA cost tracking, BOQ takeoffs, or full project progress control, these adjacent tools cover related construction workflows:

- [**construction-estimating**](https://github.com/HyVoid/construction-estimating) — Standardizes construction tender estimating and turns completed estimates into reusable cost libraries.
- [**AIA-Construction-Estimating**](https://github.com/HyVoid/AIA-Construction-Estimating) — Compares construction estimates against actual costs throughout project delivery using AIA-standard formats.
- [**construction-project-management**](https://github.com/HyVoid/construction-project-management) — Integrates budgets, change orders, progress billing, and cash flow into one construction project control framework.
- [**Residential-Construction-Estimating**](https://github.com/HyVoid/Residential-Construction-Estimating) — Estimates residential construction costs from BOQ takeoffs and rates while tracking approved budgets against actual spending.
- [**tunnel-cost-estimating**](https://github.com/HyVoid/tunnel-cost-estimating) — Estimates drill-and-blast tunnel excavation, support, equipment, and labor requirements into a complete project cost and BOQ.

---

## License

The files in this repository are licensed under the **Apache License 2.0**.

See the [LICENSE](LICENSE) file for the complete license text. You are free to use, modify, and distribute repository materials covered by this license in accordance with its terms. If packaged Excel deliverables downloaded via external store listings specify additional or separate terms, refer to the license documentation included with that package.

---

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Construction Monthly CVR & Accruals Workbook in the Workshop](https://theseusworkshop.com/l/cnjyy?utm_source=github&utm_medium=GitHub%20README) to inspect workbook previews and download the unlocked, macro-free Excel workbook (Free / Pay What You Want).
2. **Read the logic behind the numbers:** [Explore Construction & Project Controls in the Journal](https://blog.theseusworkshop.com/solutions/construction-project-controls) for operational guides on scheduling rules, progress measurement, and construction cash curves.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**

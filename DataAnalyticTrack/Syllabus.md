# Data Analytic Track — Syllabus

**Duration:** 7 weeks (compressible to 6 — see note at end)
**Level:** Beginner (no prior programming assumed)
**Stack:** Python, Jupyter, pandas, matplotlib/seaborn
**Capstone deliverable:** A business insights report + a presentation to "leadership," 
**Data:**  `Data/capstonedata_2026.csv`

---

## Program goals
By the end of the program, a new employee can independently:
1. Work fluently in a Python/Jupyter/pandas environment.
2. Load and handle data larger than memory (~23M rows) responsibly.
3. Clean and reshape messy real-world data into an analysis-ready form.
4. Run exploratory data analysis (EDA) and compute business metrics that answer real questions.
5. Communicate findings through clear visuals and a written report.
6. Present data-driven recommendations to a non-technical audience.

## How to read this syllabus
Each week lists: **Objectives → Topics → Hands-on → Reading → Deliverable.** Detailed lesson content lives in each week's `reading.md`; instructor guidance in `teaching_notes.md`; exercises in `notebook.ipynb`.

## Assessment & deliverables
Weekly deliverables (Weeks 1–6) build directly toward the capstone data. Each is reviewed by a mentor against a short checklist in that week's teaching notes. The Week 7 capstone is graded against `capstone/rubric.md`. 

---

## Week 0 (pre-start) — Setup
Complete [setup/environment_setup.md](setup/environment_setup.md) before Week 1: install Python, create the project environment, launch Jupyter, and confirm you can read the first rows of the dataset. Budget ~1–2 hours. Ask your mentor if you get stuck — environment friction is normal and not a reflection of ability.

---

## Week 1 — Orientation: the analyst's mindset & your toolkit
**Objectives**
- Understand what a data analyst does and the end-to-end analytics workflow.
- Learn the business context: who our retailer is and what leadership cares about.
- Get comfortable in Jupyter; run your first cells.
- Meet the dataset via its data dictionary; take a first, careful look.

**Topics:** The analytics workflow (question → data → analysis → insight → recommendation); business & domain context (footwear/apparel retail, KPIs leaders watch); Jupyter basics; reading a data dictionary; why 23M rows changes how you work.

**Hands-on:** Launch Jupyter; load a *sample* of the data; inspect columns, dtypes, `head()`; verify the data dictionary against reality.

**Reading:** `week01/reading.md`

**Deliverable:** "First look" memo (½–1 page): 5 business questions you'd ask of this data + 3 things you noticed or found surprising in your first inspection.

---

## Week 2 — Python & pandas foundations
**Objectives**
- Learn the Python essentials an analyst actually uses.
- Understand pandas `Series` and `DataFrame`.
- Load large data responsibly: `dtype`, `usecols`, `nrows`, `chunksize`, sampling.
- Select, filter, and sort data to answer concrete questions.

**Topics:** Variables & types; lists/dicts; functions; the pandas data model; reading CSVs efficiently; the "load only what you need" mindset; boolean filtering; sorting.

**Hands-on:** Build a reusable loader that reads a memory-safe slice/sample; answer 6 targeted questions (e.g., total US sales in a sample, count of returns, top countries).

**Reading:** `week02/reading.md`

**Deliverable:** A notebook that loads a clean sample and answers the 6 questions, with a short written explanation of *why* you can't just load all 23M rows at once.

---

## Week 3 — Data cleaning & wrangling
**Objectives**
- Diagnose and handle data-quality issues (missing values, types, inconsistencies).
- Parse dates and engineer useful derived columns.
- Correctly reason about returns (negative units/sales) and currency (local vs reporting).
- Produce an analysis-ready table.

**Topics:** Missing data (`Color`, `Width`, `Is Loyalty`); type coercion; `parse_dates`; derived fields (net sales, discount depth, year/month); the returns sign convention; choosing reporting currency for cross-region comparison.

**Hands-on:** Write a cleaning pipeline (function) that takes a raw chunk and returns a tidy, typed, enriched DataFrame.

**Reading:** `week03/reading.md`

**Deliverable:** A documented cleaning notebook + a one-paragraph "data-quality note" listing the issues found and the decisions made (and why).

---

## Week 4 — Exploratory data analysis & aggregation
**Objectives**
- Summarize data with descriptive statistics.
- Aggregate with `groupby`, `agg`, and `pivot_table`.
- Answer business questions: sales by region/product/time; return patterns.

**Topics:** Descriptive stats; split-apply-combine; multi-level grouping; pivot tables; rates and ratios; aggregating across chunks for the full dataset (map-reduce style).

**Hands-on:** Compute sales by country and product line; monthly trend; return rate by category — over a large sample (and optionally the full file via chunked aggregation).

**Reading:** `week04/reading.md`

**Deliverable:** An EDA notebook surfacing 8–10 findings, each stated as a one-sentence "so what."

---

## Week 5 — Data visualization & storytelling
**Objectives**
- Build clear charts with matplotlib and seaborn.
- Match the chart type to the question.
- Apply design principles; avoid misleading or cluttered visuals.
- Sequence charts into a narrative.

**Topics:** Figure/axes model; bar, line, distribution, and small-multiple charts; titles/labels/annotations; color and accessibility; chartjunk; the "one chart, one message" rule.

**Hands-on:** Turn three Week 4 findings into presentation-quality, fully labeled charts.

**Reading:** `week05/reading.md`

**Deliverable:** A polished chart set (3–5 charts) that answers one business question, each with a takeaway caption.

---

## Week 6 — Business analytics: from metrics to insight
**Objectives**
- Define and compute core retail KPIs.
- Segment and compare to generate hypotheses.
- Move from "what the data says" to "what we should do."

**Topics:** Gross vs net sales; return rate (units & value); discount/promo depth; AOV; units per order; margin proxies; segmentation by region/product/gender/segment; trend & seasonality; framing recommendations.

**Hands-on:** Build a KPI summary table; compare two segments; draft 3 candidate recommendations with supporting evidence.

**Reading:** `week06/reading.md`

**Deliverable:** A KPI dashboard-style notebook + a draft "insights & recommendations" outline for the capstone.

---

## Week 7 — Capstone: insights report & presentation
**Objectives**
- Synthesize the program's work into a coherent business narrative.
- Write a structured business insights report.
- Present recommendations persuasively to a non-technical audience.

**Topics:** Report structure (exec summary → findings → recommendations → appendix); evidence and caveats; slide design; presenting to leadership; handling questions.

**Hands-on:** Assemble the report; build the deck; rehearse.

**Reading:** `week07/reading.md` + `capstone/capstone_brief.md`

**Deliverable (graded):**
1. **Business insights report** (4–8 pages): exec summary, 4–6 evidence-backed findings, 3 prioritized recommendations, methods/caveats appendix.
2. **Presentation** (~10 min + Q&A) to a mock leadership panel.

Graded against `capstone/rubric.md`.

---

## Compressing to 6 weeks
If you only have 6 weeks, **merge Weeks 5 and 6** into a single "Visualization & business metrics" week: teach the core chart types alongside the KPIs (students visualize the metrics as they compute them), and trim the standalone storytelling exercise. Keep Weeks 1–4 and the Week 7 capstone intact — the cleaning (W3) and aggregation (W4) weeks are load-bearing and should not be cut.

## Prerequisites & tools
- Python 3.10+; Jupyter Lab/Notebook; pandas, numpy, matplotlib, seaborn.
- See [setup/environment_setup.md](setup/environment_setup.md).

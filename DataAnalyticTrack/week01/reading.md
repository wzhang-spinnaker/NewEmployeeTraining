# Week 1 — Orientation: The Analyst's Mindset & Your Toolkit

> **This week:** Understand what the job is, meet the dataset you'll use for 6 weeks, and run your first analysis cell in Jupyter notebook.

**Time:** ~5 hours. **Prereq:** [environment_setup.md](../setup/environment_setup.md) done.

---

## 1. What a data analyst actually does

The job isn't "knowing Python" or "making charts" — those are tools. The job is **turning a business question into a defensible recommendation using data.** Every task follows this loop:

```
QUESTION → DATA → ANALYSIS → INSIGHT → RECOMMENDATION
```

The two ends are the hardest and matter most:
- **Question:** "How are sales?" is useless. "Is our return rate on Shoes higher than Apparel, and rising?" drives a decision.
- **Recommendation:** Leaders want to know *what to do*, not just a number. "US running-shoe returns rose 9%→14%; audit the sizing guidance" beats "returns went up."

And always be **skeptical of your own results** before reporting them: *Is this number what I think it is? Did I double-count returns? Same currency? Representative sample?* We reward "I checked, here's why I trust it" over a fast answer.

---

## 2. The business context

Our data is from a **global footwear & apparel retailer.** Read the table as a *business*, not just numbers — every row is a real sale.

- **Two Product Lines:** Apparel (~⅔) and Shoes (~⅓), organized in a hierarchy: Product Line → Category Type → Segment → Sub-Segment.
- **Many countries:** US, Germany, UK, France, Spain, Canada, Italy… for Mens, Womens, Kids.
- **KPIs retail leaders watch:** sales (by region/product/time), **returns** (margin-killer, signals product issues), **discounts/promos** (revenue given away to drive sales), **mix** (what drives the business), **trend/seasonality**.

---

## 3. Meet the dataset

Read the [data dictionary](../reference/data_dictionary.md) once now. Headlines:

- **~23M rows** — each row is **one order line** (one product on one order).
- **28 columns:** identifiers, product hierarchy, money, and context.
- **Money appears twice:** local currency and **reporting currency (USD)**. To compare across countries, use the **USD `Reporting$` columns** — you can't add euros and pounds.
- **Returns aren't a separate file.** A return is a row with `Return Code = return`, `Units = -1`, and **negative** sales. This sign convention *will* trip you up once — that's normal.

**Why 23M rows changes everything:** Excel can't open it (~1M-row cap), and naively loading all of it can freeze your laptop. The lesson:

> **You rarely need all the data at once** — you need the right *slice* (a sample, a few columns, one country, one month) for the question at hand.

This week you only load a **sample**. Week 2 covers the safe patterns properly.

---

## 4. Your toolkit: Jupyter & pandas

**Jupyter** runs code in **cells**, one at a time, with immediate output — ideal for exploring. Two shortcuts you'll use constantly: `Shift+Enter` (run cell), `Esc` then `B` (new cell below).

**pandas** is the library for tabular data. Its core object is the **DataFrame** (a programmable spreadsheet); one column is a **Series**. You'll practice these in the notebook:

```python
import pandas as pd
df = pd.read_csv("../../Data/capstonedata_2026.csv", nrows=50000)  # a safe sample

df.shape                            # (rows, columns)
df.head()                           # first 5 rows
df.dtypes                           # column types
df["Country Code"].value_counts()   # rows per country
df["Product Line"].value_counts()   # Apparel vs Shoes
```

---

## 5. The habit to build: *verify before you trust*

Before any analysis, check:
1. **Shape** — how many rows/columns did I actually get?
2. **Columns & types** — is `Trans Date` a date or text? Is `Size` numeric or string?
3. **Values** — what countries appear? Negative sales (returns)? Blanks?
4. **Match the dictionary** — does reality agree with the docs? (Often not — e.g., `Is Loyalty Transaction` looks empty despite its name.)

This habit is the most valuable thing you'll build this week.

---

## 6. This week's deliverable

A **"First Look" memo** (½–1 page), due Friday:
1. **Five business questions** you'd answer with this data — specific and decision-oriented (see §1).
2. **Three observations** from inspecting a sample, each backed by what you saw (e.g., "`Is Loyalty Transaction` was blank in all 50,000 sampled rows").

Work through `notebook.ipynb` first — it walks you through the inspection.

## Key terms
DataFrame / Series · cell / kernel · sample · order line · return (sign convention) · local vs reporting currency · product hierarchy · KPI · data dictionary · verify before you trust.

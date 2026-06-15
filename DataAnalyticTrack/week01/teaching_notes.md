# Week 1 — Teaching Notes (Instructor / Mentor)

**Outcome:** Trainee understands the analytics workflow and business context, can open Jupyter and inspect a sample, and submits a "First Look" memo (5 questions + 3 evidence-backed observations).

## Schedule
| Day | Activity |
|-----|----------|
| Mon | Kickoff (~45 min, below); assign `reading.md` |
| Tue–Wed | Notebook (self-paced); 15-min stand-ups; office hours |
| Thu | Draft memo; 1:1 check-ins |
| Fri | Memo due; 60-min share-out + retro |

## Kickoff (~45 min)
1. **Frame the job, not the tool (10).** Draw the 5-stage loop; stress the two ends (question, recommendation). Ask each person for a retail question — use them to contrast vague vs sharp.
2. **The business (10).** Walk the product hierarchy + KPI list. "Every row is a real sale."
3. **The 23M-row problem (10).** Show the file size live; Excel can't open it, naive `read_csv` can freeze a laptop. Introduce "load a slice on purpose."
4. **Jupyter demo (10).** Live-run the first notebook cells (`Shift+Enter`, `df.head()`).
5. **Expectations (5).** Skepticism > speed. Setup friction is normal. Deliverable is a memo, not code.

## Common pitfalls
- **Loading the whole file** — someone will; treat the frozen kernel as a teachable moment, show `nrows=`.
- **Confusing the unnamed index column with data** — point it out.
- **Treating returns as errors** — negative units/sales are returns *by design*; clarify the sign convention early.
- **Adding across currencies** — if anyone sums `Local$ Sales` across countries, explain why USD `Reporting$` exists.
- **Path errors on `read_csv`** — have the absolute path ready as a fallback.
- **Over-polishing the memo** — it's half a page; reward sharp thinking, not length.

## Discussion prompts
- "What makes a question *answerable* with this data vs. not?"
- "Name a column whose name promised more than the data delivered." (→ `Is Loyalty Transaction`)
- "If you could add one column, what and why?" (→ cost/margin, customer ID)
- "Riskiest assumption if you reported total sales right now?" (→ return signs, currency, sampling)

## Notebook solution notes
Exploratory; answers vary by sample, but expect roughly: Apparel ≈ 2× Shoes; US far ahead, then DE/UK/FR/ES; ~13% returns; `Units` essentially ±1; `Is Loyalty Transaction` blank for all rows (the intended "gotcha" — praise anyone who flags it); negative `Reporting$ Sales` tied to returns.

Strong example questions: highest return *rate* by country and trend; share of Apparel revenue that's discount/promo-driven; monthly trend + seasonality; Shoes vs Apparel return rate; which Category Types are growing/shrinking.

## Memo review checklist
- [ ] 5 specific, decision-oriented questions (not "how are sales?")
- [ ] ≥2 reference real columns/concepts
- [ ] 3 observations, each backed by something actually seen
- [ ] ≥1 observation touches data quality (blanks, returns, types)
- [ ] Shows "verify before you trust" (compared dictionary to reality)
- [ ] Concise (≤ ~1 page)

**Green flags:** flags the empty loyalty column; distinguishes return *rate* from *count*; notes the currency issue unprompted.
**Red flags:** loaded the full file; treats returns as bad data; asks questions the data can't answer.


## Hand-off to Week 2
Collect memos; note recurring questions — reuse them as motivating examples when teaching efficient loading and filtering.

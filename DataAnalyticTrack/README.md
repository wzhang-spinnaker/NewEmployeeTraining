# Data Analytic Track — New Employee Training

A 7-week (flexible to 6) onboarding program that takes a **beginner** from "I've used a spreadsheet" to delivering a **business insights report and presentation** built on real, large-scale retail data.

## Who this is for
New employees joining the analytics function with little or no Python/SQL experience (new grad). We assume comfort with basic spreadsheets and a willingness to learn and basic Terminal and Python understanding. No prior programming project required.

## What you'll be able to do by the end
- Set up and work in a professional Python data-analysis environment (Jupyter + pandas).
- Load, clean, and wrangle a real, messy, **~23-million-row** retail transactions dataset.
- Explore data, compute business metrics, and find defensible insights.
- Visualize findings clearly and tell a story with data.
- Deliver a written **business insights report** and present recommendations to non-technique people.

## The dataset
Everything is built around `./Data/capstonedata_2026.csv` — anonymized sales transactions for a global footwear & apparel retailer (Apparel + Shoes, multiple regions, order and return lines, full product hierarchy, local + USD reporting currency). See [reference/data_dictionary.md](reference/data_dictionary.md).

> The file is ~4 GB / ~23M rows. You should **not** open it in Excel, and you should **not** naively `read_csv` the whole thing on day one (in case kill the computer memory). Learning to work with data bigger than memory is part of the curriculum (Week 2).

## How the program is structured
Each week contains three pieces:

| File                | Audience     | Purpose                                                                                  |
| ------------------- | ------------ | ---------------------------------------------------------------------------------------- |
| `reading.md`        | New employee | Self-study lesson + concepts to read before/with the week                                |
| `teaching_notes.md` | Mentor       | Facilitation guide: timing, talking points, pitfalls, discussion prompts, solution notes |
| `notebook.ipynb`    | New employee | Hands-on, runnable exercises for the week                                                |

Plus shared materials:
- [Syllabus.md](Syllabus.md) — the full week-by-week plan, objectives, and deliverables.
- [setup/environment_setup.md](setup/environment_setup.md) — one-time environment setup.
- [reference/data_dictionary.md](reference/data_dictionary.md) — column-by-column guide to the dataset.
- `capstone/` — the capstone brief and grading rubric (added with Week 7).

## Weekly rhythm (suggested)
- **Mon:** Read the week's `reading.md`; instructor kicks off with a 40-45 min concept session or examples.
- **Tue–Thu:** Work the notebook exercises.-
- **Fri:** Submit the week's deliverable; 1-hour review + retro.

## The 7 weeks at a glance
1. Orientation: the analyst's mindset & your toolkit
2. Python & pandas foundations (incl. working with data bigger than memory)
3. Data cleaning & wrangling
4. Exploratory data analysis & aggregation
5. Data visualization & storytelling
6. Business analytics: from metrics to insight
7. Capstone: insights report & presentation

> **Running 6 weeks instead of 7?** Merge Weeks 5 and 6 into a single "Visualization & business metrics" week and keep the capstone as the final week. See the Syllabus for the compression note.

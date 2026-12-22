# Project 4: Who is furthest behind?

Estimate poverty and electricity access for each LGA, show how sure you are, and publish it as a dashboard with its own web link.

**Data Lab Global · Data Literacy Academy · Portfolio track**

> **The data are synthetic.** They imitate Gambian patterns, but no real household is in them. They are not official statistics and must not be quoted as such. Only the map boundaries are real.

## Try it first: 45 minutes, Excel only

New to data work? Start here. Six towns, one water programme. Find out why the town with the highest figure may not be the safest choice. You need no coding.

1. Click **`try_it_first.xlsx`** in the list of files above.
2. Click the **download** button (the arrow pointing down) at the top right of the page that opens.
3. Open the file in Excel on a computer. If a yellow bar appears at the top, click **Enable Editing**.

The answers are on the last sheet. If you enjoy it, the full project is below. It needs Python or R.

**Want to learn this with a teacher?** Write to [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com) and ask about our courses.

## The situation

A minister has money for one programme and asks: *which LGAs are furthest behind on poverty and electricity, and how sure can we be?*

A ranking is easy to produce and easy to get wrong. Some LGAs have only 120 households in the survey. Your job is to give an answer the minister can rely on, including where the data cannot support one.

## The data

| File | Contents |
| --- | --- |
| `data/households.csv` | 1,956 households in 163 enumeration areas, one row each |
| `data/codebook.csv` | What each column means |
| `data/lga_boundaries.geojson` | Boundaries of the 8 LGAs, simplified |

Household numbers here do not match those in Project 3, so the two sets of files cannot be linked.

## What you need

Everything is free and works on Mac, Windows and Linux.

1. **Quarto**, which turns a notebook into a dashboard: [quarto.org/docs/get-started](https://quarto.org/docs/get-started/)
2. **Python or R**, with Jupyter
   - **Python:** `pip install -r requirements.txt`
   - **R:** `install.packages(c("survey", "sf", "ggplot2", "knitr", "rmarkdown", "IRkernel"))`, then `IRkernel::installspec()`

## Your tasks

**Part 1: the estimates** (`notebooks/1_estimates_python.ipynb` or `1_estimates_R.ipynb`)

1. Estimate electricity access for urban and rural **households**.
2. Estimate poverty for **people**: national, urban, rural and each LGA. The poverty line is GMD 39,680 per person per year.
3. Fix the confidence intervals so that none goes below 0 or above 100%.
4. Label each estimate `Reliable`, `Use with care` or `Unreliable`.
5. Save all 22 rows in `outputs/results.csv`.

Check yourself: national poverty should be **50.0%**, with a 95% interval of 46.3 to 53.7.

**Part 2: the dashboard** (`notebooks/2_dashboard_python.ipynb` or `2_dashboard_R.qmd`)

6. **Task A:** a ranked chart of poverty by LGA, with intervals and reliability.
7. **Task B:** a map of poverty that shows clearly which figures are unreliable.
8. **Task C:** your findings, in three or four sentences for a minister.

## Building and publishing the dashboard

1. Open a terminal in the project folder and run one of these. The dashboard appears beside the notebook, as an `.html` file you can open in a browser.
   - `quarto render notebooks/2_dashboard_python.ipynb --execute`
   - `quarto render notebooks/2_dashboard_R.qmd`
2. Copy that `.html` file into the `docs` folder and rename it `index.html`.
3. Upload your project to your own **public** GitHub repository.
4. In the repository, open **Settings → Pages**. Under "Branch", choose `main` and `/docs`, then click **Save**.
5. After a few minutes, your dashboard has its own web address. Put it on your CV.

## What to hand in

- [ ] Your two notebooks, which run from top to bottom without errors (the R dashboard is a `.qmd` file)
- [ ] `outputs/results.csv`, with 22 rows
- [ ] The link to your dashboard, or `docs/index.html`
- [ ] One page on which differences between LGAs are large enough to report

## How it is marked

| Criterion | Marks |
| --- | --- |
| Correct results | 30 |
| Data quality: honest treatment of uncertainty | 20 |
| Reproducibility | 20 |
| Communication | 20 |
| Your own question | 10 |

## Before you publish your copy

- Rewrite this README in your own words: question, data, method, findings and limits.
- Keep "Synthetic training data, not official statistics" at the top of the dashboard.
- Say where you used AI tools, and be ready to explain every line of code.

## Licence

© 2026 Lamin L. Dibba, Data Lab Global. Free to use and adapt with credit, but not for commercial purposes, under [CC BY-NC 4.0](LICENSE.md). Keep the licence file and the credit in your copy. The work you add is your own. Boundaries: Gambia Bureau of Statistics, 2024, simplified, not covered by this licence.

Questions: [datalabglobal2023@gmail.com](mailto:datalabglobal2023@gmail.com)

> 🚧 **Status: work in progress.** This project is in its final review and not yet 100% complete; some slides, numbers and wording may still change.

# Teddy World: where sales leak, and how to grow them

A sales performance review of an online teddy bear shop, from raw data to a recommendation deck.
Three years of e-commerce data (19 Mar 2012 – 19 Mar 2015) are cleaned and analysed in a Python notebook. The results are exported to Excel, charted there, and presented in a 42-slide PowerPoint deck with five suggestions.

> **Start here:** if you only have five minutes, open the presentation (`Presentation_Teddy_Bear.pptx`). To see how a number was calculated, follow the [number trail](#how-to-trace-a-number) below.

---

## The business question

Teddy World sells four teddy bears through its own website, and most visitors arrive through paid search ads. Sales grew every year, so the question is not *whether* the shop works but:

- **Where does the shop lose sales?** On which pages, devices and channels do visitors drop out?
- **Who comes back?** Do customers buy a second time?
- **What should change first?** Five suggestions, ordered by expected impact and effort.

---

## Project files and how they connect

```
 Raw data (6 CSV files)
        │
        ▼
 Teddy_Bear.ipynb ──── clean, check, analyse (sections 0–8)
        │
        │ section 9 writes
        ▼
 Report_Tables.xlsx ── one sheet per result table (numbers only, generated)
        │
        │ live formulas ='[Report_Tables.xlsx]sheet'!cell
        ▼
 Report_Charts.xlsx ── one sheet per slide (S04 = slide 4 …), native Excel charts
        │
        │ copy → Paste Special → Paste link
        ▼
 Presentation_Teddy_Bear.pptx ── the story: introduction, findings, suggestions
```

| File | Role | Edit it? |
|---|---|---|
| `Teddy_Bear.ipynb` | **Single source of truth.** All cleaning, checks and calculations. | Yes, this is where numbers change |
| `Report_Tables.xlsx` | Generated output of notebook section 9. | No, it is overwritten on every run |
| `Report_Charts.xlsx` | Charts for the deck. Each sheet reads Report_Tables through formulas; no typed values. `Chart_Index` lists every sheet and its slide. | Only chart styling |
| `Presentation_Teddy_Bear.pptx` | The final report for the audience. Speaker notes list the source of every number. | Yes, wording and layout |

**Rule of the pipeline:** a number is calculated once, in the notebook, and only passed on after that. If a slide number is wrong, fix it in the notebook, re-run, and let it flow through.

---

## The data

Six tables, all money in USD. This is the Teddy World training dataset, so the search engines (`gsearch`, `bsearch`) and the social network (`socialbook`) have made-up names.

| Table | Rows | One row per |
|---|---|---|
| `website_sessions` | 472,871 | Website visit: date, traffic source, campaign, device, new or returning |
| `website_pageviews` | 1,188,124 | Page viewed in a visit |
| `orders` | 32,313 | Order |
| `order_items` | 40,025 | Item in an order (main bear or cross-sell add-on) |
| `order_item_refunds` | 1,731 | Refunded item |
| `products` | 4 | Bear, with launch date |

**Not in the data**, and therefore not in any conclusion:
- **Marketing spend:** every profit figure is *before ad costs*.
- **What went into the cart:** page views show which bear was viewed, not which one was added.
- **Customer details:** no age, location, gift occasion or e-mail.
- **Reasons:** we see *where* visitors leave, not *why*.

---

## Notebook structure (`Teddy_Bear.ipynb`)

| Section | What it does | Feeds slides |
|---|---|---|
| 0 | Mount Google Drive, import libraries | – |
| 1A | Data dictionary and ETL: profile, clean and validate the six tables, check that they fit together | Intro (data) |
| 1B | Timeline: when each bear, page, campaign and cross-sell started or ended | Overview (timeline) |
| 3 | Product journey Sankey: first order → second order | Findings A |
| 5 | Cohort analysis: return rate by first-purchase month | Findings A |
| 6 | Marketing Sankeys and landing pages (17 Aug – 27 Dec 2014) | Findings B |
| 6B | Pareto: profit by bear, revenue by traffic source | Findings C |
| 7 | Funnels: holiday 2014, Mr. Fuzzy only, by device, Black Friday vs October, 2012 vs 2014 | Findings D |
| 8 | KPIs, product profit, channels, devices, cross-sell, paid search, revenue by product | Overview, Findings E |
| 9 | Export every result table to `Report_Tables.xlsx`, then check that all sheets needed by Report_Charts exist | – |

---

## How to reproduce

1. **Environment:** Google Colab (Python 3) with `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly` and `openpyxl`.
2. **Data:** put the six CSV files in one Google Drive folder and set `DATA_DIR` in section 1A.1 to that folder. Clean copies are saved to `DATA_DIR/clean`.
3. **Run all cells, top to bottom.** Section 9 writes `Report_Tables.xlsx` to the same folder. Its last cell stops with an error if a sheet that the charts need is missing.
4. **Refresh the charts:** keep `Report_Charts.xlsx` in the same folder as `Report_Tables.xlsx`, open it, and click *Enable Content / Update* (or *Data → Edit Links → Update Values*).
5. **Refresh the deck:** right-click a linked chart in PowerPoint → *Update Link*. KPI tiles and tables that are typed into the slides must be updated by hand, using the speaker notes.

> Sheet names and column order in `Report_Tables.xlsx` must not change, or the links in `Report_Charts.xlsx` break.

---

## How to trace a number

Every content slide names its source in the footer, and its speaker notes list the exact sheet and calculation.

**Example:** "Only 43% of Mr. Fuzzy viewers add it to the cart"
→ slide footer: `7_Funnel_Fuzzy_Only`
→ `Report_Charts.xlsx`, sheet `S18_Fuzzy_vs_Shop`
→ `Report_Tables.xlsx`, sheet `7_Funnel_Fuzzy_Only`
→ notebook section 7.3: 8,107 cart sessions ÷ 18,960 Mr. Fuzzy page sessions = 42.8%

---

## Conventions to know before reading the results

- **Time frames differ on purpose.** Each comparison uses a period when all its options were live:

  | Analysis | Period |
  |---|---|
  | Overview, cohorts, devices, paid search | Full period, 19 Mar 2012 – 19 Mar 2015 |
  | Marketing sources and landing pages | 17 Aug – 27 Dec 2014 (all four sources live) |
  | Pareto by product | Mar 2014 – Mar 2015 (all four bears on sale) |
  | Funnels | Holiday season 1 Nov – 30 Dec 2014, compared with the same dates in 2012 |

- **Years run March–February**, because the data starts and ends on 19 March. Calendar years would leave 2012 and 2015 incomplete.
- **Percent units:** columns ending in `_pct` store 57.8 for 57.8%. Report_Tables rounds every value to 2 decimals, so small rates (e.g. cohort return ≈ 0.01) must be recalculated from the counts.
- **Sessions vs users:** funnels count sessions (visits) unless a column says users.
- **Cross-sell** = an order with a second item (`is_primary_item = 0`). The start date (25 Sep 2013) is inferred from the first two-item order.

---

## Results in one minute

- The shop grew from 3,474 orders (Mar 2012 – Feb 2013) to 19,023 (Mar 2014 – Feb 2015), reaching **$1.94M revenue** and **58% net margin** before ad costs over three years.
- **Mobile** brings 31% of visits but 14% of revenue; it converts 3.1% of visits, against 8.5% on desktop.
- **Mr. Fuzzy's product page** loses most visitors before the cart (43% add it, against 54% for the other bears).
- **98% of customers buy only once**, and this hasn't improved since 2012.

**Five suggestions** (details and assumptions in the deck):
1. Rebuild the mobile shopping journey
2. Spend ad money on the visits and pages that sell
3. Fix the Mr. Fuzzy page and landing pages before the next holiday season
4. Win the second purchase
5. Grow the basket and cut refunds

Impact estimates in the deck are scenarios ("if mobile converted at 5%…"), not forecasts. Every change should be A/B tested first.

---

## Known limitations

- No ad costs, so channels are judged by revenue per visit, not profit.
- The data ends on 19 Mar 2015: recent customers had little time to return, and March 2015 is a partial month.
- This is a training dataset. Some patterns, such as perfectly clean click paths, would be unusual in real web data.

---

*Author: Thi An Nguyen Phan · Tools: Python (Google Colab), Excel, PowerPoint*

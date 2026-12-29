# GA4 e-commerce funnel analysis

**Vinit Soni** · DuckDB SQL · Python · Power BI · Product analytics

First visits that reached checkout through the full shopping sequence converted at **41.66%**, compared with **62.68%** for returning visits. I investigated how much the recorded journey can tell us about that gap and designed a [guest checkout proposal](Guest_Checkout_PRD.pdf) to test one possible explanation.

[Read the executed notebook](analysis.ipynb) · [View the five-page PRD](Guest_Checkout_PRD.pdf) · [Reproduce the analysis](#reproduce-the-analysis)

## Where do sessions drop off?

![Power BI funnel overview and daily conversion](images/funnel_overview.png)

I grouped 4,295,584 events by visitor and session ID. Within each session, I selected the earliest product view and the first cart addition, checkout and purchase at or after each previous step. Each session counts once per stage, even when a shopper orders twice.

| Stage | Sessions | Share of previous stage |
|---|---:|---:|
| All sessions | 360,129 | — |
| Product view | 77,020 | 21.39% |
| Add to cart | 15,167 | 19.69% |
| Begin checkout | 5,416 | 35.71% |
| Purchase in sequence | 2,834 | 52.33% |

**The biggest recorded percentage drop was between product view and cart.** Only 19.69% advanced. Before recommending changes to the product page, I checked whether a missing cart event reliably meant someone stopped shopping.

## Why the dashboard shows zero on some days

![Daily purchase sessions compared with ordered completions in November](images/november_audit.png)

From 2–15 November, 588 sessions recorded purchases while none recorded a cart addition. The dashboard requires a cart addition, so it shows zero completed funnels over that period. The audit chart uses UTC event dates. The dashboard groups sessions by their start date.

Across the full period, **4,848 sessions recorded a purchase (1.35%)** and **2,834 completed the ordered funnel (0.79%)**. Of the 2,014 excluded sessions, 2,000 had no recorded cart addition and 14 lacked the required event order. Saved carts, alternative checkout routes and tracking gaps are possible explanations. The next check is to compare recorded transactions with confirmed orders.

## Why investigate checkout?

![Stage conversion by first and returning session](images/visitor_comparison.png)

| Session type | Reached checkout in sequence | Completed funnel | Checkout completion |
|---|---:|---:|---:|
| First | 2,667 | 1,111 | 41.66% |
| Returning | 2,749 | 1,723 | 62.68% |

The **21.02 percentage point gap** at checkout was the largest difference between the two groups across the funnel steps. By comparison, mobile and desktop view-to-cart rates were only 0.32 points apart. Session number identifies a first or repeat visit. It cannot establish account status or prior purchases.

![Power BI segment comparisons across device, medium and visit type](images/customer_segmentation.png)

The medium chart divides funnel completions by sessions with a product view. The table’s overall conversion column divides by all sessions in that medium. For referral traffic, the same 609 completions yield 4.32% and 0.96%, respectively.

## Product decision

First verify whether guests can already order and observe five signed-out shoppers attempting checkout. If people overlook an existing guest option, test making it more visible. If the problem is a late shipping fee or failed sign-in, investigate that instead.

The [product requirements document](Guest_Checkout_PRD.pdf) covers the proposed screen, acceptance criteria, GA4 events and A/B test. The primary outcome is confirmed buyers per assigned visitor, including buyers who skip a tracked step. The three-percentage-point improvement is a sample-sizing assumption. No experiment or rollout has taken place.

## Reproduce the analysis

The notebook includes saved outputs. To rerun it locally, use the [flattened GA4 dataset by D. Gizdevans](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data), derived from the [Google Merchandise Store sample](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset) for 1 November 2020 through 31 January 2021.

1. Download [full_flatten_data.csv](https://huggingface.co/datasets/gizdevans/ga4-bq-flattened-data/resolve/29f8ceef9152ff23b9c5446f40c1fb7c059f34d5/full_flatten_data.csv) and save it as `data/full_flatten_data.csv` inside this project.
2. From the repository root, run `python -m pip install jupyterlab duckdb pandas matplotlib seaborn` and then `python -m jupyter lab`.
3. Open `analysis.ipynb` and run the cells in order. The last checks should show 360,129 sessions, 2,834 ordered completions and zero duplicate session keys.
4. The final cell exports `powerbi_sessions.csv`. The dashboard images are static previews. The raw CSV, generated database and Power BI workbook are outside this repository.

The November chart and the breakdown of excluded purchases come from a separate event audit. The notebook reproduces the session totals and ordered funnel.

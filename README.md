# Marketing Campaign Performance Analysis

**Business question:** Where should the marketing team put its next round of spend?

This Power BI portfolio project compares revenue, spend and return across channels and regions using 1,000 campaign records. It separates the channel that brings in the most revenue from the one that gets the most return per unit of spend.

## KPIs

| KPI | How to read it | Result |
| --- | --- | ---: |
| Total revenue | Sum of recorded campaign revenue | 42.54M |
| Total spend | Sum of recorded campaign spend | 25.69M |
| Average campaign ROI | Mean of individual campaign ROIs; each campaign counts equally | 67.63% |
| Best campaign by average ROI | Channel with the highest mean campaign ROI | Influencer Marketing |
| Return on total spend | (Total revenue − total spend) / total spend; calculated from unrounded values | **65.56%** |

Return on total spend is a separate calculation from the dashboard’s average ROI card. Radio Ads led on return on total spend; Influencer Marketing led on average campaign ROI.

![Marketing KPI cards for revenue, spend, average ROI and top campaign](readme-kpi-cards.png)

## Charts and interpretation

### 1. ROI performance gauge

The gauge displays 67.63%, the mean campaign ROI. It does not show the 65.56% return on total spend.

![ROI performance gauge](readme-roi-gauge.png)

### 2. Revenue by campaign

Search Engine Ads brought in the highest recorded revenue (6.3M). Revenue shows scale, not how efficiently the budget was spent.

![Revenue by campaign](readme-revenue-by-campaign.png)

### 3. ROI by campaign

This visual shows Influencer Marketing at the top under the dashboard’s original ROI ranking. Its axis label says Total_ROI; do not interpret it as the separate return-on-total-spend calculation.

![ROI by campaign](readme-roi-by-campaign.png)

### 4. Spend and ROI by campaign

Compare the spend bars with the average ROI line to spot channels where spend and average return tell different stories.

![Spend and ROI by campaign](readme-spend-and-roi.png)

### 5. Campaigns by type

Digital campaigns made up 65.5% of records and traditional campaigns 34.5%. These are shares of campaign count, not shares of spend.

![Campaigns by type](readme-campaign-type.png)

### 6. Spend and revenue by region

This view compares both amounts by region. Use the underlying totals to calculate regional ROI rather than ranking regions by the combined bar height.

![Spend and revenue by region](readme-regional-spend-revenue.png)

## Dataset and approach

- **Unit of analysis:** One campaign record. Key fields include channel, region, spend and revenue.
- **Tools:** Power BI, DAX, SQL and Excel.
- Compare revenue and spend side by side by channel and region. Calculate ROI both ways using the same filter scope, then check whether the rankings change.

## Business recommendation

Before moving budget, compare Radio Ads and Influencer Marketing within the same regions. Check campaign counts, spread of results and whether one unusually large campaign drives the ranking. If the comparison still holds, test a small budget shift and measure the new return before scaling it.

## Limitations

This analysis describes the recorded campaigns. It does not isolate incremental revenue caused by a channel or predict the return on additional spend. Check for zero-spend campaigns before calculating row-level ROI, and confirm that spend and revenue use consistent units.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)


## Project structure

```text
marketing-campaign-analysis/
├── README.md  # Project documentation and interpretation
├── marketing-campaign-performance.csv  # Dataset
├── marketing-campaign-details.csv  # Dataset
├── image.png  # Full dashboard screenshot
├── readme-kpi-cards.png  # Dashboard detail
├── readme-roi-gauge.png  # Dashboard detail
├── readme-revenue-by-campaign.png  # Dashboard detail
├── readme-roi-by-campaign.png  # Dashboard detail
├── readme-spend-and-roi.png  # Dashboard detail
├── readme-campaign-type.png  # Dashboard detail
└── readme-regional-spend-revenue.png  # Dashboard detail
```

**Files:** [marketing-campaign-performance.csv](marketing-campaign-performance.csv) · [marketing-campaign-details.csv](marketing-campaign-details.csv).

The performance CSV contains 1,000 campaign records; the details CSV has eight campaign-level reference rows. Match on `CampaignName` when you need the channel type. Calculate portfolio ROI from the performance table rather than averaging the summary file’s ROI values.

## Full dashboard

![Full marketing Power BI dashboard](image.png)

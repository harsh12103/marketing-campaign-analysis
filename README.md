# Marketing Campaign Performance Analysis

**Business question:** Where should the marketing team put its next round of spend?

This Power BI portfolio project compares revenue, spend and return across channels and regions using 1,000 campaign records. It separates the channel that brings in the most revenue from the one that gets the most return per unit of spend.

## Dashboard preview

![Power BI marketing campaign dashboard showing spend, revenue and campaign performance](image.png)

> The screenshot shows the original 67.63% ROI gauge. That figure is the average of campaign-level ROIs, not the return on total spend. The two measures are defined below.

## Dataset and approach

- **Unit of analysis:** One campaign record. Key fields include channel, region, spend and revenue.
- **Tools:** Power BI, DAX, SQL and Excel.
- Compare revenue and spend side by side by channel and region. Calculate ROI both ways using the same filter scope, then check whether the rankings change.

## KPIs and findings

| Metric | Calculation | Result |
| --- | --- | ---: |
| Total revenue | Sum of campaign revenue | 42.54M |
| Total spend | Sum of campaign spend | 25.69M |
| Return on total spend | (Total revenue − total spend) / total spend | **65.56%** |
| Mean campaign ROI | Average of individual campaign ROIs | **67.63%** |

The revenue and spend figures above are rounded. Compute ROI from the underlying amounts, not the displayed totals.

- **Search Engine Ads generated the most revenue.** Revenue measures scale, not efficiency.
- **Radio Ads led on return on total spend.** This measure gives larger campaigns more weight and is the starting point for a budget decision.
- **Influencer Marketing led on mean campaign ROI.** Each campaign counts equally in this measure, regardless of its budget. Changing the calculation changes the channel ranking.

## Business recommendation

Before moving budget, compare Radio Ads and Influencer Marketing within the same regions. Check campaign counts, spread of results and whether one unusually large campaign drives the ranking. If the comparison still holds, test a small budget shift and measure the new return before scaling it.

## Limitations

This analysis describes the recorded campaigns. It does not isolate incremental revenue caused by a channel or predict the return on additional spend. Check for zero-spend campaigns before calculating row-level ROI, and confirm that spend and revenue use consistent units.

## How to review

Start with the dashboard preview, then compare the two ROI definitions against the channel finding. This repository currently includes the README and dashboard screenshot.

**Harsh Kumar** · [Portfolio](https://harsh12103.github.io/) · [GitHub](https://github.com/harsh12103)

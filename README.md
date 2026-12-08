# Supplement Consumer Intelligence

DEPI · Data Analyst Track · Final project · December 2026

A Power BI solution that compares **consumer interest** with **actual sales** for supplement categories in the Egyptian market, so a Marketing / Commercial Manager can see where the biggest opportunities are.

**Team:** Mohamed Anwr · Ahmed Nasr · Youssef Mohamed · Mehad Elbahy

## Key question
Where is the gap between consumer interest and revenue, and which categories are real opportunities?

## Headline results
- Revenue 20.78M EGP, about 12K orders, 27K units
- Protein = 53.2% of revenue but 19.5% of interest (already covered)
- 4 high-opportunity categories (gap of 5+ points): Herbal +11.0, Probiotic +9.7, Omega-3 +8.4, Vitamin +8.3

## Dashboard pages
Overview · Insights · Sales · Opportunities (Year, Region and Category slicers are synchronized)

## Repository structure
| Path | Content |
|---|---|
| powerbi/Supplement_Consumer_Intelligence_Final_1.pbix | The Power BI report (model, DAX, dashboards) |
| powerbi/dax_queries/ | DAX validation queries saved from the report |
| powerbi/measures/ | Extra measure definitions |
| assets/ | Data model diagram and navigation icons |
| docs/ | Final presentation (.pptx), project description and project documentation |

## How to open
1. Open the .pbix file with Power BI Desktop.
2. In Desktop, use Ctrl + Click on a navigator button to change pages (a normal click works after publishing).
3. Use the Year, Region and Category slicers to filter every page.

## Data
Synthetic (simulated) dataset for the Egyptian supplement market, January 2024 to December 2025, approved by the instructors. Nine linked tables: dim_category, dim_product, dim_region, dim_customer, dim_date, Month_Table, fact_sales, fact_reviews, fact_consumer_interest.

## Tip: export the model as text
In Power BI Desktop: File > Save as > Power BI Project (.pbip). This saves every measure and query as readable text files you can commit to GitHub.

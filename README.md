# Healthcare Staffing Sales Strategy | Python Case Study

**Certified nursing assistants (CNAs) accounted for about 55% of staffing hours in the notebook’s average facility-day staffing mix.** This Q1 2024 case study uses nursing home staffing records to explore where a staffing marketplace could focus provider recruitment and how a sales team could qualify facilities for outreach.

[Read the original report](Data%20Analysis%20Report.pdf) · [Open the Python notebook](pbj_data.ipynb) · [Browse all 14 charts](graphs/)

## Findings and sales implications

| Finding | Sales or recruiting implication |
| --- | --- |
| **CNAs were the largest role by average share of reported hours.** The notebook averages each facility-day’s share across the staffing roles shown. | Start market research with CNA supply. Validate available shifts, fill rates, and facility interest before expanding recruiting. |
| **The weekday chart shows lower average reported hours on Saturday and Sunday.** Its unit is the average across the notebook’s plotted records. | Use day of week as a discovery question. Check facility-level weekend coverage and open shifts before treating the pattern as a staffing gap. |
| **Staffing hours are higher at many facility-days with larger resident counts.** The scatterplot shows recorded RN, LPN, and CNA hours. | Compare facilities of similar size and use role-specific hours per resident-day as a starting point for account qualification. |

![Average facility-day staffing mix by role](graphs/Chart4.1.png)

### Staffing hours by day of week

The chart shows lower average reported hours on weekends. Use it to identify which days to investigate for coverage or open shifts.

![Average reported staffing hours by day of week](graphs/Chart2.2.png)

### Staffing hours and resident census

The scatterplot shows how reported RN, LPN, and CNA hours vary with the number of residents present. Facilities of similar size provide a starting point for comparison.

![Reported staffing hours and resident census by role](graphs/Chart3.png)

### Employee and contractor staffing

The notebook compares mean employee and contractor hours in two-week periods. The original chart title says “total,” while the code takes the mean within each period.

![Average employee and contractor hours in two-week periods](graphs/Chart5.1.png)

## How I checked the findings

I checked the charts against the pandas aggregations in the notebook. The role-mix cell calculates the share of eight role totals per facility-day, then averages those percentages. The weekday cell takes a mean across melted staffing-hour rows, including totals and their employee and contractor components. The weekend pattern applies to that plotted measure. Recalculate a facility-day total before quoting weekend coverage or comparing facilities. The contractor comparison uses a two-week mean. The source CSVs and intermediate extract are needed for an independent rerun.

## What action this supports

Start discovery with CNA recruiting and ask facilities about weekend open shifts, fill rates, and contractor usage. Compare similar facilities using role-specific hours per resident-day, and qualify accounts using confirmed coverage needs.

## What to validate before targeting accounts

The original geographic charts need a corrected aggregation before they can support a state or city ranking. The notebook’s source for those charts sums total hours alongside employee and contractor components, which can count the same hours twice. The chart labeled as a state ranking also selects provider rows instead of aggregating state totals. Recalculate using one total per role per facility-day and use the CMS facility identifier for provider counts. For a city ranking, group by city and state.

The resident census measures residents present. A bed occupancy rate would also require capacity. Reported hours show staffing delivered, while open shifts and fill rates would help establish unmet demand. Review the grain of ownership records before joining them to staffing data because multiple owner records can repeat facility-day rows.

## Original charts

| Topic | Charts |
| --- | --- |
| Geography | [Provider distribution](graphs/chart1.1.png) · [Facility ranking](graphs/Chart1.2.png) · [View labeled as state ranking](graphs/Chart1.3.png) · [Average resident census by state](graphs/Chart1.4.png) |
| Timing and resident census | [Resident census over time](graphs/Chart2.1.png) · [Staffing hours by weekday](graphs/Chart2.2.png) · [Resident census vs. staffing hours](graphs/Chart3.png) |
| Role mix | [Average staffing composition](graphs/Chart4.1.png) · [Composition by management structure](graphs/Chart4.2.png) |
| Staffing patterns and ownership | [Hours per resident over time](graphs/Chart5.0.png) · [Employee vs. contractor hours](graphs/Chart5.1.png) · [Employee and contractor correlation](graphs/Chart5.2.png) · [Ownership tenure and variability](graphs/Chart5.3.png) · [Staffing by ownership and management](graphs/Chart5.4.png) |

## Data and project files

- Primary input was the Centers for Medicare & Medicaid Services (CMS) Payroll-Based Journal daily nurse staffing data for **Q1 2024**. The exploratory ownership comparisons used the **September 2024** CMS ownership and provider files. [CMS nursing home datasets](https://data.cms.gov/provider-data/search?theme=Nursing%20homes%20including%20rehab%20services)
- The raw CSVs are external inputs, and the original notebook uses local paths. The [Colab PDF export](pbj_data_updated.ipynb%20-%20Colab.pdf) provides a view of the analysis without running it.
- [Part 2 SQL](Part_2_SQL%20.sql) is a separate sales query exercise using sales, customer, and product tables.

**Abdulmajeed Abdulraheem**

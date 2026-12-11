# IT Support Tickets Analysis

An end-to-end data analysis project in Microsoft Excel that explores 97,498 IT support tickets (2016–2020) handled by 50 IT agents. It looks at where demand comes from, how fast tickets are resolved, how satisfied employees are, and which agents and categories need support.

![Excel dashboard](images/dashboard.png)

## Project Goals

- Evaluate individual IT agent performance
- Analyse ticket resolution time and efficiency
- Measure employee satisfaction with IT support
- Identify high-performing and underperforming agents
- Recommend staffing, training and process improvements

## Key Findings

| Area | Finding |
|---|---|
| Demand | Yearly tickets grew from 13,051 (2016) to 29,088 (2020), an increase of about 123% |
| Categories | System (40.00%) and Login Access (29.94%) make up nearly 70% of all tickets |
| Issue type | IT Requests are 75.10% of tickets and IT Errors 24.90%, roughly 3 to 1 |
| Resolution time | Overall average of 4.55 days, steady between 4.52 and 4.59 days every year |
| Satisfaction | Average of 4.10 / 5, rising from 3.98 (2016) to 4.16 (2020) |
| Slowest categories | Hardware averages 7.63 days and System 6.62 days; Login Access takes only 0.31 days |
| Agents | 15 of 50 agents combine below-average satisfaction with above-average resolution time |

## Dataset

| Sheet | Description |
|---|---|
| Tickets | 97,498 ticket records: ticket ID, date, agent ID, request category, issue type, severity, priority, resolution time (days) and satisfaction rating |
| IT Agents | 50 agents with their ID, name and personal details |

Period covered: 2016 to 2020.

## Data Preparation

- Checked the data for missing values
- Corrected inconsistent spellings in the Severity and Priority columns (for example "Mayor" to "Major")
- Added helper columns such as agent name, severity number, and agent age and age group using lookups and date formulas
- Saved the prepared data in a separate **Cleaned Data** sheet so the raw data stays untouched

## Methodology

1. Import the raw ticket and agent data
2. Clean and validate the data
3. Prepare it with formulas and lookups (VLOOKUP, date and text functions)
4. Analyse it with PivotTables
5. Visualise it with PivotCharts and an interactive dashboard with slicers

## Excel Features Used

PivotTables, PivotCharts, slicers, VLOOKUP, date and text functions, conditional logic and dashboard design.

## Interactive Dashboard

The dashboard shows total tickets, average resolution time, average satisfaction and number of agents, along with charts for yearly volume, category mix, satisfaction trend and resolution time. Slicers filter every chart by **Year, Priority, Issue Type, Request Category and Severity**.

## Recommendations

1. **Faster resolution:** Strengthen troubleshooting guides and escalation paths for Hardware and System tickets. Target: reduce their resolution time by 10% within 6 months.
2. **Agent coaching:** Provide targeted coaching on troubleshooting and customer communication. Target: raise the satisfaction of the five lowest-scoring agents by 0.20 points within 3 months.
3. **Smarter resources:** Pilot automation for one high-volume workflow. Target: reduce its handling time by 10% within 90 days, subject to pilot results.

## Repository Structure

> Adjust the names below to match your repository.

```
├── README.md
├── data/
│   └── Template_IT_Tickets.xlsx
├── docs/
│   └── Doc_Template_IT_Tickets.docx
├── presentation/
│   └── IT_Support_Tickets_Presentation.pptx
└── images/
    └── dashboard.png
```

## How to Use

1. Download the Excel workbook from the `data` folder.
2. Open it in Microsoft Excel and go to the **Dashboard** sheet.
3. Use the slicers to filter the charts.
4. See the analysis sheets for the answer to each question, and the presentation for the full story.

## Notes

- Satisfaction is ticket-level feedback about the support experience, not a measure of employee job satisfaction.
- Agent metrics are signals for review, not proof of poor performance, because case complexity and case mix may differ.

## Author

**Sneha Rathod**

[LinkedIn profile link]

Website User Acquisition Performance – Q1 2024

An analysis of Google Analytics user acquisition data for the first quarter of 2024, built with Excel and Power BI. This was a Group  project.

Business Questions
1. Top 3 Channels with the highest number of users in the first quarter?
2. Top 3 channels with New Users in the first quarter?
3. 3 channels with the fewest sessions in the first quarter?
4. % increase or decrease in sessions per month?
5. % increase or decrease in Users and New Users per month?

Tools Used
- Excel / Power Query: data cleaning and combining files
- Power BI:  interactive dashboard and % change measures
- PowerPoint: presentation of findings

Dashboard
[Dashboard overview] (images/dashboard-overview.png)

Key Findings
- Most users: Direct (1,742), Social (1,373), and Organic Search (823).
- Most new users: Direct (1,611), Social (1,316), and Other Advertising (705).
- Fewest sessions: Email (56), Paid Search (94) and Referral (171).
- Sessions: up 115.6% from January to February (1,592 to 3,433), then down 7.9% in March (3,163).
- Users: up 147.7% in February, then down 26.1% in March.
- New users: up 160.9% in February, then down 33.0% in March.
- About 88% of users were new visitors, with an average of 1.6 sessions per user.

Recommendations
- Prioritise Direct and Social, which drove the most users and new users.
- Investigate what caused the February uplift so it can be repeated.
- Improve targeting, content and frequency for Email, Paid Search and Referral.
- Monitor month-on-month changes so drops are caught early.

Data Cleaning
- Source: three monthly Google Analytics channel exports (January, February, March 2024).
- Combined the channel tables into one dataset, with a Source Name column identifying each month.
- Removed grand-total rows, blank rows, and a stray value so totals would not double-count.
- Checked that channel rows add up to the Google Analytics monthly totals (Users 953 / 2,361 / 1,745; Sessions 1,592 / 3,433 / 3,163).

My Contribution
I was responsible for:
- Data cleaning: combining the three-monthly exports and validating the totals.
- Dashboard design: building the Power BI dashboard, including the KPI cards, channel charts, % change measures, and the month and channel filters.

Repository Contents
- `data/raw/` – original Google Analytics monthly exports
- `data/cleaned/` – combined, cleaned dataset (`q1_2024_user_acquisition.xlsx`)
- `dashboard/` – Power BI file (`q1_2024_dashboard.pbix`)
- `presentation/` – full presentation (`q1_2024_presentation.pdf`)
- `images/` – dashboard screenshot

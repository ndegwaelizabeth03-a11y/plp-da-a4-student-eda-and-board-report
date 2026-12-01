# Assignment 4: Student Performance EDA and Duka Board Visual Report

Both datasets are simulated for coursework.

## The two engagements
1. **County education office** (`student_eda.ipynb`): which learners are most at risk, and what is associated with better results.
2. **Duka Electronics board** (`board_report.ipynb`): a one-page visual report on January to June 2026, with a dashboard (`dashboard.md`).

## How to run
Use Python 3.10 or later, from the repository folder:

```bash
pip install -r requirements.txt jupyter
python generate_data.py
jupyter notebook
```

Open each notebook, then choose **Restart Kernel and Run All**.

## Five key EDA insights
1. 99 of 1,200 learners (8.3%) are At Risk (average below 60); 94 of them attend public schools.
2. Of the 59 learners with attendance of 70% or less and study hours in the lowest quarter, 59% are At Risk. They are 35% of all At Risk learners.
3. Study hours are strongly associated with average score (r = 0.70; about 2.1 points per hour; R² = 0.50). Attendance is moderately associated (r = 0.36).
4. Private-school learners average 5.5 points more, and the gap persists across attendance bands and study-hour quartiles.
5. County and gender differences are small. Nairobi has the highest At Risk share (9.2%), only just above Mombasa (9.0%).

These are associations, not proof of cause.

## One-page board report
![Duka Electronics board report](reports/duka_board_report.png)

## Board Summary
Duka Electronics sold KSh 71.8 million between January and June 2026. Sales from April to June were about the same as from January to March, so growth has stalled. June was the weakest month, 19% below April, our best.

Two products carry the business: laptops and tablets earned 85% of sales. Nairobi earned 36%, more than any other branch. Shops remain important, with 57% of sales made in person.

The branch picture is mixed. Mombasa fell 25% and Nakuru 27%, while Eldoret, Kisumu and Nairobi grew. We do not yet know why.

We recommend three actions for July to December. First, keep laptops and tablets available, especially in Nairobi. Second, ask the Mombasa and Nakuru managers to explain the fall and agree recovery plans next month. Third, review sales monthly by product and branch.

These figures show money from sales, not profit or costs. Six months cannot show yearly patterns.

## Hi, I'm Md. Nayem Shakh

I work on healthcare data operations and analysis, mostly in PostgreSQL and Python, with regex for the messy text parts.

I spent 2 years at Augmedix (now Commure) working with U.S. clinicians on their visit documentation, in Epic, Cerner and NextGen. That's where I got interested in the data side: what ends up in the record, what gets billed, and where it goes wrong. Now I'm building toward data operations and healthcare data analyst roles, with a growing focus on claims and revenue cycle data.

**Tools:** PostgreSQL, SQL, DBeaver, Python, pandas, matplotlib, Jupyter, Regex, Excel, Retool

---

### Projects

**[Medicare Claims Analysis in PostgreSQL](https://github.com/Nayem-Shakh/Medicare-Claims-SQL-Analysis)**
CMS synthetic Medicare claims (116K beneficiaries, 857K claims) loaded into a keyed PostgreSQL schema, with 24 SQL queries on cost, chronic conditions, readmissions and data quality. A few results: diabetic beneficiaries cost 4.6x more than non-diabetics, 11% of people account for about 60% of spending, and 10.1% of admissions are followed by another within 30 days.
`PostgreSQL` `DBeaver` `CTEs` `EXISTS` `window functions` `matplotlib`

**[Hospital Management System: SQL Data Analysis](https://github.com/Nayem-Shakh/Hospital-Management-System-SQL-Data-Analysis)**
Patients, doctors, appointments, treatments and billing. Questions from finance, HR, marketing and operations, answered in SQL. The main lesson for me: a query can run fine and still be wrong if the join goes through the wrong path.
`PostgreSQL` `joins` `CTEs` `window functions`

**[Healthcare Provider Data Pipeline: Python + Regex](https://github.com/Nayem-Shakh/Python-Regex-HealthcareData-Cleaning)**
Turns unstructured provider directory text into a clean table. The tricky part was pulling website domains without also matching email addresses, which needed lookarounds.
`Python` `Regex` `pandas` `ETL`

**[Healthcare Operations Analysis: Python](https://github.com/Nayem-Shakh/Healthcare-Operations-Analysis-Python)**
Admission types, length of stay, billing patterns and condition-level comparisons in pandas, written up as observations and hypotheses rather than conclusions.
`Python` `pandas` `matplotlib`

**[NYC Citi Bike: SQL Analysis](https://github.com/Nayem-Shakh/NYC-Citi-Bike-SQL-Analysis)**
Rider behavior and station activity across a relational dataset. Uses `LAG()` for time between rides, and joins the stations table twice for start and end stations.
`PostgreSQL` `LAG()` `date/time analysis`

**[LeetCode & HackerRank Vault](https://github.com/Nayem-Shakh/LeetCode-and-HackerRank-Vault)**
My solutions to 270+ SQL and Python problems.

---

### Practice and certifications

- HackerRank: SQL Rank #1, SQL Basic, Intermediate and Advanced certificates ([Basic](https://www.hackerrank.com/certificates/iframe/1eaa1e12aa30), [Intermediate](https://www.hackerrank.com/certificates/iframe/91167c136d6b), [Advanced](https://www.hackerrank.com/certificates/iframe/79961a3157bb))
- 158+ SQL and 115+ Python problems solved across [HackerRank](https://www.hackerrank.com/profile/mohammadnayempe1) and [LeetCode](https://leetcode.com/u/Md_Nayem_Shakh/)

### How I work

Before writing a query I try to pin down what one row of the result should mean. The mistakes I watch for most are joins that quietly multiply rows and NULLs handled the wrong way, so I check row counts at each step and compare results against a second calculation when I can.

### Learning now

Revenue cycle basics, claims, CPT and ICD-10 coding, billing anomalies, and PostgreSQL performance (`EXPLAIN ANALYZE`, indexing).

### Looking for

Data operations analyst, healthcare data analyst, SQL analyst or data quality analyst roles.

[HackerRank](https://www.hackerrank.com/profile/mohammadnayempe1) · [LeetCode](https://leetcode.com/u/Md_Nayem_Shakh/)

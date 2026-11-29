# Overview

Welcome to my analysis of the data job market in Germany. I built this project to learn which skills to look out for when one is targetting a data role in Germany. It looks at the skills employers request most, how that demand changes over the year, and what those skills pay.

The data comes from Luke Barousse's Python Course. It holds job titles, salaries, locations, and skills for 2023. I used Python to answer four questions.

# The Questions

1. What skills are most in demand for the top 3 data roles in Germany?
2. How is demand for these skills trending for Data Analysts?
3. How well do these roles and skills pay?
4. Which skills are both in demand and well paid, so they are the best to learn?

# Tools I Used
Python, pandas, matplotlib, seaborn, Jupyter Notebook, VS Code, and Git.

# Breakdown
## 1. Most Demanded Skills for the Top 3 Data Roles in Germany
I picked the three most posted data roles in Germany and ranked the top five skills for each. This shows which skills to learn first for anyone targeting data roles.

View my notebook with detailed steps here : [Skills_Demand.ipynb](3_Project_Python/3.2_Skills_Demand.ipynb)


# Visual Data

```python

df_skills_count = df_skills.groupby(['job_skills', 'job_title_short']).size()
df_skills_count = df_skills_count.reset_index(name='skill_count')
df_skills_count = df_skills_count.sort_values(by='skill_count', ascending=False)
df_skills_count

job_titles = df_skills_count['job_title_short'].unique().tolist()

job_titles = sorted(job_titles[:3])
job_titles

fig, ax = plt.subplots(len(job_titles), 1)

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head(5)
    df_plot.plot(kind='barh', x='job_skills', y='skill_percent', ax=ax[i], title=job_title)
    ax[i].invert_yaxis()
    ax[i].set_ylabel('')
    ax[i].legend().set_visible(False)

fig.suptitle('Likely Skills Requested in Germany Data Science Job Postings', fontsize=15)
fig.tight_layout(h_pad=0.5)
plt.show()

```

# Results
![Top Demanded Skills](3_Project_Python/Images/Skill_Demand_Top_3.png)
* Bar graph showing counts of job postings in Germany for the year 2023*

# Insights
SQL and Python lead in all three roles. If you learn only two skills, pick these.

• ***Data Analysts***  ask for SQL most, in about 2,950 postings. Python follows with about 2,300. Tableau, Excel, and Power BI sit close together near 1,300.

• ***Data Engineers*** want Python and SQL first. Cloud tools come next, led by Azure and AWS. Spark follows.

• ***Data Scientists*** rely on Python most, with over 4,100 postings. SQL and R come next.

My takeaway: start with SQL and Python. Add Tableau or Power BI for analyst roles. Add a cloud platform for engineering roles.

# Breakdown
## 2. Trending Skills for Data Analyst Jobs in Germany

# Visualization

```python
from matplotlib.ticker import PercentFormatter

df_plot = df_DA_Germ_percent.iloc[:, :5]

sns.set_theme(style='ticks')
sns.lineplot(data=df_plot, dashes=False, palette='tab10')
sns.despine()

plt.title('Top Trending Skills for Data Analysts in Germany')
plt.ylabel('Likelihood in Job Posting')
plt.xlabel('2023')
plt.legend().remove()

# label positions, spread apart when values are close
last = df_plot.iloc[-1].sort_values()
min_gap = 1.5
y_pos = {}
prev = None
for skill, val in last.items():
    y = val if prev is None or val - prev >= min_gap else prev + min_gap
    y_pos[skill] = y
    prev = y

for skill, y in y_pos.items():
    plt.text(11.2, y, skill, va='center')

ax = plt.gca()
ax.yaxis.set_major_formatter(PercentFormatter(xmax=100, decimals=0))

plt.xlim(-0.5, 12.5)
plt.tight_layout()
plt.show() 
```

# Result
![Trending Skills](3_Project_Python/Images/skills_trending.png)
*Linechart showing trending skills Data Analysts in Germany* 


# Insights:

**SQL** leads all year. It appears in 37% to 48% of Data Analyst postings in Germany. It peaks in April near 48% and ends December near 37%.

- **Python*** holds second place. It stays between 30% and 38%, with a peak in July.
- **Excel, Tableau, and Power BI** sit close together. Each appears in 15% to 23% of postings.
- Excel ends the year strongest of the three, near 20%.
- **SQL and Python** both dip in the second half of the year. Demand stays high.

My takeaway: learn SQL first. Add Python next. Then pick one of Tableau, Power BI, or Excel.

Note: the data covers 2023 only. The chart shows the share of postings, not the raw count.

# Breakdown

## 3. Salary for top Data roles Jobs in Germany

### Visualization

```python
sns.set_theme(style='ticks')
sns.boxplot(data=df_Germ_top6, x='salary_year_avg', y='job_title_short', order= job_order)

plt.title('Salary Distributions in Germany')
plt.xlabel('Yearly Salary (USD)')
plt.ylabel('')
plt.xlim(0, 300000)
ticks_x = plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()
```

## Result
![Salary Distribution](3_Project_Python/Images/Salary_Distribution.png)
*Box plot displaying salary distribution for Top 6 data jobs in Germany*

# Insights

**Senior Data Scientists** earn the most in Germany, with a median near $157K. **Data Engineers** and **Senior Data Engineers** follow at about $147K.

- **Data Analysts** sit near $104K. Machine Learning Engineers have the lowest median, near $89K, but the widest range, up to about $225K.
- **Senior Data Scientist** salaries cluster tightly, with a few high outliers.
- Seniority adds pay. Senior Data Engineers earn more at the middle than Data Scientists in some cases.

My takeaway: move toward engineering or senior roles to raise your pay.

Note: Germany has few postings with salary data, so treat these numbers as a rough guide.

# Breakdown
## 4. Optimal Skill to Learn for Data roles in Germany

## Data Visualization
```python
sns.set_theme(style='ticks')
sns.scatterplot(data=df_DA_skills_tech, x='skill_percent', y='median_salary', hue='technology')
sns.despine()
plt.show()
```

# Results
![Optimal Skills](3_Project_Python/Images/Optimal_Skills.png)
*Scarter Plot Displaying the optimal skills needed to be a data analyst in Germany*

# Insights


**SQL and Python** are the most requested skills for Data Analysts in Germany. SQL appears in about 50% of postings and Python in about 37%. Both pay near $100K to $110K.

- **Tableau** is the next most requested skill, in about 27% of postings, with a median near $100K.
- **Cloud and collaboration tools** pay the most. GitHub tops the chart near $200K, and GCP follows near $165K. Both appear in only about 6% of postings.
- **Go and Looker** sit at the bottom, near $50K, with low demand.
- **Excel, Spark, and R** appear in about 15% of postings. R pays less, near $75K.

My takeaway: build your base on SQL and Python. Add Tableau for demand. Add GitHub or a cloud skill like GCP to push your pay higher.

# What I Learned

- SQL and Python lead demand across roles.
- Cloud skills like GCP and tools like GitHub pay the most, but fewer postings ask for them.
- Only a small share of German postings list a salary, so I treat the pay numbers as a guide.

# Challenges I Faced

This was my first Python project. Here is what tripped me up.

- **Wrong environment.** I installed a package in one place, but my notebook ran in another. Matching the two fixed it.
- **Small typos.** A capital letter in the wrong place broke my code. Python treats `Data` and `data` as different names.
- **Running cells twice.** It caused errors. Rerunning from the top fixed it.
- **Mixed-up tables.** I filtered one table with a column from another. My chart broke until I used one table.
- **Little salary data.** Germany has few postings with pay. I treat the salary numbers as a guide.
- **Overlapping labels.** Close values hid each other on my charts. I spread them apart.

My biggest lesson: read the last line of an error first. It usually names the problem.

# Conclusion

Start with SQL and Python. Add Tableau or Power BI. Then add a cloud skill to raise your pay.

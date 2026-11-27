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

### Results
![Top_Demanded_Skills_Visual](3_Project_Python\Images\Skill_Demand_Top_3.png)
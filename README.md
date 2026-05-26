# What the Data Analyst Job Market Actually Wants

Analysis of 2,073 LinkedIn job postings.

![Top 15 Skills by Role (Entry-Level)](outputs/skill_heatmap.png)

## TL;DR

- **SQL is non-negotiable, Excel is still alive.** SQL appears in 38% of entry-level Data Analyst postings (rising to 71% at mid-senior), Excel in 31%.

- **AI/ML skills carry a 57K USD aggregate salary premium — but only if you switch role families.** Within the Data Analyst track itself, the premium disappears: postings mentioning ML actually pay slightly less (89K vs 100K USD median).

- **None of the top 15 highest-paying skills are common.** Every skill earning above the overall median (122K USD) appears in fewer than 30% of postings. Common skills like Python, SQL, and Excel are prerequisites, not differentiators.

- **Three roles, three fingerprints.** Business Analyst is Excel-and-SQL with zero ML; Data Analyst is the generalist (SQL + Excel + light Python); Data Scientist is Python-first (86%) with serious Stats + ML + R. The ~30K USD salary gap between DS and DA/BA is structural, not arbitrary.

- **The Excel paradox.** The more technical and higher-paid the role, the *less* Excel matters: Data Analyst 35% → Business Analyst 28% → Data Scientist 10%.

## Why this project

As someone entering the data analyst job market, I built this project to answer a specific question: what do employers *actually* want, and what separates a well-paid analyst from an average one? Rather than relying on LinkedIn influencer takes or course curriculum claims, I went directly to the source — 2,073 real job postings — and let the data speak.

## Dataset

LinkedIn Job Postings dataset (2023-2024) from Kaggle, originally compiled by Arsh Koneru. The full dataset contains ~123,000 postings across all job categories. I filtered to 2,073 analyst-family postings (Data Analyst, Business Analyst, Data Scientist, ML/AI Engineer, BI/Analytics) using title-based matching. Note: the dataset is predominantly US-based, so absolute salary figures reflect the US market — but the structural findings about skills and role differences largely transfer.

## Approach

The core analytical challenge was extracting structured skill information from unstructured job descriptions. The dataset's pre-tagged skill column contained only 35 broad job-function categories (Marketing, Finance, etc.) — not technical skills. So I built a list of 45 specific technical skills (SQL, Python, Tableau, Machine Learning, AWS, etc.) and used regex with word boundaries to extract skill mentions from the full description text of each posting. This gave me a structured 45-column skill matrix for the 2,073 postings, enabling all downstream comparisons by role, experience level, and salary.

## Findings

### Q1: Top skills for entry-level Data Analysts

![Top 15 skills for entry-level Data Analysts](outputs/q1_top_skills.png)

Across 113 entry-level Data Analyst postings, the top three skills are SQL (32.8%), Excel (30.2%), and Machine Learning (29.3%). SQL and Excel are the expected staples, but ML at #3 is striking — likely because modern entry-level JDs increasingly list "exposure to ML" as a nice-to-have, not because deep ML competence is genuinely required at this level. Python (19.8%), Statistics (17.2%), and Tableau (12.9%) round out the next tier. The takeaway for someone entering this market: SQL is the floor, Excel is non-negotiable, and basic ML literacy is no longer optional.


### Q2: Differentiator skills — rare but high-paying

![Skill frequency vs median salary](outputs/q2_differentiators.png)

Plotting frequency against median salary reveals a clean pattern: AI/ML skills cluster in the upper-left quadrant — rare in postings, well-paid when present. Deep Learning postings command a +60,801 USD premium over the overall median, LLM +59,126, Generative AI +54,851. Two findings only the chart reveals: Excel sits below the overall median (it's a job-getter, not a salary-mover), and SQL sits exactly at the median (required for entry but no premium). One important caveat: these premiums partly reflect that AI/ML skills appear mostly in senior roles which inherently pay more — the dollar gap is partly a level effect, not a pure skill effect.


### Q3: How requirements shift from early career to mid-senior

![Skills that rise and fall](outputs/q3_career_progression.png)

Within the Data Analyst track, the move from Early Career to Mid-Senior brings a +31,800 USD salary jump (88K → 120K) and a sharp shift in skill expectations. SQL nearly doubles in importance (38% → 71%), and Tableau, Python, R, AWS, and Snowflake all gain ground. The surprise is the reverse direction: Machine Learning drops from 24% to 9%. Combined with Q1, this suggests ML is a junior-level buzzword in Data Analyst JDs rather than a real specialization in the track — senior Data Analysts deepen in SQL, BI tools, and statistics, while ML belongs to the Data Scientist track.


### Q4: The highest-paying skills

![Top 15 highest-paying skills](outputs/q4_highest_paying.png)

None of the top 15 highest-paying skills are common. Every skill earning above the overall median (121,949 USD) appears in fewer than 30% of postings: Deep Learning, LLM, PyTorch, Generative AI, TensorFlow, Spark, Scikit-learn, Machine Learning, NLP, Databricks, Java, A/B Testing, GCP, Computer Vision, Regression. The top-paying band is composed of AI/ML methods, modern data infrastructure (Spark, Databricks, GCP), and specialized statistical techniques. The implication reframes the foundational stack (SQL, Python, Excel, BI tools) — they are prerequisites that get you the job, not differentiators that push pay above median.


### Q5: AI/ML prevalence and salary premium

![Median salary with vs without AI/ML](outputs/q5_ai_premium.png)

About 25.3% of all analyst-type postings now mention some AI/ML skill, with sharp distribution by role: ML/AI Engineer (95%), Data Scientist (81%), Data Analyst (14%), BI/Analytics (10%), Business Analyst (1%). The aggregate salary premium for AI/ML mentions is striking (+57K USD) — but it's almost entirely a role-mix effect. When compared apples-to-apples within the Data Analyst category, the premium not only disappears but slightly reverses: 89,440 USD (with ML) vs 100,000 USD (without), N=17 caveat applied. The data does not support the "add ML to your resume and earn more as a Data Analyst" narrative; the AI/ML premium is captured by changing role family, not by adding skills within the analyst track.


### Q6: Three roles, three skill fingerprints

(the first plot)

The three entry-level roles have completely different skill fingerprints (see heatmap above). Business Analyst is the "Excel-and-SQL" role — Excel (28%), SQL (24%), Python (9%), and zero AI/ML mentions. Data Analyst sits in the middle — SQL (38%), Excel (35%), with light Python (20%) and ML (24%). Data Scientist is a fundamentally different stack — Python dominates at 86% (the only analyst-family role where Python beats SQL), with Statistics (65%), ML (70%), and R (58%) as core requirements. The 30K USD entry-level salary gap between Data Scientist and DA/BA tracks the depth of these technical commitments — it's structural, not arbitrary.

## Limitations

- **US-centric data.** The LinkedIn dataset is predominantly US-based. Absolute salary figures reflect the US market and don't transfer directly to India or other markets — but skill demand patterns and structural findings (e.g., which skills cluster together, which differentiate roles) largely do.

- **Salary coverage is partial.** Only ~33% of analyst postings (686 of 2,073) include salary data. Cross-cuts like "entry-level Data Analyst with salary and AI/ML skills" leave thin samples (~15-20 rows), reducing confidence in those specific estimates.

- **Skill extraction has noise.** Skills are identified by regex word-boundary matching of skill names in raw job description text. This catches "Python" mentioned anywhere in the description, even as a "nice to have" or a passing reference — it doesn't measure how deeply the skill is required.

- **Confounding by experience level.** The aggregate AI/ML salary premium reflects role and seniority composition, not pure skill effect. Section Q5 addresses this by isolating within-role comparisons.

- **Dataset is 2023-2024.** Job market expectations evolve; some findings (especially around GenAI and LLM skills) may be more pronounced or shifted by 2026.

## How to reproduce

1. **Download the dataset:** [LinkedIn Job Postings on Kaggle](https://www.kaggle.com/datasets/arshkon/linkedin-job-postings). 
   Unzip into `data/raw/`.
2. **Set up the Python environment** (Anaconda recommended) — pandas, numpy, 
   matplotlib, seaborn are sufficient. See `requirements.txt`.
3. **Run the notebooks in order:**
   - `01_exploration.ipynb` — dataset inspection and schema documentation
   - `02_cleaning.ipynb` — filtering, skill extraction, derived columns
   - `03_analysis.ipynb` — the six questions and their findings
4. Output charts are written to `outputs/` and the cleaned dataset to 
   `data/clean/postings_cleaned.csv`.
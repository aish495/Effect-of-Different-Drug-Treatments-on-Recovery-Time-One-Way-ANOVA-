Project Title: Effect of Different Drug Treatments on Recovery Time (One-Way ANOVA)

----------------------------------------
1. Project Description
----------------------------------------
This project demonstrates the use of One-Way ANOVA in a clinical trial setting.
We simulate a dataset of 300 patients who were assigned to three treatment groups:
- Placebo
- Drug A
- Drug B

The goal is to test whether the mean recovery time (in days) differs significantly
between these three groups.

This project includes:
- Creation of a synthetic dataset
- Exploratory Data Analysis (summary statistics, boxplots)
- One-Way ANOVA test
- Post-hoc analysis (Tukey HSD test)
- Interpretation of results

----------------------------------------
2. Dataset
----------------------------------------
Filename: anova_clinical_trial.csv

Variables:
- id: Patient identifier
- group: Treatment group (Placebo, Drug A, Drug B)
- recovery_time: Recovery time in days

Dataset size:
- Total patients: 300
- Patients per group: 100

Data generation assumptions:
- Placebo mean recovery time ≈ 12 days
- Drug A mean recovery time ≈ 10 days
- Drug B mean recovery time ≈ 8 days
- Random variation (normal distribution) was added

----------------------------------------
3. Methodology
----------------------------------------
Step 1: Data generation
- Create synthetic dataset with recovery times for three groups.

Step 2: Exploratory Data Analysis
- Calculate group means
- Create boxplot to visualize recovery times

Step 3: One-Way ANOVA
- Hypotheses:
  H0: Mean recovery times are equal across all groups.
  H1: At least one group mean differs.
- Use scipy.stats.f_oneway for the ANOVA test.

Step 4: Post-hoc Analysis
- Apply Tukey HSD test (statsmodels) to identify which pairs of groups differ.

Step 5: Interpretation
- Report F-statistic, p-value, and conclusions.
- Discuss group differences based on Tukey test.

----------------------------------------
4. Results
----------------------------------------
Expected group means:
- Placebo ≈ 12 days
- Drug A ≈ 10 days
- Drug B ≈ 8 days

ANOVA results:
- F-statistic: large value
- p-value: < 0.05
Conclusion: There is a statistically significant difference in mean recovery times.

Post-hoc Tukey results:
- Placebo vs Drug A: Significant
- Placebo vs Drug B: Significant
- Drug A vs Drug B: Significant

Interpretation:
Both Drug A and Drug B reduce recovery time compared to Placebo.
Drug B is more effective than Drug A.

----------------------------------------
5. How to Run
----------------------------------------
1. Install required libraries:
   pip install numpy pandas matplotlib seaborn scipy statsmodels

2. Run the script:
   python anova_analysis.py

3. Outputs:
   - anova_clinical_trial.csv (dataset)
   - anova_boxplot.png (boxplot visualization)
   - Console results: group means, ANOVA test, Tukey post-hoc test

----------------------------------------
6. Applications
----------------------------------------
- Clinical trial analysis
- Comparison of treatment effectiveness
- Learning experimental design and ANOVA
- Biostatistics training and interview preparation
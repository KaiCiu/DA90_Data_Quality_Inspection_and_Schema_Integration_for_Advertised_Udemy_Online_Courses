# Part 3: Hypothesis Testing & Statistical Results

| **Field** | **Detail** |
|---|---|
| **Project** | Exploratory Data Analysis of Udemy Online Courses |
| **Course** | Data Analytics (Group Project) |
| **Author** | Jaweed Samee Shaik (Member C)  |
| **Purpose** | Preliminary Presentation Notes |

---

## 1. Scope & Objective

I am responsible for conducting statistical hypothesis testing to investigate the relationships between course characteristics and course popularity in the Udemy 2011–2017 dataset.

The primary objective is to statistically evaluate the research hypotheses (H1–H5) using appropriate non-parametric tests, considering the expected right-skewed distributions of subscriber and review counts.

The analysis focuses on examining differences in subscriber popularity across pricing, difficulty level, and subject categories, as well as associations between subscribers, lecture count, course duration, and reviews.

The findings will provide statistical evidence to support or reject the research hypotheses and contribute to the team's overall research conclusions.

---

## 2. Methodology

- **Hypothesis Testing Framework:**
  - Define null and alternative hypotheses for each research hypothesis (H1–H5).
  - Set the statistical significance level at α = 0.05.
  - Use non-parametric statistical tests due to the expected right-skewed distributions of subscriber and review counts.
  - Interpret results based on test statistics, p-values, and statistical significance.

- **H1 – Free vs. Paid Course Popularity:**
  - Compare subscriber counts between free and paid courses.
  - Use the Mann–Whitney U test to evaluate whether free courses have higher subscriber numbers than paid courses.
  - Report group sample sizes, medians, test statistic, p-value, and effect size.

- **H2 – Popularity by Difficulty Level:**
  - Compare subscriber counts across Beginner, Intermediate, Expert, and All Levels courses.
  - Use the Kruskal–Wallis test to determine whether subscriber distributions differ significantly across difficulty levels.
  - Examine group medians to assess whether Beginner courses have the highest subscriber popularity.
  - If significant differences are detected, perform post-hoc pairwise comparisons to identify which difficulty levels differ.

- **H3 – Popularity by Subject Category:**
  - Compare subscriber counts across Web Development, Business Finance, Musical Instruments, and Graphic Design courses.
  - Use the Kruskal–Wallis test to evaluate whether subscriber distributions differ significantly between subject categories.
  - Examine category-level medians to investigate whether Web Development courses have the highest subscriber popularity.
  - If significant differences are detected, perform post-hoc pairwise comparisons to identify the categories responsible for the differences.

- **H4 – Lecture Count, Course Duration, and Subscribers:**
  - Investigate the relationship between the number of lectures and subscriber counts.
  - Examine the relationship between course content duration and subscriber counts.
  - Use Spearman rank correlation to measure the direction and strength of the associations.
  - Report Spearman correlation coefficients and p-values for both relationships.

- **H5 – Reviews and Subscribers (Paid Courses Only):**
  - Restrict the analysis to paid courses.
  - Investigate the association between review counts and subscriber counts.
  - Use Spearman rank correlation to evaluate the direction and strength of the relationship.
  - Report the correlation coefficient and p-value.

- **Multiple Testing Consideration:**
  - Consider adjustment for multiple comparisons when interpreting results from multiple statistical tests and post-hoc comparisons.
  - Use an appropriate correction, such as Holm adjustment, where applicable to reduce the risk of false-positive findings.

---

## 3. Planned Statistical Analysis & Outputs

| **Analysis Area** | **Variables** | **Statistical Test / Output** |
|---|---|---|
| H1: Free vs. Paid | `is_paid`, `num_subscribers` | Mann–Whitney U test |
| H2: Difficulty Level | `level`, `num_subscribers` | Kruskal–Wallis test |
| H3: Subject Category | `subject`, `num_subscribers` | Kruskal–Wallis test |
| H4a: Lecture Count | `num_lectures`, `num_subscribers` | Spearman correlation |
| H4b: Course Duration | `content_duration`, `num_subscribers` | Spearman correlation |
| H5: Reviews (Paid Courses) | `num_reviews`, `num_subscribers` (paid courses only) | Spearman correlation |
| Overall Hypothesis Summary | H1–H5 results | Statistical results summary table |
| Group Differences | Difficulty and subject categories | Median comparisons and post-hoc tests, where applicable |

---

## 4. Statistical Measures & Interpretation

The following statistical measures will be used to evaluate the hypotheses:

- **Test Statistic:** The calculated statistic produced by the selected statistical test.
- **P-value:** Measures the statistical evidence against the null hypothesis.
- **Significance Level (α = 0.05):** The threshold used to determine statistical significance.
- **Spearman Correlation Coefficient (ρ):** Measures the direction and strength of a monotonic association between two variables.
- **Median:** Used to summarize subscriber distributions across groups while reducing the influence of extreme values.
- **Effect Size:** Used to quantify the magnitude of observed differences or associations, where appropriate.

Results will be interpreted as statistically significant when the p-value is below the selected significance threshold. Findings will be reported objectively, distinguishing statistical significance from practical importance and avoiding causal claims.

---

## 5. Tools & Collaboration Approach

- **Programming Language:** Python 3.11.
- **Statistical Analysis Libraries:** `SciPy` for Mann–Whitney U, Kruskal–Wallis, and Spearman correlation tests.
- **Data Manipulation:** `pandas` and `NumPy` for data preparation, filtering, and statistical summaries.
- **Visualization Libraries:** `Matplotlib` and `seaborn` for supporting statistical charts and comparisons.
- **Development Environment:** Jupyter Notebook for statistical calculations, reproducible testing, and analysis documentation.
- **Collaboration Workflow:**
  - Obtain the cleaned dataset and data quality documentation from Member A.
  - Use the cleaned dataset prepared during the data preparation and quality assurance stage.
  - Coordinate with Member B to align hypothesis testing with descriptive statistics and visualization findings.
  - Share the hypothesis testing notebook, statistical results table, and findings through GitHub.
  - Provide statistical interpretations and key findings to the team for integration into the final report and presentation.

---

## 6. Expected Deliverables

| **Deliverable** | **Description** |
|---|---|
| Hypothesis Testing Notebook | Jupyter Notebook containing the implementation of statistical tests H1–H5. |
| Statistical Results Summary Table | Summary of test names, statistics, p-values, effect sizes, and hypothesis decisions. |
| H1 Analysis | Statistical comparison of subscriber counts between free and paid courses. |
| H2 Analysis | Evaluation of subscriber differences across difficulty levels. |
| H3 Analysis | Evaluation of subscriber differences across subject categories. |
| H4 Analysis | Spearman correlation analyses for lecture count, duration, and subscriber counts. |
| H5 Analysis | Spearman correlation analysis between reviews and subscribers among paid courses. |
| Statistical Interpretation | Written interpretation of results, significance, effect sizes, and hypothesis outcomes. |
| Methods & Results Sections | Documentation of statistical procedures and findings for the final project report. |
| Presentation Slides | Summary of hypothesis testing results, supporting evidence, and key conclusions. |

---

## 7. Limitations & Considerations

- Subscriber and review counts are expected to be right-skewed, which supports the use of non-parametric statistical methods.
- Subscriber counts are cumulative and may favor courses published earlier due to longer exposure periods.
- Statistical significance does not necessarily indicate practical importance or a strong relationship.
- Kruskal–Wallis tests identify overall group differences but do not identify specific differing groups without additional post-hoc analysis.
- Correlation analyses identify associations and do not establish causal relationships.
- The number of observations and missing values may vary across individual hypothesis tests depending on data availability.
- Multiple statistical comparisons may increase the risk of false-positive findings and should be considered when interpreting results.
- Hypothesis outcomes will be determined only after performing the statistical tests on the dataset.

---

## 8. Final Objective

The objective of my contribution is to statistically evaluate the research hypotheses concerning Udemy course popularity using appropriate non-parametric statistical methods.

Through hypothesis testing, I aim to identify significant differences in subscriber numbers across pricing, difficulty, and subject categories, and investigate associations between subscribers, lecture count, course duration, and reviews.

The final results will provide evidence-based conclusions supported by statistical test outputs, summary tables, and interpretations, contributing to the team's overall analysis of Udemy online courses and the final research presentation.

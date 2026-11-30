# Part 2: Descriptive Data Analysis & Visualization

| **Field**   | **Detail**                                        |
| ----------- | ------------------------------------------------- |
| **Project** | Exploratory Data Analysis of Udemy Online Courses |
| **Course**  | Data Analytics (Group Project)                    |
| **Author**  | Raghwendra Kumar Mahato (Member B)                |
| **Purpose** | Preliminary Presentation Notes                    |

---

## 1. Scope & Objective

I am responsible for conducting descriptive statistical analysis and developing visualizations to explore the characteristics and popularity of Udemy online courses.

My primary objective is to summarize the cleaned dataset using appropriate statistical measures and create meaningful charts that reveal patterns, distributions, and differences across course categories.

The analysis focuses on understanding how course popularity, measured by subscriber and review counts, varies according to pricing, subject category, difficulty level, course duration, lecture count, and publication year.

The findings will provide an initial understanding of the dataset and support the team's subsequent hypothesis testing and final report.

---

## 2. Methodology

- **Descriptive Statistical Analysis:**

  - Calculate basic descriptive statistics, including count, median, minimum, maximum, and quartiles.
  - Use the Interquartile Range (IQR) to describe the spread of subscriber counts, review counts, course prices, lecture counts, and content duration.
  - Prioritize medians and IQRs over means and standard deviations because subscriber and review distributions are expected to be strongly right-skewed.

- **Distribution Analysis:**

  - Examine the distribution of course prices, subscriber counts, review counts, lecture counts, and content duration.
  - Use histograms and boxplots to identify skewness, concentration, variability, and extreme observations.
  - Compare the distributions of free and paid courses to understand differences in course popularity.

- **Comparative Analysis by Course Characteristics:**

  - **Subject Category:** Compare subscriber counts across Web Development, Business Finance, Musical Instruments, and Graphic Design.
  - **Difficulty Level:** Examine popularity across Beginner, Intermediate, Expert, and All Levels courses.
  - **Pricing:** Compare free and paid courses based on subscriber counts and relevant descriptive statistics.
  - **Course Structure:** Explore how subscriber counts vary with lecture numbers and content duration.

- **Publication Trend Analysis (2011–2017):**

  - Extract the publication year from `published_timestamp`.
  - Calculate the number of courses published per year.
  - Examine annual subscriber statistics to identify observable changes in course popularity over time.
  - Use line charts to illustrate publishing activity and subscriber trends between 2011 and 2017.
  - Consider publication age when interpreting cumulative subscriber counts, as older courses have had more time to attract students.

- **Visualization & Interpretation:**

  - Create clear, appropriately labelled charts to communicate the main patterns and findings.
  - Include descriptive titles, axis labels, legends, and concise captions for each figure.
  - Interpret the results objectively without making causal claims.
  - Highlight important observations and limitations for inclusion in the final presentation.

---

## 3. Planned Statistical Analysis & Visualizations

| **Analysis Area**        | **Variables**                                         | **Visualization / Output**     |
| ------------------------ | ----------------------------------------------------- | ------------------------------ |
| Overall dataset overview | Price, subscribers, reviews, lectures, duration       | Descriptive statistics table   |
| Popularity distribution  | `num_subscribers`                                     | Histogram and boxplot          |
| Review distribution      | `num_reviews`                                         | Histogram and boxplot          |
| Price distribution       | `price`                                               | Histogram and boxplot          |
| Course duration          | `content_duration`                                    | Histogram and boxplot          |
| Free vs Paid comparison  | `is_paid`, `num_subscribers`                          | Comparative boxplot            |
| Subject comparison       | `subject`, `num_subscribers`                          | Boxplot by subject             |
| Difficulty comparison    | `level`, `num_subscribers`                            | Boxplot by difficulty level    |
| Course structure         | `num_lectures`, `content_duration`, `num_subscribers` | Scatter plots                  |
| Publishing activity      | Publication year, course count                        | Annual trend line chart        |
| Popularity over time     | Publication year, subscribers                         | Annual median subscriber trend |

---

## 4. Statistical Measures

The following statistical measures will be used to describe the dataset:

- **Median (50th percentile):** Represents the central value of a variable and is less affected by extreme observations.
- **First Quartile (Q1):** Represents the 25th percentile.
- **Third Quartile (Q3):** Represents the 75th percentile.
- **Interquartile Range (IQR):** Calculated as Q3 − Q1, representing the spread of the middle 50% of observations.
- **Minimum and Maximum:** Identify the observed lower and upper values.
- **Count:** Represents the number of observations included in each analysis.

For group comparisons, the median and IQR will be reported alongside sample sizes to provide a clear understanding of differences between categories.

---

## 5. Tools & Collaboration Approach

- **Programming Language:** Python 3.11.
- **Data Analysis Libraries:** `pandas` and `NumPy` for data manipulation and statistical calculations.
- **Visualization Libraries:** `Matplotlib` and `seaborn` for statistical charts; `Plotly` may be used for interactive exploration.
- **Development Environment:** Jupyter Notebook for exploratory analysis, calculations, and reproducible visualizations.
- **Presentation:** Microsoft PowerPoint or equivalent software for preparing presentation slides.

**Collaboration Workflow:**

- Obtain the cleaned dataset and data quality documentation from Member A.
- Conduct descriptive analysis using the agreed cleaned dataset.
- Share the notebook, statistical summaries, and generated figures through GitHub.
- Coordinate with Member C to ensure descriptive findings align with the subsequent hypothesis tests.
- Provide charts, captions, and key observations to Member D for integration into the final report.
- Prepare presentation slides highlighting the most important findings.

---

## 6. Expected Deliverables

| **Deliverable**               | **Description**                                                                                |
| ----------------------------- | ---------------------------------------------------------------------------------------------- |
| Descriptive Analysis Notebook | Jupyter Notebook containing statistical summaries and exploratory analysis.                    |
| Statistical Summary Table     | Median, quartiles, IQR, minimum, maximum, and count for relevant variables.                    |
| Distribution Charts           | Histograms and boxplots showing distributions of key numerical variables.                      |
| Comparative Charts            | Visual comparisons of subscribers across pricing, subject, and difficulty categories.          |
| Relationship Charts           | Scatter plots exploring associations between subscribers, lecture counts, and course duration. |
| Publication Trend Charts      | Annual course publication and subscriber trend visualizations (2011–2017).                     |
| Figure Captions               | Concise explanations describing the purpose and key observations of each chart.                |
| Presentation Slides           | Summary of descriptive findings, visual evidence, and key takeaways.                           |

---

## 7. Limitations & Considerations

- Subscriber and review counts are cumulative figures and may favor older courses.
- Subscriber counts are expected to be highly right-skewed, so medians and IQRs are more appropriate for describing typical courses.
- A small number of highly popular courses may influence the visual scale and make differences between ordinary courses difficult to observe.
- Zero-subscriber courses will remain included in the descriptive analysis.
- Review-based analysis will be restricted to paid courses, in accordance with the dataset's documented characteristics.
- Differences between categories will be described as associations rather than evidence of cause and effect.
- Annual subscriber summaries will be interpreted carefully because courses published in different years have different exposure periods.

---

## 8. Final Objective

The objective of my contribution is to transform the cleaned Udemy dataset into understandable statistical summaries and visual evidence.

Through descriptive analysis and visualization, I aim to identify the major patterns in course popularity, highlight differences between course characteristics, and provide a clear foundation for the team's hypothesis testing and final conclusions.

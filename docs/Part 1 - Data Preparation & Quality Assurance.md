# Part 1: Data Preparation & Quality Assurance

| Field | Detail |
|---|---|
| **Project** | Exploratory Data Analysis of Udemy Online Courses |
| **Course** | Data Analytics (Group Project) |
| **Author** | Junhao Yang (Member A) |
| **Purpose** | Preliminary Presentation Notes |

---

## 1. Scope & Objective

I am responsible for preparing a clean, reliable, and standardized dataset for the team, as well as maintaining our GitHub repository and project documentation.

---

## 2. Methodology

- **Data Profiling & Consistency Validation:** Assess overall data quality, verify schema and logical consistency, and identify potential data anomalies before analysis.
- **Deduplication:** Apply key-based and record-level deduplication to ensure each course is counted only once.
- **Non-Destructive Anomaly & Edge-Case Handling:**
  - **Interquartile Range (IQR) Method:** Detect and flag outliers rather than deleting them, preserving real high-performing courses in a right-skewed distribution.
  - **Edge-Case Flagging:** Retain and flag special cases (such as zero-engagement courses) so downstream analysis can evaluate their impact transparently.
- **Reproducible Documentation:** Document all data quality findings and cleaning rules clearly to support downstream EDA and hypothesis testing.

---

## 3. Tools & Collaboration Approach

- **Technical Tools:** Python 3.11 (`pandas`, `NumPy`) and Jupyter Notebook for reproducible data processing.
- **Collaboration Workflow:** Git and GitHub (`main` branch, structured directories, and `README.md` / `docs/`) for version control and asynchronous team sharing.

# Exploratory Data Analysis of Udemy Online Courses

A **Data Analytics** group project exploring course characteristics and popularity across a public snapshot of **3,678 Udemy courses** published between **July 2011 and July 2017**.

For the full project plan, methodology, and references, see [`udemy-eda-proposal.md`](./udemy-eda-proposal.md).

---

## Team Members

| Name | Role / Focus |
|---|---|
| **Junhao Yang** | Team Member |
| **Qianqian Miao** | Team Member |
| **Raghwendra Kumar Mahato** | Team Member |
| **Jaweed Samee Shaik** | Team Member |

* **Course:** Data Analytics
* **Timeline:** 6 Weeks (12.2026)

---

## Project Overview

What kind of online course attracts more students? This project conducts a descriptive and correlational exploratory data analysis (EDA) of Udemy course metadata to examine how **price**, **content duration**, **lecture count**, **difficulty level**, and **subject category** relate to **subscriber** and **review counts**.

> **Note:** Because this is an observational snapshot, all findings are descriptive and correlational—no causal or predictive claims are made.

---

## Research Questions & Hypotheses

**Main Research Question:**  
Which course characteristics (price, duration, lecture count, difficulty level, and subject category) are associated with course popularity (subscribers and reviews) in the 2011–2017 Udemy dataset?

**Secondary Questions:**
1. Do free and paid courses differ in subscriber numbers?
2. How does popularity vary across subject categories and difficulty levels?
3. Are longer courses, or courses with more lectures, more popular?
4. Are there observable publishing trends between 2011 and 2017?

**Hypotheses & Statistical Tests** (α = 0.05; non-parametric tests used due to right-skewed distributions):

| ID | Hypothesis | Statistical Test |
|---|---|---|
| **H1** | Free courses have more subscribers than paid courses. | Mann–Whitney U |
| **H2** | Subscriber numbers differ by difficulty level (Beginner expected to lead). | Kruskal–Wallis |
| **H3** | Subscriber numbers differ by subject (Web Development expected to lead). | Kruskal–Wallis |
| **H4** | More lectures and longer duration are associated with more subscribers. | Spearman correlation |
| **H5** | More reviews are associated with more subscribers (paid courses only). | Spearman correlation |

---

## Dataset

* **Source:** [Kaggle — Udemy Courses (`nayanack/udemy-courses`)](https://www.kaggle.com/datasets/nayanack/udemy-courses)
* **Size:** 3,678 rows × 12 columns
* **Time Span:** July 2011 – July 2017
* **Key Fields:** `course_id`, `course_title`, `url`, `is_paid`, `price`, `num_subscribers`, `num_reviews`, `num_lectures`, `content_duration`, `level`, `subject`, `published_timestamp`

**Data Quality Notes:**
* No missing values in the raw dataset; 6 duplicate records identified for removal.
* Zero-subscriber/zero-review courses are retained and flagged.
* Reviews are recorded only for paid courses (`H5` is restricted to paid courses).
* Outliers are flagged using the IQR rule rather than removed.

---

## Tech Stack

* **Language:** Python 3.11
* **Data & Statistics:** `pandas`, `NumPy`, `SciPy`
* **Visualization:** `Matplotlib`, `seaborn`, `Plotly`
* **Environment & Collaboration:** Jupyter Notebooks, Google Colab, Git & GitHub

---

## Repository Contents

```text
.
├── README.md                 # Project overview and documentation
└── udemy-eda-proposal.md     # Full project proposal, methodology, timeline, and references
```

*Planned deliverables (in progress): cleaned dataset & quality notes, EDA and hypothesis-testing notebooks, visualizations, presentation slides, and final report.*

---

## Project Timeline & Workflow

| Week | Focus | Deliverable |
|---|---|---|
| **1** | Finalize dataset, proposal, mind map, and Gantt chart | Proposal & plan |
| **2** | Data cleaning and quality checks | Cleaned CSV & quality note |
| **3** | Exploratory analysis and draft visualizations | Draft figures |
| **4** | Hypothesis testing and interpretation | Results table |
| **5** | Report writing, README & repository updates | Draft report |
| **6** | Quality check, proofreading, and final submission | Final submission |

The team collaborates asynchronously via **GitHub Issues** and **Pull Requests**, with weekly written progress updates posted every Monday.

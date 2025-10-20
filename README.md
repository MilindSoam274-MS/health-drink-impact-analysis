# Health Drink Impact Analysis using Inferential Statistics

## Project Overview

[cite_start]This project tackles a business problem for "BlueBull," a health drink company that wants to market its product as a "height enhancer" for children[cite: 5, 8]. [cite_start]Before launching a major marketing campaign, the CEO needs to ascertain if the claim is statistically valid to avoid potential brand damage and regulatory fines for false advertising[cite: 9, 11].

[cite_start]The analysis is based on a 12-month controlled experiment involving 2000 children, split evenly into a test group (consuming BlueBull) and a control group[cite: 12, 13]. This project uses inferential statistics to analyze the experimental data and provide a data-driven recommendation to the CEO.

---

## Key Business Questions

[cite_start]The analysis aims to answer several critical questions for the marketing strategy[cite: 14]:
1.  [cite_start]Can BlueBull be marketed as a height enhancer across all of India? [cite: 16]
2.  [cite_start]In which specific states does the data show a significant impact? [cite: 17]
3.  [cite_start]Is the product's effect consistent across different genders and age groups? [cite: 18]
4.  [cite_start]Can the experiment be concluded faster than 12 months to speed up marketing decisions? [cite: 19]
5.  [cite_start]Which demographic segments show a definitive positive effect, no effect, or require further investigation? [cite: 20]

---

## Dataset

[cite_start]The dataset is provided in two parts: a **Test** sheet and a **Control** sheet, each with 1000 records[cite: 23]. Key columns include:
* [cite_start]**Demographics:** `Age`, `State`, `Is Male?`, `Is Rural?`, `Is Meat Consumer?`, `HouseHold Income per month` [cite: 25, 26, 27, 28]
* [cite_start]**Initial Measurement:** `Base Height` [cite: 28]
* [cite_start]**Monthly Data:** `Month 1` through `Month 12` height measurements [cite: 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40]

---

## Methodology

The core of this project is hypothesis testing to compare the mean height gain between the two groups.
1.  **Data Preprocessing:** Calculate the total height gain over 12 months for each child.
2.  **Hypothesis Formulation:**
    * **Null Hypothesis ($H_0$):** There is no significant difference in the mean height gain between children who consume BlueBull and those who do not.
    * **Alternative Hypothesis ($H_a$):** The mean height gain is significantly greater for children who consume BlueBull.
3.  **Statistical Testing:** Use a two-sample t-test to determine if the null hypothesis can be rejected.
4.  **Segmentation Analysis:** Repeat the hypothesis testing for various subgroups (e.g., by State, Gender, Age) to answer the specific business questions.
5.  [cite_start]**Data Visualization:** Use plots like box plots, histograms, and bar charts to visually represent the findings and support the statistical evidence[cite: 44].

---

## Tools and Libraries

* **Python**
* **Jupyter Notebook**
* **Pandas** for data manipulation
* **NumPy** for numerical operations
* **SciPy** for statistical tests (e.g., t-test)
* **Matplotlib & Seaborn** for data visualization

---

This framework will guide you through the analysis. Once you've organized your project files in a new folder, let me know the path, and I'll provide the Git commands.
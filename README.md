## Decoding Sleep: Influences on Sleep Efficiency and Stage Dynamics

This repository contains the analysis notebook exploring the biological, behavioral, and temporal factors that influence **Sleep Efficiency** and **Sleep Stage Proportions** in a dataset collected from 452 individuals using wearable sleep trackers.

---

### Key Findings

The analysis successfully identified the most influential factors on sleep quality:

* **Dominant Factor: Awakenings**
    * **Strong Negative Correlation:** The number of awakenings is the most critical negative predictor of sleep efficiency ($r = -0.62$, $p < 0.001$)[cite: 2263]. [cite_start]Minimizing interruptions is paramount for improving sleep efficiency[cite: 2263, 2277].
* **Lifestyle Impact (Behavioral Factors)**
    * **Alcohol Consumption:** High alcohol consumption is strongly associated with **reduced sleep efficiency**[cite: 2267]. [cite_start]It also significantly shifts sleep architecture by **decreasing Deep Sleep** and **increasing Light Sleep** percentages[cite: 2268, 2259].
    * **Smoking Status:** Smokers experience notably **lower sleep efficiency** compared to non-smokers[cite: 2265, 929, 930]. [cite_start]Smoking was found to be the top lifestyle predictor when using the LASSO regularization model[cite: 1782, 1783].
    * **Caffeine and Exercise:** No statistically significant impact was found for either caffeine consumption or exercise frequency on overall sleep efficiency[cite: 2269, 1699].
* **Biological Factors (Age and Sleep Stages)**
    * [cite_start]**Age:** Older adults (50+) showed **lower sleep efficiency** compared to young adults (<30) (Tukey: $p=0.03$)[cite: 976, 1211].
    * [cite_start]**Sleep Stages:** Both **Deep Sleep** and **REM Sleep** percentages positively contribute to overall sleep efficiency, underscoring their importance for restorative sleep[cite: 2270].

---

### 💻 Analysis Pipeline

The investigation followed a structured, seven-step process:

1.  **Data Loading & Cleaning:** Data from **452 individuals** was loaded. [cite_start]Cleaning involved date parsing, converting `Sleep.Duration` to a standardized format, and handling missing values using **bagged imputation** (`bagImpute`)[cite: 6, 28, 150, 255].
2.  **Exploratory Data Analysis (EDA):** Descriptive statistics and correlation analyses were performed.
3.  **Hypothesis Testing:** Statistical tests confirmed key relationships:
    **Gender:** No significant difference found in efficiency by gender[cite: 639].
    * **Alcohol & Smoking:** Significant negative effects on sleep efficiency[cite: 700, 932].
    * **Age Group:** Significant difference in efficiency across age groups[cite: 960].
4.  **Regression Modeling:**
    * A **Standardized Linear Model** achieved a high adjusted $R^2$ (0.8271) [cite: 1568] [cite_start]but raised concerns about multicollinearity and overfitting due to the large number of predictors[cite: 1702, 1706].
    * **LASSO Regression** was used for variable selection, which automatically excluded 44 out of 52 predictors, providing a simpler, more robust model ($R^2=0.841$)[cite: 1788, 1893].
5.  **Classification Modeling:** Models were built to classify individuals into "High" or "Low" sleep efficiency groups.
    * The **Random Forest** model was the top performer, achieving the highest ROC AUC and an overall accuracy of **$\approx 88.6\%$** on the test set[cite: 2044, 2147].
    * Feature importance confirmed that **Awakenings**, **Light Sleep Percentage**, and **Deep Sleep Percentage** were the most valuable predictors for classification[cite: 2118].
6.  **Sleep Stage Proportion Analysis:** Generalized Linear Models (GLM) confirmed that **alcohol consumption decreases Deep Sleep** and **increases Light Sleep** percentages[cite: 2259, 2216, 2245].
7.  **Conclusions:** Summarizing findings and proposing future research directions.

---

### Future Directions

Based on these results, future research should focus on:

* Developing **predictive models** that forecast sleep efficiency in real-time for interventions[cite: 2280].
* Creating **personalized sleep improvement programs** using advanced machine learning that accounts for factors like stress, diet, and individual physiological markers[cite: 2281].
* Further dissecting the complex and non-linear relationship between age and specific sleep stages[cite: 2282].

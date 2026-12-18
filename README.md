# Cancer-Patient-Outcome-Analysis

## 📌 Overview

**Bachelor's Thesis | BSc (Hons) Statistics**

Institution: University of Ilorin, Nigeria

Year: 2014

Author: Opeyemi Ayanwale

Project Topic: Exploratory Analysis of Cancer Patient Outcomes Using Logistic Regression

Project Final Grade: A  (77/100)

Project Focus: Healthcare Analytics | Logistic Regression | Statistical Modelling | Exploratory Data Analysis | Predictive Analytics

Project Overview: This project investigates the relationship between patient characteristics and recorded cancer outcomes using historical hospital data. The research analysed 609 cancer patient records collected between 2006 and 2011 from the University of Ilorin Teaching Hospital, Nigeria.

The primary objective was to identify statistical associations between patient survival outcomes and selected explanatory variables, including age, sex, and hospital length of stay. Binary logistic regression, chi-square hypothesis testing, and backward stepwise model selection were used to explore these relationships.

## 🎯 Research Objectives

The study addressed three main objectives:

1. Statistical Association: Examine the relationship between cancer patient outcomes and demographic or hospital-related factors.
2. Predictive Modelling: Develop a binary logistic regression model to investigate recorded patient outcomes.
3. Feature Selection: Identify statistically significant explanatory variables using backward stepwise regression.

## 📊 Dataset & Methodology
- Data source: University of Ilorin Teaching Hospital, Nigeria
- Study period: 2006-2011
- Dataset: 609 patient records
- Research design: Retrospective observational analysis
- Data type: Secondary hospital records
- Statistical significance level: α =0.05

Variable Analysed

- Patient Age: Age at the time of hospital records
- Sex: Recorded patient sex
- Length of Stay: Duration of hospitalisation
- Patient Outcome: Binary outcome: Alive or Deceased

Data Availability Statement

- The individual-level patient records have been excluded from this repository to protect patient confidentiality.
- The statistical methodology and aggregated research findings are provided for academic and portfolio purposes.

The analytical approach involved:
- Organising and coding patient records
- Examining relationships using contingency tables
- Performing chi-square independence tests
- Developing an initial logistic regression model
- Applying backward stepwise variable selection
- Evaluating model fit and interpreting regression coefficients

## 🛠️ Tools & Analytical Methods

| Tool / Method | Application | 
| --- | --- 
| IBM SPSS Statistics & Excel | Statistical data analysis and regression modelling | 
| Exploratory Data Analysis | Examination of patient characteristics and outcomes |
| Descriptive Statistics | Frequency distributions and categorical summaries | 
| Chi-Square Test | Testing associations between categorical variables | 
| Binary Logistic Regression | Modelling patient survival outcomes | 
| Backward Stepwise Selection | Selecting explanatory variables | 
| Wald Test | Evaluating regression coefficients | 
| Hosmer-Lemeshow Test | Assessing model calibration | 
| Odds Ratios | Interpreting relationship between predictors and outcomes | 

## 📌 Key Findings

1. Patient Outcome Distribution


    Among the 609 patient records:
     - 445 patients (71.3%) were recorded as alive
     - 164 patients (26%) were recorded as deceased
  
3. Logistic Regression Results
   
   The initial logistic regression model identified:
     - Sex: Statistically significant association with recorded patient outcome (p = 0.021)
     - Length of stay: Statistically significant association with recorded patient outcome (p = 0.003)
     - Age: No statistically significant association was identified in the fitted model (p = 0.959)
  
   These findings are specific to the study sample and should not be interpreted as evidence that age is generally unrelated to cancer survival.

3. Model Selection
   
   Backward stepwise regression was applied to identify a more parsimonious model.
  
    - The final model retained sex and length of hospital stay.
    - Age was excluded because it did not contribute significantly within the fitted model.

4. Model Evaluation
   
   The research assessed model fit using the Hosmer-Lemeshow goodness-of-fit test. The final model reported:
    - Hosmer-Lemeshow p-value: 0.681
    - Nagelkerke R²: 0.039
    - The Hosmer-Lemeshow test did not indicate significant lack of fit, although the low pseudo-R² suggests limited explanatory strength.

    The model  should therefore be regarded as an explanatory statistical model rather than a clinically validated survival prediction tool.

## 💡 Key Analytical Skills Demonstrated
This project demonstrated my ability to:
- Analyse real-world healthcare datasets
- Apply statistical methods to investigate research questions
- Develop and interpret binary logistic regression models
- Perform statistical hypothesis testing
- Evaluate explanatory variables through feature selection
- Interpret odds ratios and regression coefficients
- Assess statistical model fit and limitations
- Communicate quantitative findings through structured research reporting

## ⚠️ Research Limitations  
The analysis was based on historical hospital records from a single institution, which limits generalisability. The available variables did not include several potentially important clinical predictors such as cancer type, disease stage, treatment, and comorbidities. 

Additionally, hospital length of stay may be influenced by the patients' clinical condition and outcome. Its association with survival should therefore not be interpreted causally. The original study used binary outcome modelling; time-to-event survival analysis could be explored in future.


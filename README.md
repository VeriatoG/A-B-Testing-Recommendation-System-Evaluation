# A/B Testing — Recommendation System Evaluation

This project evaluates whether an improved recommendation system increases user conversion compared to the existing version. The analysis combines A/B testing, conversion funnel analysis, exploratory data analysis, and statistical hypothesis testing to support a data-driven product decision.

## Methodology

1. **Data Preparation:** Load, assess, clean, and preprocess the data.
2. **Exploratory Analysis:** Examine the experiment data and participant groups.
3. **Conversion Funnel:** Analyze conversion across the product page, product cart, and purchase stages.
4. **A/B Test Evaluation:** Apply a Z-test for proportions to compare the experiment groups.
5. **Business Assessment:** Interpret the results and identify limitations affecting the experiment.

## Key Findings

- 2,788 valid participants remained after excluding 887 users who participated in overlapping experiments.
- The experiment groups were unbalanced: 2,082 users in Group A and 706 in Group B.
- Group B showed lower conversion rates across all funnel stages:
  - Product page: 13.79% lower than Group A.
  - Product cart: 8.74% lower.
  - Purchase: 10.32% lower.
- The difference was statistically significant only at the product page stage.

## Conclusion

The analysis found no evidence that the improved recommendation system increased conversion. Based on the observed results, the analysis supports not implementing the improved system at this stage.

The experiment also highlighted limitations to address before running a new test, including group imbalance, overlapping participants, users outside the target region, and possible incomplete event collection.

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Statistical Hypothesis Testing · Jupyter Notebook

## Project Structure

- `project_plan.ipynb` — Business problem definition, analytical objectives, KPIs, and analysis plan.
- `recommendation_system_ab_test.ipynb` — Data preparation, exploratory analysis, conversion funnel evaluation, and statistical testing.

## Author

Gabriela Veriato  
[GitHub Profile](https://github.com/VeriatoG)

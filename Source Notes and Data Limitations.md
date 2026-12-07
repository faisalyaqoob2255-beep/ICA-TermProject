# Source Notes and Data Limitations

## 1. Data Source

**Primary Data Source:** Pakistan Bureau of Statistics (PBS), Labour Force Survey 2024–25.

The study uses the Labour Force Survey 2024–25 SPSS microdata obtained from the Pakistan Bureau of Statistics. The dataset contains information about individuals, their demographic characteristics, education, employment, occupations, industries and earnings.

Official source: [Pakistan Bureau of Statistics – Labour Force Statistics](https://www.pbs.gov.pk/labour-force-statistics/)

Additional source materials:
- [PBS Labour Force Survey 2024–25 Annual Report and Publications](https://www.pbs.gov.pk/labour-force-publications/)
- [PBS Labour Force Survey 2024–25 Questionnaire](https://www.pbs.gov.pk/wp-content/uploads/2020/07/Questionnaire-of-LFS-2024-25-Final.pdf)

## 2. Original Dataset

The original dataset contained:

- **325,445 observations (rows)**
- **167 variables (columns)**

The original dataset was explored and checked for missing values and duplicate records before selecting the variables relevant to the research objectives.

No duplicate rows were identified in the original dataset.

## 3. Sample Selection

The study focuses on employees aged 18 and above.

The following filters were applied:

- Age greater than or equal to 18 years.
- Class of worker equal to "Employee".

After applying these filters, the working dataset contained **39,746 observations**.

The analysis covers the four provinces represented in the cleaned dataset: Balochistan, Khyber Pakhtunkhwa (KP), Punjab and Sindh.

The sample includes:
- Male employees: 34,525
- Female employees: 5,221
- Rural employees: 25,819
- Urban employees: 13,927

## 4. Variables Used

The following 11 variables were retained in the final cleaned dataset:

| Variable | Description |
|---|---|
| Province | Province of the employee |
| Region | Urban or Rural classification |
| Weights | Survey weight |
| Gender | Gender of the employee |
| Age | Age of the employee |
| education level | Grouped educational attainment |
| Class of worker | Employment classification |
| Occupation/Main Job | Main occupation of the employee |
| Occupation Group | Broader occupation category |
| Type of Industry | Industry in which the employee works |
| Monthly Total Wage | Monthly earnings in PKR |

## 5. Data Cleaning and Preparation

The following cleaning and preparation steps were performed:

1. A separate working copy of the original dataset was created to preserve the raw data.
2. Only variables relevant to the research objectives were retained.
3. Column names were changed to make them easier to understand.
4. The dataset was filtered to include employees aged 18 and above.
5. Similar educational qualifications were combined into broader education groups, resulting in nine categories.
6. Occupations were grouped using the first digit of their occupation codes.
7. Missing monthly wage values were filled using weekly wages converted into monthly equivalents, where weekly wage information was available.
8. Converted monthly wage values were rounded to two decimal places.
9. The weekly wage column was removed after the monthly wage variable was prepared.
10. Survey weights were retained for weighted wage comparisons.

The conversion used for missing monthly wage values was:

Monthly Wage = Weekly Wage × (52 / 12)

Therefore, monthly wages calculated from weekly earnings are estimates rather than directly reported monthly amounts.

The final cleaned dataset contains 39,746 rows and 11 columns, with no missing values in the retained variables.

## 6. Methodological Notes

- Both unweighted and weighted average monthly wages were calculated.
- Survey weights were used to calculate weighted average wages.
- The gender wage gap was calculated as the difference between male and female average wages, expressed as a percentage of the male average wage.

The formula used was:

Wage Gap (%) = [(Male Average Wage − Female Average Wage) / Male Average Wage] × 100

A positive result indicates a higher male average wage, while a negative result indicates a higher female average wage.

The provincial and urban-rural comparisons were conducted separately for each education group.

## 7. Data Limitations

The following limitations should be considered when interpreting the findings:

**1. Restricted Sample:** The analysis includes only employees aged 18 and above. Self-employed individuals, employers, contributing family workers and other excluded categories are not part of the selected sample.

**2. Unequal Gender Representation:** The sample contains substantially more male employees (34,525) than female employees (5,221). This difference should be considered when interpreting comparisons.

**3. Small Subgroup Sizes:** Some provincial and regional education groups have very few female observations. For example, Balochistan has only one female observation in the Below Primary group and six in the Matric group. Such estimates may be unstable.

**4. Wage Data Limitations:** Some monthly wage values were estimated from weekly wages using a conversion factor. This may introduce differences compared with directly reported monthly earnings.

**5. Unusual Wage Observations:** The cleaned dataset contains one zero monthly wage and a maximum monthly wage of PKR 1,140,000. These observations require validation and may influence average wage calculations.

**6. Limited Explanatory Variables:** Although age, occupation and industry are included in the cleaned dataset, the main wage comparisons do not control for differences in occupation, experience, working hours, job responsibilities or other characteristics.

**7. Survey Design:** Survey weights were used for weighted averages, but the analysis did not incorporate the full complex survey design, including strata and primary sampling units, when estimating uncertainty. Therefore, standard errors, confidence intervals and statistical significance tests were not calculated.

**8. No Causal Conclusions:** The analysis identifies associations and differences in wages. It does not establish that education, gender or geographical location causes the observed wage differences.

## 8. External References

- International Labour Organization (2025). *The Gender Pay Gap in Pakistan: An Empirical Analysis and Policy Implications.* [ILO Publication](https://www.ilo.org/publications/gender-pay-gap-pakistan-empirical-analysis-and-policy-implications).
- International Labour Organization (2025). *Mind the Gap: Why Women in Pakistan Earn Less Than Men and What We Can Do About It.* [ILO Policy Brief](https://www.ilo.org/publications/mind-gap-why-women-pakistan-earn-less-men-and-what-we-can-do-about-it).

These publications provide additional context on gender pay inequality and policy measures in Pakistan. They are external supporting sources and are not the source of the numerical findings calculated in this project.
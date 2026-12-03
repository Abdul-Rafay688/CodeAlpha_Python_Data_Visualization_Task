<h1 align="center">Employment and Unemployment in Pakistan (2023)</h1>

<p align="center">
  <b>Data Visualization Project &middot; CodeAlpha Data Analytics Internship (Task 3)</b><br>
  <i>Who is working, where jobs are missing, and how men and women differ across Pakistan's districts.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Matplotlib-charts-11557C" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-styling-4C72B0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>


## Project Overview

This project turns cleaned labour-market data for Pakistan into six clear charts. Each chart answers one simple question about employment, and every chart follows the same blue theme: **darker blue means higher values, lighter blue means lower values.**

**Questions answered**

| # | Question |
|---|---|
| 1 | How many people are employed in each province, and how do men and women compare? |
| 2 | Is unemployment higher in cities or in villages? |
| 3 | How many men and women take part in the labour force? |
| 4 | Which districts have the highest unemployment? |
| 5 | Which sectors (agriculture, industry, services) provide the jobs? |
| 6 | Does education change the type of jobs available? |

---

## At a Glance

| Provinces | Districts | Employed people covered | Charts | Notebooks |
|:---:|:---:|:---:|:---:|:---:|
| 4 | 131 | 67.3 million | 6 | 7 |

---

## Dataset

**Source:** Kaggle, *Pakistan Employment Dataset 2023* (gender-based employment by district). The raw file was cleaned and reshaped into three analysis-ready files.

| File | What it holds |
|---|---|
| `employment_clean_long.csv` | Headcounts (employed, unemployed, labour force, etc.) by district and rural/urban area |
| `employment_district_area_wide.csv` | Rates and shares (unemployment, participation, literacy, sectors) by district and area |
| `employment_worker_class_district.csv` | Type of work (employer, own-account, family helper, employee) by district |

## Analysis and Results

### 1. Employment by Province

**Question:** How many people are employed in each province, and how do men and women compare?
**Notebook:** [`1_Province_Employment_Rate.ipynb`](notebooks/1_Province_Employment_Rate.ipynb)

<p align="center">
  <img src="Images/1_Province_Emploement_Rate.png" alt="Employed people by province, split by gender" width="85%">
</p>

| Province | Employed (millions) | Share of all employed | Women's share of workers |
|---|:---:|:---:|:---:|
| Punjab | 39.07 | 58.1% | 27.3% |
| Sindh | 15.31 | 22.8% | 16.2% |
| Khyber Pakhtunkhwa | 9.41 | 14.0% | 18.4% |
| Balochistan | 3.46 | 5.1% | 13.4% |

**Key insights**
- Punjab alone accounts for **58%** of all employed people in the data.
- Men make up about **77%** of employed people overall.
- Women's share of workers is highest in Punjab (27%) and lowest in Balochistan (13%).

---

### 2. Cities vs Villages

**Question:** Is unemployment higher in cities or in villages?
**Notebook:** [`2_Cities_VS_Villages.ipynb`](notebooks/2_Cities_VS_Villages.ipynb)

<p align="center">
  <img src="Images/2_Cities_VS_Villages.png" alt="Unemployment rate in rural vs urban areas by province" width="85%">
</p>

| Province | Rural | Urban |
|---|:---:|:---:|
| Balochistan | 4.4% | 9.1% |
| Khyber Pakhtunkhwa | 8.8% | 10.8% |
| Punjab | 6.0% | 7.4% |
| Sindh | 2.2% | 5.5% |

**Key insights**
- Urban unemployment is higher than rural unemployment in **all four provinces**.
- The gap is largest in Balochistan and Sindh, where the urban rate is more than double the rural rate.
- Khyber Pakhtunkhwa has the highest unemployment in both rural and urban areas.

---

### 3. Labour Force Participation by Gender

**Question:** How many men and women take part in the labour force?
**Notebook:** [`3_Employer_Rate_by_Gender.ipynb`](notebooks/3_Employer_Rate_by_Gender.ipynb)

<p align="center">
  <img src="Images/3_Employer_Rate_by_Gender.png" alt="Labour force participation rate for men and women by province" width="85%">
</p>

| Province | Men | Women |
|---|:---:|:---:|
| Balochistan | 64.7% | 12.2% |
| Khyber Pakhtunkhwa | 60.5% | 12.5% |
| Punjab | 68.0% | 22.5% |
| Sindh | 71.2% | 16.4% |

**Key insights**
- The gender gap is the biggest pattern in the data: male participation is roughly **60-71%**, while female participation is only about **12-23%**.
- Men's participation rate is about 3 to 5 times higher than women's, depending on the province.
- Punjab has the highest female participation (22.5%); Balochistan and Khyber Pakhtunkhwa are the lowest (about 12%).

---

### 4. Districts with the Highest Unemployment

**Question:** Which districts have the highest unemployment?
**Notebook:** [`4_District_Unemployment_Rate.ipynb`](notebooks/4_District_Unemployment_Rate.ipynb)

<p align="center">
  <img src="Images/4_District_Uneployment_Rate.png" alt="Top 10 districts by unemployment rate" width="85%">
</p>

| Rank | District | Province | Unemployment rate |
|:---:|---|---|:---:|
| 1 | Kharan | Balochistan | 31.9% |
| 2 | Chitral | Khyber Pakhtunkhwa | 25.1% |
| 3 | Karak | Khyber Pakhtunkhwa | 25.0% |
| 4 | Lower Dir | Khyber Pakhtunkhwa | 16.9% |
| 5 | Hangu | Khyber Pakhtunkhwa | 14.6% |
| 6 | Multan | Punjab | 12.3% |
| 7 | Rawalpindi | Punjab | 11.8% |
| 8 | Swat | Khyber Pakhtunkhwa | 11.5% |
| 9 | Shangla | Khyber Pakhtunkhwa | 11.4% |
| 10 | Kohat | Khyber Pakhtunkhwa | 10.7% |

**Key insights**
- **Kharan** stands out at about 32%, followed by **Chitral** and **Karak** at about 25%.
- Seven of the ten districts are in Khyber Pakhtunkhwa.
- Kharan, Chitral and Karak have small labour forces (roughly 115,000 to 227,000 people), so their rates can swing a lot.
- Multan and Rawalpindi have lower rates but far larger labour forces, so they have the most jobless people of the ten (about 243,000 and 234,000).

---

### 5. Job Providers by Sector

**Question:** Which sectors (agriculture, industry, services) provide the jobs?
**Notebook:** [`5_Job_Providers.ipynb`](notebooks/5_Job_Providers.ipynb)

<p align="center">
  <img src="Images/5_Job_Providers.png" alt="Share of jobs by sector in rural and urban areas by province" width="95%">
</p>

| Province | Rural: agriculture share | Urban: services share |
|---|:---:|:---:|
| Balochistan | 53% | 62% |
| Khyber Pakhtunkhwa | 33% | 67% |
| Punjab | 53% | 60% |
| Sindh | 61% | 58% |

**Key insights**
- Villages lean on agriculture: it provides **over half of rural jobs** in Punjab, Sindh and Balochistan.
- Cities are driven by services, at **58-67%** of urban jobs in every province.
- Agriculture is a small part of city employment (about 6-13%).

---

### 6. Education and Farming Jobs

**Question:** Does education change the type of jobs available?
**Notebook:** [`6_Educational_Change.ipynb`](notebooks/6_Educational_Change.ipynb)

<p align="center">
  <img src="Images/6_Educational_Change.png" alt="Scatter plot of literacy rate against share of jobs in agriculture" width="85%">
</p>

**Key insights**
- There is a clear downward trend: the more literate an area, the smaller its share of farming jobs (correlation of about **-0.70**).
- Rural areas average about 50% literacy and 49% agriculture jobs, while urban areas average about 72% literacy and 10% agriculture jobs.
- Part of this pattern is the rural/urban split, so it shows a **link, not proof of cause**.

---

## Key Takeaways

| # | Takeaway |
|:---:|---|
| 1 | **Punjab is the job engine.** It holds 58% of all employed people in the data. |
| 2 | **Cities struggle more with unemployment than villages** in every province. |
| 3 | **The gender gap is the biggest story.** Men's participation (60-71%) is 3 to 5 times women's (12-23%), and men make up about 77% of workers. |
| 4 | **A few districts stand out.** Kharan, Chitral and Karak have unemployment of 25-32%, and seven of the top ten districts are in Khyber Pakhtunkhwa. |
| 5 | **Farming anchors rural jobs, while services dominate cities.** |
| 6 | **Education and farming move in opposite directions.** More literate districts rely less on agriculture. |

---

## Conclusion

The data tells a consistent story. Pakistan's job market is concentrated in Punjab, divided sharply between villages that depend on farming and cities that depend on services, and far less open to women than to men. Unemployment is higher in cities than in villages in every province. One possible reason is that rural work is often farm-based, while city workers are more likely to be counted as looking for jobs, but this analysis does not test that, so it is best treated as a question for further study.

The largest gap in the data is the gender gap. Fewer than one in four women take part in the labour force in any province, and women make up just 27% of workers in Punjab and a smaller share elsewhere. It is the first gap to look at in any follow-up work.

Finally, a handful of districts, led by Kharan, Chitral and Karak, face unemployment far above the rest and deserve a closer look. Higher literacy goes hand in hand with a move away from farming, which points to education as a route to a wider range of jobs.

**Possible next steps:** build an interactive dashboard (for example in Power BI), look closer at the highest-unemployment districts, and add more years of data to see how these patterns change over time.

---

## Limitations and Notes

- **Averages:** rates are simple averages across districts, so large and small districts count equally.
- **Missing values:** blank cells in the source (small samples) are skipped automatically, which affects some female figures the most.
- **Small districts:** districts with small labour forces can show very high or very low rates from only a few people.
- **Correlation is not causation:** the literacy and farming link may partly reflect the rural/urban split.
- **Sector shares** in Chart 5 are rescaled so each bar adds up to exactly 100%.


## Author

**Rafay**
GitHub: [@Abdul-Rafay688](https://github.com/Abdul-Rafay688)

*Completed as part of the CodeAlpha Data Analytics Internship.*
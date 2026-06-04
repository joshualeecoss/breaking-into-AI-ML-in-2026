# Breaking Into AI/ML in 2026
A data analysis project examining the AI/ML job market to help aspiring professionals make informed career decisions and maximize early-career opportunities.

## Project Overview
This project analyzes a dataset of AI/ML and data science job salaries to identify entry-level salary expectations, optimal job titles to target, career progression trajectories, and remote work trends across the industry.

## Key Features
- Entry-level salary analysis including percentiles, company size impact, and remote work premiums
- Career progression modeling across Entry-Level, Mid-Level, Senior, and Executive stages
- Opportunity scoring system balancing job abundance and salary potential
- Remote work availability and salary comparison analysis
- Market timing and competition analysis (2023–2025)
- Strategic insights for newcomers including geographic arbitrage and employment type comparisons

## Technologies Used
- **Python 3.x** - Primary programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Bokeh** - Interactive data visualization
- **country_converter** - Country code standardization
- **Google Colab** - Development environment

## Dataset
- **Source:** [Kaggle – Data Science, AI & ML Job Salaries in 2025](https://www.kaggle.com/datasets/adilshamim8/salaries-for-data-science-jobs/data)
- **Note:** Curated using a combination of market research and publicly available data sources
- **Year Range:** 2020–2025
- **Format:** CSV (`salaries.csv`)

## Key Findings
- Entry-level salary range spans from the 25th percentile to the top 10%, with meaningful variation by company size and remote status
- Large companies offering fully remote positions yield the highest entry-level salaries
- Career progression from Entry-Level to Executive represents a significant salary multiplier
- Fully remote positions are widely available and competitive at the entry level
- An opportunity score (60% job abundance + 40% salary) identifies the best roles to target for breaking in

## Analyses Performed

### 1. Entry-Level Salary Expectations
- Mean, median, 25th/75th percentile, min/max
- Year-over-year growth trend (2023–2025)
- Breakdown by company size, remote work type, and employment type

### 2. Best Entry-Level Job Titles
- Top 15 highest-paying entry-level roles (min. 10 positions)
- Most common entry-level roles by volume

### 3. Career Progression & Growth Potential
- Average salary by experience level
- Salary multipliers relative to entry-level baseline
- Market distribution across experience levels
- Estimated progression timeline (EN → MI → SE → EX)

### 4. Remote Work Opportunities
- Remote work distribution across all levels and entry-level specifically
- Salary comparison: fully remote vs. hybrid vs. in-office
- Remote work adoption trend over time

### 5. Market Timing & Conditions
- Year-over-year salary and job count trends
- Entry-level job availability as a share of total postings
- Experience level competition analysis (2023–2025)

### 6. Strategic Insights for Newcomers
- Optimal combination: large company + fully remote
- Canadian company remote arbitrage analysis
- Employment type comparison (full-time, contract, freelance, part-time)

### 7. Best Entry Point for Newcomers
- Opportunity score calculated for all roles with 50+ positions
- Ranked top 10 roles balancing abundance and pay

## Visualizations
The project includes 3 interactive Bokeh visualizations:

- **Entry-Level Salary Expectations** – Bar chart of salary by performance tier (bottom 25% through top 10%)
- **10-Year Salary Trajectory in AI/ML** – Career progression bar chart across all experience levels
- **Top 10 Entry-Level Roles by Opportunity Score** – Horizontal bar chart ranking the best roles to target

## Installation & Usage

### Prerequisites
- Python 3.x
- pandas
- numpy
- bokeh
- country_converter

### Running the Analysis
1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/breaking-into-ai-ml-2026.git
   cd breaking-into-ai-ml-2026
   ```
2. **Open in Google Colab:**
   Upload `Breaking_Into_AI_ML_in_2026.ipynb` to Google Colab

3. **Download the dataset:**
   - Visit the [Kaggle dataset page](https://www.kaggle.com/datasets/adilshamim8/salaries-for-data-science-jobs/data)
   - Download `salaries.csv`
   - Upload to your Colab environment

4. **Run the notebook:**
   Execute cells sequentially from top to bottom. Interactive visualizations will display inline.

## Project Structure
```
breaking-into-ai-ml-2026/
│
├── Breaking_Into_AI_ML_in_2026.ipynb   # Main analysis notebook
└── README.md                            # Project documentation
```

## Data Cleaning Process
- **Abbreviation expansion** – Replaced coded values (e.g. `SE`, `FT`, `L`) with readable labels for experience level, employment type, company size, and remote ratio
- **Date conversion** – Converted `work_year` to datetime for time-series analysis
- **Column removal** – Dropped `salary` and `salary_currency` columns (analysis uses USD-normalized field only)
- **Country standardization** – Used `country_converter` to expand ISO country codes to full country names for both `employee_residence` and `company_location`

## Results Summary

### Salary Insights
- Quantified entry-level salary expectations across percentiles
- Identified company size and remote work as meaningful salary factors
- Modeled the full salary trajectory from entry to executive level

### Strategic Insights
- Identified the highest opportunity-score roles for newcomers
- Demonstrated the salary premium available through large, remote-first employers
- Analyzed market competition trends to assess timing for entering the field

## Skills Demonstrated
- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Statistical analysis and interpretation
- Custom scoring and ranking systems
- Interactive data visualization
- Python programming (pandas, NumPy, Bokeh)
- Career and labor market analysis
- Documentation and code organization

## Author
Josh Coss
[LinkedIn](https://www.linkedin.com/in/joshua-coss/) 

## Acknowledgments
- [Kaggle / Adil Shamim](https://www.kaggle.com/datasets/adilshamim8/salaries-for-data-science-jobs/data) for providing the salary dataset
- [M2M Tech DataTalent Program](https://m2mtechconnect.com/programs/datatalent) for project guidance and support

## Contact
For questions or collaboration opportunities, please reach out via LinkedIn.

---
*This project was completed as part of a data analysis capstone. The analysis is for educational and portfolio purposes. Salary data is sourced from publicly available market research and may not reflect exact current compensation.*

# dataraflow-cohort-2

6-month intense learning experience that unites determination with personal development. The program teaches data science and ML and Gen AI through daily learning objectives and weekly assignments and peer accountability systems which lead to mastery of these subjects. This is not self-paced. This is self-forged.

# Data Science & Machine Learning Portfolio (Internship Cohort 2)

A collection of my data analysis notebooks, Python scripts, and applied data science projects completed during a 6-month intensive Data Science, Machine Learning, and Generative AI internship.

## Projects & Coursework Overview

* **Python & Data Structures (`Week-1/`, `Week-2/`, `Take Home week 3.ipynb`, `dsa_kit.py`):** Core Python programming, custom algorithmic utilities, and foundational SQL querying.
* **Numerical Computing & Data Wrangling (`Take Home week 6.ipynb`):** Data cleaning, aggregation, and statistical summaries using NumPy and Pandas on aviation weather and public health datasets.
* **Exploratory Data Analysis (`Take Home week 7.ipynb`):** Time-series and meteorological trend analysis using 2023 London weather records (`LondonWeather_2023.csv`).
* **Global Economic & Demographic Analysis (`Take home week 8.ipynb`):** Multi-table joins and advanced Pandas transformations analyzing World Bank GDP, life expectancy, and population indicators.
* **Applied Data Science (`Take Home week 11.ipynb`):** End-to-end data analysis and modeling workflow.

## Tech Stack
* **Languages:** Python 3.13, SQL
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
* **Tools:** Jupyter Notebook, VS Code, SQLAlchemy, Git

## Running the Notebooks Locally

1. **Clone this repository:**
   ```bash
   git clone https://github.com
   cd DataraFlow-Data-Science-Internship
   ```

2. **Set up a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows
   .venv\Scripts\Activate.ps1
   # Mac/Linux
   source .venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install jupyter pandas numpy matplotlib seaborn scikit-learn sqlalchemy python-dotenv
   ```

4. **Note on Data Sources:**
   Notebooks using local CSV/JSON files (`LondonWeather_2023.csv`, `cities_mean_temp.csv`, `nigeria_trade_2023.csv`, `students.json`) run out of the box. Notebooks that originally queried a private training database retain their rendered outputs for viewing.

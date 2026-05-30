# Superstore EDA — Finding $99,000 in Losses Through Data Cleaning and Analysis

A portfolio project demonstrating end-to-end exploratory data analysis on a 
retail dataset — from deliberate data corruption and cleaning, to business 
insights and actionable recommendations.

📄 [Read the full article](YOUR_MEDIUM_LINK_HERE) | 
🌐 [View the live site](YOUR_GITHUB_PAGES_LINK_HERE) 

---

## The Unusual Starting Point

Most Kaggle datasets are clean. Too clean. So instead of working with 
pristine data, I deliberately corrupted a clean retail dataset with 7 
realistic data quality issues — then tried to clean it as if I'd never 
seen the damage.

Six of the seven I caught. The seventh defeated my cleaning code entirely.
And that turned out to be the most interesting thing I learned in the 
whole project.

Once the data was clean, it told a second story: **nearly 1 in 5 orders 
was losing money** — and the cause wasn't what I expected.

---

## Key Findings

**1. The 30% discount threshold**
Profit turns negative once discounts exceed 30% — but this threshold 
varies sharply by category. Furniture breaks at 20%, Technology at 40%, 
and Office Supplies remains profitable up to 50%. A blanket discount 
policy applied across all three is costing the business money.

**2. Tables and Bookcases are structural loss-makers**
Almost every sub-category is profitable. Two aren't — Tables (-$10,117 
total loss, 61.9% loss-making order rate) and Bookcases (-$725, 46.85% 
loss rate). Both sit inside the Furniture category, dragging its overall 
performance down while Chairs and Furnishings remain profitable.

**3. Central region is over-discounting**
The Central region applies an average discount of 0.24 — more than double 
the West's 0.11 — resulting in a 31.47% loss-making order rate vs the 
West's 9.71%. The problem concentrates specifically in Furniture and 
Office Supplies. Central Technology performs comparably to every other 
region.

---

## Project Structure

superstore-eda/
├── superstore_eda.ipynb   ← full analysis notebook
├── README.md              
└── data/
    └── SOURCE.md          ← data source and download instructions

---

## Running the Notebook Locally

1. Clone the repository
   git clone https://github.com/YOUR_USERNAME/superstore-eda.git

2. Download the dataset from Kaggle (see data/SOURCE.md for the link)
   and place the CSV in the data/ folder

3. Install dependencies
   pip install pandas numpy matplotlib seaborn

4. Open the notebook
   jupyter notebook superstore_eda.ipynb

---

## Data Source

Superstore Sales Dataset via Kaggle — Vivek468
See data/SOURCE.md for full details and download link.

---

## Tools Used

- Python (pandas, numpy, matplotlib, seaborn)
- Jupyter Notebook
- Kaggle

---

*The dataset is one of the most overused on the internet.  
The thinking doesn't have to be.*
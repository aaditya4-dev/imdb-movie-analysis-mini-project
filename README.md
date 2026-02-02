# 📊 IMDB Movie Data Analysis

## 📌 Project Overview
This project performs an **Exploratory Data Analysis (EDA)** on the IMDB Movie Dataset to understand patterns in movie ratings, revenue, votes, genres, and directors. The goal is to derive meaningful insights using **Python and Pandas**.

---

## 🎯 Objectives
- Handle missing values and fix data types  
- Detect and analyze outliers using the **IQR method**  
- Analyze **year-wise revenue and movie trends**  
- Compare average revenue of **Action, Adventure, and Comedy** movies  
- Study the relationship between **ratings and revenue**  
- Classify movies based on rating quality  

---

## 🛠️ Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Jupyter Notebook  

---

## 📂 Dataset
- **Source**: IMDB Movie Dataset  
- **File**: `IMDB-Movie-Data.csv`  
- **Columns Used**:
  - Rating  
  - Votes  
  - Revenue (Millions)  
  - Metascore  
  - Genre  
  - Director  
  - Year  
  - Runtime (Minutes)  

---

## 🔹 Data Cleaning Steps
1. Replaced common missing values (`NA`, `NAN`, `Missing`) with `NaN`  
2. Filled missing values:
   - Revenue → Mean  
   - Metascore → Median  
3. Converted:
   - `Year` → Datetime format  
4. Checked for duplicates (none found)  

---

## 🔍 Outlier Detection (IQR Method)
Outliers were detected using the **Interquartile Range (IQR)** technique:

IQR = Q3 - Q1  

Rows outside:  
Q1 - 1.5 × IQR  or  Q3 + 1.5 × IQR  

Outliers were flagged for:
- Revenue  
- Metascore  
- Votes  
- Runtime  

Instead of deleting, rows were **marked with flags**:
- `rev_out`  
- `score`  
- `vote`  
- `Runtime`  

---

## 📈 Key Analysis Performed

### 1. Year-wise Revenue
Analyzed total revenue generated per year.

### 2. Top 3 Movies by Revenue
Identified highest grossing movies.

### 3. Movies Released Per Year
Observed that:
> Number of movies released increases with time.

### 4. Genre Comparison
Compared average:
- Revenue  
- Rating  
- Votes  
for:
- Action  
- Adventure  
- Comedy  

### 5. Rating vs Revenue (Core Insight)
Correlation result:

0.189  

### Conclusion:
> There is a **very weak positive relationship** between ratings and revenue.  
> Rating alone is **not a strong predictor** of revenue.

### 6. Director Analysis
Calculated average rating for each director.

### 7. Movie Classification
Movies classified as:
- **Better** → Rating > 8  
- **Good** → 5 < Rating ≤ 8  
- **Poor** → Rating ≤ 5  

---

## 🧠 Final Insights
- Revenue is influenced more by:
  - Genre  
  - Popularity (Votes)  
  - Marketing  
  than ratings alone.  
- High-rated movies do not always generate high revenue.  
- Outliers should not always be removed blindly as they may contain important information.

---

## 🚀 How to Run This Project

```bash
pip install pandas numpy matplotlib
jupyter notebook

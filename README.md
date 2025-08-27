# 🛒 Retail Data Analysis

## 📌 Project Overview
This project demonstrates **Data Preprocessing, Feature Engineering, Encoding, and Advanced Insights** on a retail dataset.  
It helps businesses understand customer behavior, sales trends, and revenue contribution.  

---

## ⚡ Features
1. **Data Preprocessing**
   - Data inspection (shape, structure, missing values, duplicates, inconsistencies)
   - Standardization of categorical values (e.g., `m`, `Male`, `MALE` → `Male`)

2. **Feature Engineering**
   - Derive `TotalAmount` (Quantity × UnitPrice)
   - Extract `Month` & `DayOfWeek` from `PurchaseDate`
   - Create `AgeGroup` column (18–25, 26–40, 41–60, 60+)

3. **Encoding & Transformation**
   - Encode categorical variables (Label Encoding, One-Hot Encoding)
   - Normalize numerical columns (Age, Price, TotalAmount)

4. **Advanced Insights**
   - Average spend per customer by age group
   - Top 10 cities by revenue contribution
   - Heatmap of product category vs payment mode

---

## 🛠️ Tech Stack
- **Language**: Python 🐍
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

---

## 📊 Visualizations
- 📌 Bar charts for revenue insights  
- 📌 Heatmaps for category vs payment mode analysis  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/retail-data-analysis.git
   cd retail-data-analysis
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook or Python scripts:
   ```bash
   jupyter notebook analysis.ipynb
   ```

---

## 📂 Project Structure
```
├── data/                # Raw dataset
├── notebooks/           # Jupyter notebooks
├── scripts/             # Python scripts for preprocessing & analysis
├── outputs/             # Plots & reports
├── requirements.txt     # Dependencies
└── README.md            # Project documentation
```

---

## 📈 Example Insights

- Customers aged 26–40 have the highest average spend.
- Delhi, Mumbai, and Bangalore contribute the most revenue.
- Electronics + Credit Card transactions dominate sales.

---

## 👨‍💻 Author

- Author Name :KAVINKUMAR T
- GitHub:https://github.com/kavinkumartk
- 

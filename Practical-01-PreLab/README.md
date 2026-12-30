# Practical No. 1 (Pre-Lab): Foundational Data Operations in Google Colab

**Course:** Machine Learning (N-PECCS602P)  
**Institution:** S. B. Jain Institute of Technology, Management & Research, Nagpur (Department of Computer Science & Engineering)  
**Student:** Sukhraj Singh Bhatia | **Roll No.:** CS24117 | **Section:** D  

---

## Aim
To get comfortable with the Google Colab cloud workspace and demonstrate foundational data analysis and preprocessing operations on a sample retail sales CSV dataset using Python's core data science libraries.

## Dataset Overview
* **File:** `sales_data.csv`
* **Shape:** 1,000 rows × 8 columns
* **Columns:** `Transaction_ID`, `Customer_ID`, `Transaction_Date`, `Product_Category`, `Payment_Method`, `Transaction_Amount`, `Discount_Applied`, `Is_Fraudulent`

## Tasks Performed
1. **Google Colab Setup & Data Upload:** Created a notebook and uploaded `sales_data.csv`.
2. **Data Loading & Inspection (Pandas):** Loaded the CSV into a DataFrame and inspected the first 5 rows (`head()`), dataset shape, column names, and data types.
3. **Numerical Computation (NumPy):** Converted `Transaction_Amount` (non-null values) to a NumPy array and computed summary statistics:
   * **Mean:** `5239.50`
   * **Sum:** `2,609,268.77`
   * **Standard Deviation:** `2813.89`
4. **Filtering & Grouping (Pandas):** Filtered `Credit Card` transactions and grouped total sales by `Product_Category`.
5. **Data Visualization (Matplotlib):** Created a bar chart displaying total `Transaction_Amount` across product categories.
6. **Correlation Analysis (Seaborn):** Generated an annotated heatmap visualizing correlations among `Transaction_Amount`, `Discount_Applied`, and `Is_Fraudulent`.
7. **Train-Test Split (Scikit-learn):** Split the dataset into **80% training** and **20% testing** sets (`target = Is_Fraudulent`, `random_state=42`).

## Tech Stack
* Python 3 (Google Colab)
* **NumPy** – numerical array operations
* **Pandas** – data loading, filtering, and aggregation
* **Matplotlib** – bar plot visualization
* **Seaborn** – statistical correlation heatmap
* **Scikit-learn** – dataset splitting (`train_test_split`)

## How to Run
1. Open `Practical_01_PreLab.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Upload `sales_data.csv` to the Colab session storage (left sidebar → Files icon).
3. Run all cells sequentially (`Runtime` → `Run all`).

## Files in This Folder
* `Practical_01_PreLab.ipynb` – Colab notebook containing code and outputs.
* `sales_data.csv` – Input dataset.
* `README.md` – Practical documentation.

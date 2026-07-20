# Sales Prediction and Marketing Spend Analysis 📊

**Author:** Muhammad Anas Zakir  
**Context:** Developed as a project for the CodeAlpha Data Science Internship  

## 🎯 Project Objective
The goal of this project is to build a predictive machine learning model that forecasts future sales based on advertising budgets allocated across TV, Radio, and Newspaper channels. Beyond just predicting numbers, this project focuses on extracting the mathematical Return on Investment (ROI) for each platform to deliver actionable, data-driven insights for business marketing strategies.

## 📂 Repository Structure
* **`Dataset/`**: Contains the raw CSV data (`Advertising.csv`) used for training and testing the model.
* **`Sales_Prediction.ipynb`**: The main Jupyter Notebook containing the complete Python code, exploratory data analysis, visualizations, model training, and markdown explanations.
* **`README.md`**: Project overview and methodology.

## 🛠️ Technologies & Libraries Used
* **Python**: Core programming language.
* **Jupyter Lab**: Interactive development environment.
* **Pandas**: Data manipulation, cleaning, and structural analysis.
* **Matplotlib**: Statistical visualizations (scatter plots, boxplots).
* **Scikit-Learn**: Machine learning library used for the `train_test_split` and building the `LinearRegression` model.

## ⚙️ Methodology
1. **Data Inspection & Cleaning:** Verified data types and removed redundant index columns to ensure structural integrity.
2. **Programmatic Outlier Removal:** Utilized the **Interquartile Range (IQR)** mathematical method to dynamically identify and remove extreme spending anomalies in the Newspaper budget, protecting the model from skewed noise.
3. **Exploratory Data Analysis (EDA):** Generated multi-variable scatter plots and boxplots to visually assess the linear relationship between independent ad channels and the dependent sales target.
4. **Predictive Modeling:** Built a **Multiple Linear Regression** model. The data was split into an 80% Training Set and a 20% Testing Set to prevent overfitting and ensure real-world accuracy.
5. **Business Intelligence Extraction:** Extracted the model's coefficients to determine the exact multiplier effect (marginal ROI) of each advertising dollar.

## 📈 Key Findings & Strategic Insights
The model achieved a highly accurate **R-squared score of ~0.90**, mathematically proving that 90% of the variance in sales is directly driven by the advertising budgets. 

Based on the extracted model coefficients, the following marketing strategies were formulated:
* 🛑 **Halt Newspaper Advertising (Coefficient: 0.005):** Provides negligible ROI. Budget should be cut immediately.
* 🚀 **Maximize Radio Efficiency (Coefficient: 0.182):** Yields the highest marginal return per dollar spent. Reallocate saved newspaper funds here to test scalability.
* 📺 **Maintain TV for Volume (Coefficient: 0.045):** Maintains the strongest overall volume-driving relationship with total sales.

## 📄 Lab Activity 3.2 — Analyzing Annual Rainfall Variability Using Variance and Standard Deviation
🎯 Objective
To analyze the variability and consistency of annual rainfall across five selected Indian states using Variance and Standard Deviation (via NumPy and Pandas), and to understand how rainfall fluctuations impact agriculture and water resource management.

🛠️ Requirements

Python with libraries: numpy, pandas


📚 Prerequisites

Basic Python programming knowledge
Familiarity with NumPy and Pandas for statistical computation
Understanding of Variance and Standard Deviation as measures of data dispersion
Knowledge of CSV file handling and basic data visualization


📊 Dataset
Historical Weather Data for Indian Cities from Kaggle:
🔗 Kaggle Dataset Link

🔢 Steps
StepTask1Install required libraries2Import numpy and pandas3Load the rainfall dataset4Handle invalid dates — replace errors with NaT and drop those rows5Extract the year from the time column6Group data by year and compute total annual rainfall7Calculate Variance (np.var()) and Standard Deviation (np.std())8Print and display the results

📐 Key Concepts
MeasureFunction UsedWhat it tells youVariancenp.var(ddof=0)How spread out the rainfall values areStandard Deviationnp.std()Average deviation from the mean rainfall

High variance / std → Rainfall fluctuates a lot year to year
Low variance / std → Rainfall is consistent and stable


📝 Conclusion
Variance and standard deviation of annual rainfall help assess how much rainfall fluctuates over the years. This analysis is valuable for water resource management, flood prediction, drought preparedness, agriculture planning, and climate studies.

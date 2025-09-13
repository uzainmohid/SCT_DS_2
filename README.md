<div align="center">
<h1 align="center">Titanic Survival Analysis: An Exploratory Data Story</h1>
<p align="center">
<strong>Task 2 Submission for the Data Science Internship at SkillCraft Technology</strong>
</p>
</div>

► Project Overview
This project presents a comprehensive Exploratory Data Analysis (EDA) of the iconic Titanic dataset. The goal is to dissect the data to uncover the underlying patterns and factors that influenced passenger survival during the tragic maiden voyage. Through a meticulous process of data cleaning, analysis, and visualization, this notebook tells the story of who survived and why.

📊 The Analysis Workflow
The project followed a structured approach to ensure robust and meaningful insights:

Data Loading & Inspection: The dataset was loaded from a reliable source, followed by an initial inspection of its structure, data types, and summary statistics.

Data Cleaning & Preprocessing: This critical phase involved handling missing values in key columns like Age and Embarked. The Cabin column was dropped due to a high number of missing entries, ensuring the dataset's integrity for analysis.

Exploratory Data Analysis (EDA): A deep dive into the cleaned data to explore relationships between variables. Key questions were asked to guide the analysis, leading to the creation of targeted visualizations.

📈 Key Questions & Visual Insights
The core of this analysis was to answer critical questions about survival. The following visualizations reveal the key findings.

1. What was the overall survival rate?
The initial analysis shows that a majority of the passengers did not survive the disaster. This sets the context for a deeper investigation into the factors that differentiated survivors from non-survivors.

<p align="center">
<img src="images/survival_rate.png" alt="Overall Survival Rate" width="600"/>
</p>

2. Did gender play a role in survival?
A stark contrast emerges when comparing survival rates by gender. Female passengers had a dramatically higher chance of survival, highlighting the "women and children first" protocol.

<p align="center">
<img src="images/survival_by_sex.png" alt="Survival by Sex" width="600"/>
</p>

3. How did passenger class influence survival chances?
Socio-economic status, represented by passenger class, was a major determinant of survival. First-class passengers had a significantly higher survival rate compared to those in second and, particularly, third class.

<p align="center">
<img src="images/survival_by_pclass.png" alt="Survival by Pclass" width="600"/>
</p>

4. What was the age distribution, and how did it affect survival?
The passenger age distribution peaked between 20-40 years. When viewed through the lens of survival, it's evident that very young children had a notably higher survival rate.

<p align="center">
<img src="images/survival_by_age.png" alt="Survival by Age" width="700"/>
</p>

5. What correlations exist between the different features?
The correlation heatmap provides a quantitative summary of relationships. It confirms observations like the negative correlation between Pclass and Fare (higher class means lower fare) and shows the strong positive correlation between Survived and being female (as Sex would be encoded numerically).

<p align="center">
<img src="images/correlation_heatmap.png" alt="Correlation Heatmap" width="800"/>
</p>

🛠️ Technology Stack
Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn

Environment: Jupyter Notebook

🚀 How to Run this Project
To replicate this analysis, please follow these steps:

Clone the Repository:

git clone [https://github.com/YourUsername/SCT_DS_2.git](https://github.com/YourUsername/SCT_DS_2.git)
cd SCT_DS_2

Install Dependencies:

pip install -r requirements.txt

Launch the Notebook:

jupyter notebook task_2_titanic_eda.ipynb

Execute the cells sequentially to see the analysis unfold.

👨‍💻 Author
Uzain Mohid S

GitHub: github.com/uzainmohid

Contact - uzainmohid@gmail.com
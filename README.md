# 📘 Big Data Analytics Mini Project – Student Performance Analyzer

---

## 📊 Repository Status

| Metric   | Count |
| -------- | ----- |
| Stars    | 1     |
| Forks    | 0     |
| Watchers | 0     |
| Languages| Python (100% Jupyter Notebooks) |

---

## 📂 Project Overview

**Project Folder:** `7.Student_performance_Using_PySpark`  

This project analyzes **student performance** using **PySpark** and **Python libraries**.  
It demonstrates a complete workflow: **data ingestion, preprocessing, feature engineering, EDA, predictive modeling, clustering, visualization, and reporting**.

**Focus Areas:**

| Feature | Description |
| ------- | ----------- |
| Data Analysis | Explore student demographics, GPA, study time, attendance, and extracurricular metrics |
| Predictive Analytics | Build models to predict GPA and grade classification |
| Clustering | Segment students into top performers, self-learners, underperformers, and at-risk students |
| Visualization | Histograms, scatter plots, boxplots, heatmaps, and cluster visualizations |

---

## 🛠️ Technology Stack

* **Language:** Python (Jupyter Notebooks)  
* **Big Data Framework:** PySpark  
* **Data Wrangling:** Pandas  
* **Visualization:** Matplotlib, Seaborn  
* **Machine Learning:** PySpark MLlib, Scikit-learn (optional)  

---

## 🚀 Getting Started

### Prerequisites
* Python 3.x  
* Apache Spark  
* Java Development Kit (JDK 8, 11, 17, or 21)  
* Jupyter Notebook or JupyterLab  

### Installation & Setup
```bash
# Clone the repository
git clone https://github.com/Devendra440/Big-Data-Analytics-Mini-Project.git
cd Big-Data-Analytics-Mini-Project

# Install dependencies
pip install pyspark pandas matplotlib seaborn scikit-learn jupyter

🗂️ Dataset
Original Dataset Features
Feature	Description
StudentID	Unique student identifier
Name	Student name
Age	Student age
Gender	Male/Female
GPA	Overall GPA
GradeClass	Grade (A, B, C, etc.)
StudyTimeWeekly	Weekly study hours
Absences	Number of absences
ParentalSupport	Yes/No
Tutoring	Yes/No
Extracurricular	Yes/No
Sports	Participation points
Music	Participation points
Volunteering	Hours of volunteering
Additional Features for Analysis

Exam scores: Math, Science, English, History, CS, PE

Monthly attendance

Parental involvement metrics: PTM attendance, home study support

Socio-economic metrics: family income, internet access

Behavioral data: class participation, assignment submissions

Dataset Links:

**Dataset Sources:**  
* Kaggle – [Students Performance Dataset](https://www.kaggle.com/datasets/rabieelkharoua/students-performance-dataset)  
* CSV Data File – [Student Performance CSV](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_data%20_.csv)  


📈 Methodology & Workflow
Workflow Diagram
graph TD;
A[Start: Define Problem] --> B[Data Ingestion: Read CSV]
B --> C[Data Preprocessing: Clean, Handle Missing Values]
C --> D[Feature Engineering: Compute Metrics, Encode Categorical Features]
D --> E[Exploratory Data Analysis (EDA): Visualize Patterns & Distributions]
E --> F[Predictive Analytics: Regression & Classification Models]
F --> G[Clustering: K-Means Student Segmentation]
G --> H[Results & Visualization: Graphs, Tables, Insights]
H --> I[End]

🔍 Exploratory Data Analysis (EDA)

Student Demographics Overview: Count by Gender, Ethnicity, GradeClass; Age distribution

GPA Distribution Analysis: Histogram, Boxplots by Gender & Ethnicity

Subject-wise Performance: Boxplots for Math, Science, English; Top subjects

Attendance & Participation Analysis: Heatmap of attendance vs GPA; StudyTime vs GPA scatter plot

Parental & Socio-Economic Insights: Correlation analysis; Family income vs GPA scatter plot

Extra-Curricular Activities Analysis: Sports, Music, Volunteering vs GPA; Cluster insights

Sample Data Summary Table
Metric	Value
Total Students	395
Average Age	16.5
Average GPA	2.82
Male Students	192
Female Students	203
Students with Tutoring	145
Students with Extracurricular	210
🤖 Predictive Analytics
Regression: GPA Prediction

Linear Regression using PySpark ML

RMSE used for evaluation

Classification: Grade Class Prediction

Decision Tree Classifier for GradeClass prediction

Accuracy measured using MulticlassClassificationEvaluator

Model Evaluation & Metrics
Model	Metric	Value
Linear Regression (GPA)	RMSE	0.2626
Decision Tree (GradeClass)	Accuracy	0.6786
GPA by Grade Class
GradeClass	Avg GPA
A	3.04
B	2.93
C	2.05
D	1.28
Feature Importance

Top predictors: StudyTimeWeekly, Attendance, Math/Science Scores, ParentalSupport

🧮 Clustering & Segmentation

K-Means Clustering (k=4): Top performers, Self-learners, Underperformers, At-risk students

Cluster Summary Table
Cluster	Count	Avg GPA	Characteristics
Top Performers	95	3.45	High GPA, high study time
Self-Learners	120	2.85	Moderate GPA, independent learners
Underperformers	90	2.10	Low GPA, poor attendance
At-Risk	90	1.35	Very low GPA, low engagement

Visualizations: Scatter plots of GPA vs Attendance, Cluster distribution pie chart

📊 Results & Insights

Identified top-performing students & subjects

Observed patterns by Gender, Age, and Demographics

Correlations between attendance, study time, and GPA

Students with strong parental support achieve higher GPAs

Balanced academics and extracurriculars improve performance

Actionable Recommendations: Personalized interventions, mentoring programs, and resource allocation

📚 Resources & Project Files

* 🔗 **GitHub Repository:** [Big Data Analytics Mini Project](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/tree/main)  
* 📊 **Project PPTX:** [Student Performance Analyzer PPTX](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/BDA%20Mini%20Project%20Student%20Performance%20Analyzer.pptx)  
* 📄 **Project Report PDF:** [Student Performance Report](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_Using_Pyspark.pdf)  
* 📚 **Project Documentation PDF:** [Full Documentation](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Big%20Data%20Analytics%20Mini%20Project.pdf)  
* 📁 **CSV Data File:** [Student Performance CSV](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_data%20_.csv)  
* 📊 **Kaggle Dataset:** [Students Performance Dataset](https://www.kaggle.com/datasets/rabieelkharoua/students-performance-dataset)  

---
👨‍💻 Author & Links

## Author & Links

👨‍💻 **Author:** P. Devendra Gupta  

* 🔗 [GitHub](https://github.com/Devendra440)  
* 🔗 [LinkedIn](https://www.linkedin.com/in/pinnam-devendra-gupta-b3b306291/) 

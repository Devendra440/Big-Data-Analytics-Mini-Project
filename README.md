# 📘 Big Data Analytics Mini Project – Student Performance Analyzer

**Submitted By:** P. Devendra Gupta  
**Roll No:** 2211CS010440  
**Section:** S2-58  
**Course:** Big Data Analytics (BDA) Minor Project  
**Mini Project Title:** Student Performance Analyzer  

---

## 📑 Table of Contents

1. [Executive Summary & Introduction](#executive-summary--introduction)  
   - 1.1 Project Overview  
   - 1.2 Objectives  
   - 1.3 Expected Outcomes  
2. [Dataset Description](#dataset-description)  
   - 2.1 Original Dataset Features  
   - 2.2 Additional Data Features for Analysis  
3. [Methodology & Technical Stack](#methodology--technical-stack)  
   - 3.1 Data Collection  
   - 3.2 Data Cleaning & Preprocessing  
   - 3.3 Feature Engineering  
   - 3.4 Technology Stack (Python & PySpark)  
4. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
5. [Predictive Analytics](#predictive-analytics)  
6. [Advanced Analytics](#advanced-analytics)  
7. [Results and Insights](#results-and-insights)  
8. [Graphs, Tables & Image Placeholders](#graphs-tables--image-placeholders)  
9. [Conclusion](#conclusion)  
10. [Future Scope](#future-scope)  
11. [References](#references)  
12. [Project & Resources](#project--resources)  

---

## Executive Summary & Introduction

### 1.1 Project Overview
This mini project applies **Big Data Analytics techniques** to analyze student academic performance datasets collected from multiple schools and courses.  
The analysis aims to uncover patterns, trends, and factors that influence student grades, such as **study habits, attendance, participation, demographic information, and subject-specific performance**.  
We use **PySpark** for scalable analytics and **Python libraries** like Pandas, Matplotlib, and Seaborn for visualization to generate actionable insights for educators, administrators, and students.

### 1.2 Objectives
* Identify high-performing students and subjects.  
* Evaluate factors influencing GPA: attendance, study time, and extracurricular engagement.  
* Analyze demographic and socio-economic patterns affecting performance.  
* Develop predictive models for GPA and grade classification.  
* Segment students into meaningful clusters for targeted interventions.  

### 1.3 Expected Outcomes
* Understand key performance drivers.  
* Identify students at risk and top performers.  
* Visualize subject-wise and demographic trends.  
* Provide recommendations for improving student support and learning strategies.  

---

## Dataset Description

### 2.1 Original Dataset Features

| Feature | Description |
| ------- | ----------- |
| StudentID | Unique student identifier |
| Name | Student name |
| Age | Student age |
| Gender | Male/Female |
| GPA | Overall GPA |
| GradeClass | Grade (A, B, C, etc.) |
| StudyTimeWeekly | Weekly study hours |
| Absences | Number of absences |
| ParentalSupport | Yes/No |
| Tutoring | Yes/No |
| Extracurricular | Yes/No |
| Sports | Participation points |
| Music | Participation points |
| Volunteering | Hours of volunteering |

### 2.2 Additional Data Features for Analysis
* Exam scores: Math, Science, English, History, CS, PE  
* Monthly attendance percentage  
* Parental involvement: PTM attendance, home study support  
* Socio-economic data: Family income, internet access  
* Behavioral data: Class participation, assignment submission  

**Dataset Sources:**  
* Kaggle – [Students Performance Dataset](https://www.kaggle.com/datasets/rabieelkharoua/students-performance-dataset)  
* CSV Data File – [Student Performance CSV](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_data%20_.csv)  

---

## Methodology & Technical Stack

### 3.1 Data Collection
* Consolidated multiple school records into a single CSV file containing demographics, academic performance, and activity metrics.

### 3.2 Data Cleaning & Preprocessing
* Removed missing or invalid values.  
* Filtered StudentID=0 or inconsistent entries.  
* Encoded categorical variables using **StringIndexer**.  

### 3.3 Feature Engineering
* Combined numeric and indexed categorical features into a **features column** for ML models.  
* Derived metrics like total extracurricular points and subject-specific GPA.  

### 3.4 Technology Stack
* **PySpark** – Scalable analytics & ML modeling  
* **Pandas** – Data wrangling & conversion  
* **Matplotlib & Seaborn** – Visualizations  
* **Scikit-learn (optional)** – Additional ML evaluation  

---

## Exploratory Data Analysis (EDA)
* Student Demographics Overview: Count by Gender, Ethnicity, GradeClass; Age distribution histograms  
* GPA Distribution Analysis: Histogram, Boxplots by Gender & Ethnicity  
* Subject-wise Performance: Boxplots for Math, Science, English; Top-performing subjects  
* Attendance & Participation Analysis: Heatmap of attendance vs GPA; StudyTimeWeekly vs GPA scatter plot  
* Parental & Socio-Economic Insights: Correlation of parental support vs GPA; Family income vs GPA scatter plots  
* Extra-Curricular Activities Analysis: Bar charts for Sports, Music, Volunteering; Cluster analysis  

---

## Predictive Analytics

### 5.1 Regression: GPA Prediction
* Linear Regression using PySpark ML  
* RMSE used for accuracy evaluation  

### 5.2 Classification: Grade Class Prediction
* Decision Tree Classifier for GradeClass prediction  
* Accuracy measured using MulticlassClassificationEvaluator  

### 5.3 Model Evaluation & Metrics

| Model | Metric | Value |
| ----- | ------ | ----- |
| Linear Regression (GPA) | RMSE | 0.2626 |
| Decision Tree (GradeClass) | Accuracy | 0.6786 |

### 5.4 Feature Importance Analysis
* Top predictors: StudyTimeWeekly, Attendance, Math/Science Scores, ParentalSupport  

---

## Advanced Analytics
* Correlation Heatmap & Pairplots for numeric features (GPA, Attendance, StudyTime, Scores)  
* K-Means Clustering (k=4): Top performers, self-learners, underperformers, at-risk students  
* Visualizing clusters: Scatter plots of GPA vs Attendance; Pie chart of cluster percentages  

---

## Results and Insights
* Top-performing students & subjects identified  
* Patterns observed by Gender, Age, and Demographics  
* Correlations between attendance, study time, and GPA  
* Actionable Recommendations: Personalized interventions, encourage balanced academics & extracurriculars, monitor trends  

---

## Graphs, Tables & Image Placeholders
1. Histogram of GPA  
2. Boxplots by Gender/Ethnicity  
3. Subject-wise performance boxplots  
4. Attendance vs GPA heatmap  
5. StudyTime vs GPA scatter plot  
6. Parental support vs GPA bar chart  
7. Feature importance horizontal bar chart  
8. Cluster scatter plots  
9. Correlation heatmap  

---

## Conclusion
* Successfully demonstrated Big Data Analytics in education  
* PySpark & Python enabled scalable analysis and visualization  
* Revealed performance patterns, key influencers, and student segmentation  
* Insights can support data-driven decision-making for educators and administrators  

---

## Future Scope
* Predict future performance using digital learning tracking  
* Integrate real-time digital learning data  
* AI-based personalized learning recommendations  
* Expand dataset with psychological and behavioral metrics  

---

## References
1. PySpark ML Documentation  
2. Matplotlib & Seaborn Libraries Documentation  
3. Kaggle Students Performance Dataset  
4. Research Papers on Educational Data Mining  

---

## Project & Resources

* 🔗 **GitHub Repository:** [Big Data Analytics Mini Project](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/tree/main)  
* 📊 **Project PPTX:** [Student Performance Analyzer PPTX](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/BDA%20Mini%20Project%20Student%20Performance%20Analyzer.pptx)  
* 📄 **Project Report PDF:** [Student Performance Report](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_Using_Pyspark.pdf)  
* 📚 **Project Documentation PDF:** [Full Documentation](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Big%20Data%20Analytics%20Mini%20Project.pdf)  
* 📁 **CSV Data File:** [Student Performance CSV](https://github.com/Devendra440/Big-Data-Analytics-Mini-Project/blob/main/7.Student_performance%20Using%20Pyspark/Student_performance_data%20_.csv)  
* 📊 **Kaggle Dataset:** [Students Performance Dataset](https://www.kaggle.com/datasets/rabieelkharoua/students-performance-dataset)  

---

## Author & Links

👨‍💻 **Author:** P. Devendra Gupta  

* 🔗 [GitHub](https://github.com/Devendra440)  
* 🔗 [LinkedIn](https://www.linkedin.com/in/pinnam-devendra-gupta-b3b306291/)  

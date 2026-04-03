# 🚖 Uber Drives Data Analysis (EDA) using Python

## 📌 Project Description

This project performs **Exploratory Data Analysis (EDA)** on the **Uber Drives Dataset** using Python.  
The goal of this project is to analyze Uber trip data to understand travel patterns, trip purposes, distances, and categories.

The project includes **data cleaning, preprocessing, visualization, and insights generation** using Python libraries.

---

## 🎯 Objectives

- Understand the dataset structure
- Clean and preprocess the data
- Analyze trip categories and purposes
- Explore distance (miles) patterns
- Visualize trends using graphs
- Generate meaningful insights from the data

---

## 📂 Dataset Information

The dataset contains information about Uber trips including:

- **START_DATE** → Trip start date and time  
- **END_DATE** → Trip end date and time  
- **CATEGORY** → Business or Personal trip  
- **START** → Starting location  
- **STOP** → Ending location  
- **MILES** → Distance traveled  
- **PURPOSE** → Purpose of the trip  

---

## 🛠️ Technologies Used

- Python 🐍  
- Jupyter Notebook  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  

---

## 📊 Exploratory Data Analysis Steps

The following steps were performed:

### 1️⃣ Data Loading
- Imported dataset using Pandas
- Viewed dataset structure

### 2️⃣ Data Cleaning
- Handled missing values
- Checked data types
- Removed unnecessary values

### 3️⃣ Data Exploration
- Checked dataset shape
- Summary statistics
- Category analysis

### 4️⃣ Data Visualization

Visualizations created:

- Category-wise trip distribution
- Purpose-wise trip analysis
- Miles distribution
- Count plots
- Bar charts

---

## 📈 Key Insights

- Most trips belong to the **Business category**
- Short-distance trips occur more frequently
- Meetings and work-related trips are common
- Some locations show higher travel frequency

---

## ▶️ How to Run This Project

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/uber-drives-eda-python.git
pip install pandas numpy matplotlib seaborn
Uber_EDA_Project.ipynb
Uber-EDA-Project/
│
├── Uber_EDA_Project.ipynb
├── uber_drives.csv
├── README.md

# 🚀 Large Scale Spark Optimization Project (PySpark)

## 📌 Overview
This project demonstrates production-level Spark optimization techniques using PySpark on a large NYC Taxi dataset. It simulates 50–200GB scale processing and focuses on improving performance through Spark tuning strategies.

The goal is to showcase how distributed data processing can be optimized using real-world techniques used in industry.

---

## ⚙️ Tech Stack
- PySpark
- Apache Spark 3.5
- Google Colab
- Parquet Dataset (NYC Taxi Data)
- Python

---

## 📊 Key Features Implemented

### 1. Large-Scale Data Processing
- NYC Yellow Taxi dataset (Parquet format)
- Dataset scaling using controlled union operations

### 2. Smart Partitioning
- Repartitioning based on `VendorID`
- Optimized parallel processing

### 3. Predicate Pushdown & Column Pruning
- Selecting only required columns
- Filtering early to reduce data scan cost

### 4. Broadcast Joins
- Efficient join optimization for small dimension tables
- Avoids expensive shuffle operations

### 5. Caching Strategy
- Cached dataset for repeated query performance improvement
- Cache vs non-cache benchmarking

### 6. Performance Benchmarking
- Execution time comparison across:
  - Full scan queries
  - Optimized queries
  - Broadcast joins

---

## 📂 Project Structure
spark-optimization-project/

├
spark_notebook.ipynb # Main Colab notebook

├
README.md # Project documentation

├
dataset_info.txt # Dataset source info


---

## 🚀 How to Run

### 1. Open Google Colab
Upload the notebook or paste code directly.

### 2. Install Dependencies
python
!pip install pyspark findspark

---

### 📊 Sample Output Insights
- Reduced execution time using optimized queries
- Significant performance gain with broadcast joins
- Faster aggregation using caching
- Efficient distributed computation using partition tuning

---

### 🎯 Learning Outcomes
- Spark performance tuning techniques
- Distributed data processing optimization
- Real-world big data engineering practices
- Query performance benchmarking

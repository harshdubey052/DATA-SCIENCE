# 📊 Student Performance Analysis

A beginner-level Data Science project that analyzes student academic performance using Python, Pandas, NumPy, Matplotlib, Seaborn, and MySQL.

The project focuses on understanding how factors such as study hours and attendance relate to students' academic performance.

---

## Project Overview

The Student Performance Analysis project uses a MySQL database to store student information and Python to retrieve, analyze, and visualize the data.

The complete workflow is:

MySQL Database → Python → Pandas → Data Analysis → Visualization → Insights

---

##  Technologies Used

- Python
- MySQL
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- VS Code

---

##  Dataset

The database contains information about students including:

| Column | Description |
|---|---|
| ID | Unique student ID |
| Name | Student name |
| Age | Student age |
| Gender | Student gender |
| Study Hours | Average hours spent studying |
| Attendance | Attendance percentage |
| Math | Mathematics marks |
| Science | Science marks |
| English | English marks |

---

## 🔄 Project Workflow

### 1. Database Creation

A MySQL database named `student_performance` is created.

A `students` table is used to store the student data.

### 2. Data Retrieval

Python connects to MySQL using:

```python
mysql.connector
# 🚀 Big Data : Real-Time Sensor Data Analysis using Spark Structured Streaming & HDFS

## 📋 Project Overview

This project is part of a Big Data practical work focused on **real-time data processing** using **Apache Spark Structured Streaming** and **HDFS**.

The objective is to process continuous sensor data streams, analyze measurements in near real-time, and store processed results in a distributed storage system.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Apache Spark | Distributed data processing |
| Spark Structured Streaming | Real-time stream processing |
| HDFS | Distributed file storage |
| Python / PySpark | Data processing |
| Hadoop | Big Data ecosystem |

---

# 📌 Objectives

This project demonstrates:

- Processing real-time sensor data
- Building streaming pipelines
- Applying transformations on streaming data
- Storing results using HDFS
- Monitoring continuous data processing

---

# ✅ Prerequisites

Required tools:

- Java
- Hadoop
- Apache Spark
- Python
- PySpark

Check installation:

```bash
java -version
spark-submit --version
hadoop version
````

---

# ⚙️ Installation

Clone repository:

```bash
git clone https://github.com/M0iem/TP4-Spark-Streaming-HDFS.git
```

Move to project folder:

```bash
cd TP4-Spark-Streaming-HDFS
```

Install Python dependency:

```bash
pip install pyspark
```

---

# 📂 Project Structure

```
TP4-Spark-Streaming-HDFS/

│
├── data/
│   └── Sensor data files
│
├── src/
│   └── Streaming processing scripts
│
├── README.md
│
└── Configuration files
```

---

# ▶️ Running the Streaming Application

Execute Spark Streaming job:

```bash
spark-submit your_script.py
```

The application will:

1. Read incoming sensor data
2. Process streams using Spark Structured Streaming
3. Apply transformations and analysis
4. Store output results in HDFS

---

# 💾 HDFS Storage

Processed data is stored in HDFS using distributed storage capabilities.

Example:

```bash
hdfs dfs -ls /
```

---

# 🎯 Concepts Covered

✅ Real-time data processing
✅ Streaming pipelines
✅ Spark Structured Streaming
✅ HDFS storage
✅ Distributed computing

---

# 👤 Author

Meriem

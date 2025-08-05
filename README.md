# Real-Time Stock Data Pipeline using Kafka, AWS, and Athena

This project demonstrates a real-time data engineering pipeline that simulates streaming stock market data using Apache Kafka, processes it via producers and consumers on AWS EC2, stores it in Amazon S3, and enables analytics via AWS Glue and Athena.

---

## 📌 Overview

This end-to-end pipeline simulates real-time stock market data and streams it using Kafka. The data is:
- Produced and consumed in real time using Python Kafka clients.
- Stored in Amazon S3 for persistence.
- Crawled by AWS Glue to create a queryable schema.
- Queried using Amazon Athena for real-time analytics.

---

## 🛠️ Technologies Used

- **Apache Kafka** (Producer & Consumer)
- **Amazon EC2** (Kafka cluster & code hosting)
- **Amazon S3** (Data lake storage)
- **AWS Glue** (Data catalog & schema crawler)
- **Amazon Athena** (Serverless querying)
- **Python** (Data simulation & Kafka integration)
- **Jupyter Notebook** (Development environment)

---

## ⚙️ Pipeline Architecture

```plaintext
Data Simulation (Jupyter Notebook)
          ↓
Kafka Producer (EC2)
          ↓
Kafka Topic (demo_stock_topic)
          ↓
Kafka Consumer (EC2)
          ↓
Raw Data to S3 (as JSON/CSV)
          ↓
Glue Crawler → AWS Data Catalog
          ↓
Athena Queries (Real-time insights)

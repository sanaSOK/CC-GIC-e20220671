# Cloud Lab 8 — Getting Started with Cost Estimation

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Tool:** AWS Pricing Calculator (`https://calculator.aws/#/`)
- **Region:** US West (Oregon) (`us-west-2`)
- **Public estimate link:** [https://calculator.aws/#/estimate?id=50937c04ef6b96bac0b1243c6ac7cfefe6b7499e](https://calculator.aws/#/estimate?id=50937c04ef6b96bac0b1243c6ac7cfefe6b7499e)
- **Date completed:** 2026-12-27

---

## 1. Added Services Overview (`My Estimate`)
Three-tier web application estimate containing Elastic Load Balancing (`LoadBalancer`), Amazon EC2 (`EC2`), and Amazon RDS for MySQL (`Database`) in **US West (Oregon)**.

![Services Added](images/01-services-added.png)

---

## 2. Service Configurations

### 2.1 Elastic Load Balancing — Application Load Balancer
- **Description:** `LoadBalancer` | **Region:** `US West (Oregon)`
- **Type:** Application Load Balancer (AWS Region), Quantity: `1`
- **LCU traffic:** `0.36 GB/hour` (EC2 targets), `100` new connections/sec, `3 minutes` avg duration, `400` requests/sec, `20` rule evaluations/request

![Load Balancer Configuration](images/02-load-balancer.png)

### 2.2 Amazon EC2
- **Description:** `EC2` | **Region:** `US West (Oregon)`
- **OS:** Linux | **Instance type:** `t4g.small` | **Pricing:** On-Demand
- **Workload:** Daily spike traffic (`Monday – Friday`, Baseline `1`, Peak `2`)
- **EBS Storage:** `General Purpose SSD (gp3)`, `30 GB`
- **Data transfer:** Inbound `Internet (free)` `50 GB/month`; Outbound `Internet` `200 GB/month`

![EC2 Configuration](images/03-ec2.png)

### 2.3 Amazon RDS for MySQL
- **Description:** `Database` | **Region:** `US West (Oregon)`
- **Configuration:** Quantity `1`, `db.m6g.large`, `Multi-AZ`
- **Storage:** `General Purpose SSD (gp2)`, `100 GB`

---

## 3. Cost Estimate Summary
![Cost Estimate Summary](images/04-summary.png)

---

## 4. CSV Export
Exported estimate saved to [`estimate.csv`](estimate.csv).

![CSV Export](images/05-csv-export.png)

---

## 5. Public Share Link
[https://calculator.aws/#/estimate?id=50937c04ef6b96bac0b1243c6ac7cfefe6b7499e](https://calculator.aws/#/estimate?id=50937c04ef6b96bac0b1243c6ac7cfefe6b7499e)

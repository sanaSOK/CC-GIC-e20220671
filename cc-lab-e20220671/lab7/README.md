# Cloud Lab 7 — Developing RESTful Microservices with API Gateway and DynamoDB

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Learner Lab user name:** `voclabs/user5623400=Sana_2`
- **Region:** `us-east-1` (N. Virginia)
- **Date completed:** 2026-12-23

---

## 1. DynamoDB Table (`Fruits`) & Initial Data

- **Table name:** `Fruits`
- **Partition key:** `Name` (`String`)
- **Sort key:** `Color` (`String`)
- **Populate script:** [`populate_table.py`](populate_table.py)

![DynamoDB Table](images/01-dynamodb-table.png)

![DynamoDB Items](images/02-dynamodb-items.png)

---

## 2. API Gateway (`FruitsAPI`) Configuration

- **API name:** `FruitsAPI` (REST API, Regional)
- **Execution role:** `LabRole` (`arn:aws:iam::001572763820:role/LabRole`)
- **Endpoints:**
  - `POST /fruit` → DynamoDB `PutItem` (with `AddFruit` model)
  - `GET /fruit/{name}?color=...` → DynamoDB `GetItem`

![API Resources](images/03-api-resources.png)

![GET Mapping Template](images/04-get-mapping-template.png)

---

## 3. Deployment (`v1`) & Testing

- **Stage:** `v1`
- **Scripts:** [`add_fruit.py`](add_fruit.py), [`get_fruit.py`](get_fruit.py)

![Stage v1 Invoke URL](images/07-stage.png)

![POST Request](images/05-post-request.png)

![GET Request](images/06-get-request.png)

---

## Clean Up

- [x] REST API `FruitsAPI` deleted.
- [x] DynamoDB table `Fruits` deleted.

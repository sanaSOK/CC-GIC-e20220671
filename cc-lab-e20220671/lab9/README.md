# Cloud Lab 9 — Getting Started with Amazon ECS

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Learner Lab user name:** `voclabs/user5623400=Sana_2`
- **Region:** `us-east-1` (N. Virginia)
- **Date completed:** 2026-12-27

---

## 1. Application Code & Container Image

- Application source: [`app/app.py`](app/app.py) (Flask app querying `ECS_CONTAINER_METADATA_URI_V4` for the task Availability Zone)
- Dockerfile: [`app/Dockerfile`](app/Dockerfile) (`python:3.9-slim`, installs `flask` and `requests`, exposes port `5000`)

---

## 2. Amazon ECR Image (`ecs-container-repo`)

Built and pushed the Docker image (`ecs-container-repo:latest`) to the private Amazon ECR repository:
- **ECR Repository URI:** `001572763820.dkr.ecr.us-east-1.amazonaws.com/ecs-container-repo`
- **Image URI:** `001572763820.dkr.ecr.us-east-1.amazonaws.com/ecs-container-repo:latest`

![ECR Image](images/01-ecr-image.png)

---

## 3. Target Group Health & ECS Service

- **ECS Cluster:** `ecs-demo-cluster` (AWS Fargate)
- **Task Definition:** `ecs-demo-task` (`0.5 vCPU`, `1 GB`, `LabRole`, container `ecs-demo-container` on port `5000`)
- **ECS Service:** `ecs-demo-service` (Desired: `2`, Running: `2` across `us-east-1a` and `us-east-1b`)
- **Target Group:** `ecs-target-group` (Target type: `IP addresses`, port `5000`)

![Target Group Health](images/02-target-health.png)

![ECS Service](images/03-ecs-service.png)

---

## 4. Application Load Balancer (`ecs-demo-alb`) & Multi-AZ Verification

- **ALB:** `ecs-demo-alb` (Internet-facing, Security Group `alb-sg`, subnets `us-east-1a` & `us-east-1b`)
- **Task Security Group:** `ecs-task-sg` (allows TCP `5000` only from `alb-sg`)

![Load Balancer](images/04-load-balancer.png)

![App Response Zone A](images/05-app-zone-a.png)

![App Response Zone B](images/06-app-zone-b.png)

---

## Clean Up

- [x] ECS service `ecs-demo-service` (force delete) and cluster `ecs-demo-cluster` deleted.
- [x] Load balancer `ecs-demo-alb` and target group `ecs-target-group` deleted.
- [x] Build environment (`ecs-demo-ide` / EC2 build instance) deleted/terminated.
- [x] ECR repository `ecs-container-repo` deleted.
- [x] Security groups `ecs-task-sg` and `alb-sg` deleted.

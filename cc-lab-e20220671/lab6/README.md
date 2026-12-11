# Cloud Lab 6 — Processing Amazon S3 Events Using AWS Lambda

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Learner Lab user name:** `voclabs/user5623400=Sana_2`
- **Region:** `us-east-1` (N. Virginia)
- **Date completed:** 2026-12-11

---

## 1. Lambda Function (`educative-lambda-function`)

- **Runtime:** Python 3.12 (`x86_64`)
- **Execution role:** `LabRole`
- **Trigger:** S3 `PUT` event on `my-bucket-001572763820`
- **Code:** [`lambda_function.py`](lambda_function.py)

## 2. S3 Organized Bucket

Uploaded files (one at a time, without spaces) were automatically moved by `educative-lambda-function` into folders matching each file extension (e.g., `png/`).

![S3 organized folders](images/01-s3-organized.png)

## 3. CloudWatch Logs

CloudWatch Log events showing `We have ... file(s).` output and timestamps for each upload trigger.

![CloudWatch logs](images/02-cloudwatch-logs.png)

## Clean Up

- [x] Lambda function `educative-lambda-function` deleted.
- [x] S3 bucket `my-bucket-001572763820` emptied and deleted.

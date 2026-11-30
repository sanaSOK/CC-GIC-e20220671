# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Learner Lab user name:** `voclabs/user5623400=Sana_2`
- **Bucket name:** `clab-datastore-sana2`
- **Date completed:** 2026-11-30

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). The `Resource` line (`"Resource": "arn:aws:s3:::YOUR_BUCKET_NAME/public/*"`) limits public `s3:GetObject` access strictly to objects inside the `public/` folder prefix, keeping all other objects and root-level objects private.

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. **You turned off parts of Block Public Access for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?**
   - Turning off the bucket-policy Block Public Access settings ("Block public access to buckets and objects granted through *new* public bucket or access point policies" and "Block public and cross-account access to buckets and objects through *any* public bucket or access point policies") is required so AWS S3 allows attaching a bucket policy with `"Principal": "*"`.
   - Objects outside `public/` remain safe because S3 denies all access by default, and the bucket policy's `Resource` ARN (`arn:aws:s3:::<bucket-name>/public/*`) grants `s3:GetObject` **only** to the `public/` prefix.

2. **What is a noncurrent version? Give an example from your own test.**
   - When Bucket Versioning is enabled and an existing object is overwritten (e.g., uploading a new `index.html` with the same key) or deleted, S3 keeps the previous version of that object as a **noncurrent version** while the newly uploaded file becomes the **current version**.

3. **Why move noncurrent versions to S3 Standard-IA instead of deleting them?**
   - Moving noncurrent versions to **S3 Standard-IA** (Infrequent Access) retains historical backups for rollback, auditing, or compliance while significantly reducing storage costs compared to S3 Standard, without permanently losing previous data.

## Clean up

- [ ] All object versions deleted and the bucket deleted.

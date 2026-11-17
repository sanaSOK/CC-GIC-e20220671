# Cloud Computing - Lab 3: AWS Storage (S3, EBS, and EFS)

- **Student ID**: e20220671
- **Course**: Cloud Computing

---

## 1. Amazon S3 — Simple Storage Service

### 1.1 S3 Bucket List
Created an S3 bucket with public access configured for static website hosting.

![S3 Bucket List](images/01-s3-bucket-list.png)

### 1.2 S3 Objects
Uploaded website files (such as `index.html`) into the S3 bucket.

![S3 Objects](images/02-s3-objects.png)

### 1.3 Static Website Hosting
Verified the static website in a web browser using the S3 bucket website endpoint.

![S3 Website](images/03-s3-website.png)

---

## 2. Amazon EBS — Elastic Block Store

### 2.1 EBS Volumes
Created an EBS volume and attached it to the first EC2 instance.

![EBS Volumes](images/04-ebs-volumes.png)

### 2.2 Mounting & Verifying Volume (`lsblk`)
Verified the attached EBS volume on the first EC2 instance using `lsblk`, formatted it, mounted it, and wrote test data.

```bash
lsblk
```

![EBS lsblk](images/05-ebs-lsblk.png)

### 2.3 Reattaching to Second Instance
Detached the EBS volume from the first instance, attached and mounted it on a second EC2 instance, and verified that the persisted data is still present.

![EBS Second Instance](images/06-ebs-second-instance.png)

---

## 3. Amazon EFS — Elastic File System

### 3.1 EFS File System
Created an Amazon EFS file system and configured mount targets and security groups.

![EFS File System](images/07-efs-file-system.png)

### 3.2 Writing Data from Instance 1
Mounted the EFS file system on the first EC2 instance and wrote a file to the shared mount point.

![EFS Write](images/08-efs-write.png)

### 3.3 Reading Data from Instance 2
Mounted the same EFS file system on the second EC2 instance and verified that the file written by the first instance is immediately accessible.

![EFS Read](images/09-efs-read.png)

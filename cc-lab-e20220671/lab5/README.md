# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** SOK Sana
- **Student ID:** e20220671
- **Learner Lab user name:** `voclabs/user5623400=Sana_2`
- **Date completed:** 2026-11-30

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

None encountered.

---

## Questions

1. **Signup writes to the Aurora writer endpoint and login reads from the reader endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?**
   - When an Aurora cluster has no read replicas, the **reader endpoint** automatically resolves to the **single primary (writer) DB instance** in the cluster. Therefore, both read (`/login`, `/all`) and write (`/signup`) queries are handled by that same primary instance, so the application continues to work normally.

2. **A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?**
   - **RDS (`user_post`)** stores the structured mapping between the post ID (`id`) and the author (`username`).
   - **DynamoDB (`posts`)** stores the flexible post content (`post_id`, `title`, `content`, and optional `media` S3 URL).
   - `/get_posts` queries `SELECT id, username FROM user_post` from RDS, loops over each row, calls `table.get_item(Key={'post_id': post_id})` on DynamoDB, attaches `username` to the DynamoDB item, and returns the combined list.

3. **The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?**
   - Both posts will generate the exact same `id` (`username + HH:MM:SS`). Because `id` is the `PRIMARY KEY` in RDS `user_post`, the `INSERT INTO user_post` will fail with a duplicate primary key error (causing a `500` error), and even if it reached DynamoDB, `put_item` with the same `post_id` partition key would overwrite the existing item.

4. **Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?**
   - Post data is semi-structured and can vary from post to post (for example, some posts include an optional `media` URL while others do not). DynamoDB's schemaless NoSQL model handles varying attributes per item cleanly without requiring `NULL` columns or schema migrations.

5. **The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.**
   - **Plaintext passwords in `users`**: Anyone who gains read access to the database, backups, or logs can immediately read every user's password and compromise their accounts (especially if users reuse passwords). Passwords should be hashed with a strong salted algorithm (e.g., bcrypt/Argon2).
   - **Publicly readable S3 bucket (`Principal: "*"`, `s3:GetObject`)**: Any user on the internet who discovers or guesses an object key/URL can download all uploaded media files without authentication, risking unauthorized access or data leakage if sensitive files are uploaded.

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.

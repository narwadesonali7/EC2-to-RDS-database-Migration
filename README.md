# Migration of Database in EC2 instance to RDS Database :

This document explains **how to migrate a MariaDB database from an EC2 instance to Amazon RDS** using a **dump-based migration**. The steps are simple, practical, and **interview‑ready**.

---

![ec2-user](./migra-pg/architec.jpg)

## Project Overview

* **Source**: MariaDB running on EC2
* **Target**: Amazon RDS (MariaDB)
* **Migration Method**: `mysqldump` (export) + `mysql` (import)

---

## Step 1: Create RDS MariaDB Instance

![ec2-user](./migra-pg/create-db-1.png)

1. Open **AWS Console → RDS → Create database**

2. Choose **Database creation method** → Full configuration

![ec2-user](./migra-pg/2.png)

3. Select **Engine** → MariaDB

![ec2-user](./migra-pg/3.png)

4. Select **Template** → Sandbox (Free Tier)

![ec2-user](./migra-pg/4.png)

5. Set credentials:

   * Master username: `admin`
   * Password: (create or auto-generate)

![ec2-user](./migra-pg/5.png)

6. In **Additional configuration**:

   * Initial database name: `RDSdb`

![ec2-user](./migra-pg/6.png)

7. Save the password securely

![ec2-user](./migra-pg/save-ps-8.png)

8. create database RDSdb

9. Create the RDS instance

![ec2-user](./migra-pg/7.png)


---

## Step 2: Configure Security Group

Attach a security group to RDS that allows:

* **Inbound rule**: MySQL / MariaDB
* **Port**: `3306`
* **Source**: EC2 instance security group or EC2 public IP

This allows EC2 to connect to RDS.

---

## Step 3: Connect to EC2 Instance

```bash
ssh -i key.pem ec2-user@<EC2-PUBLIC-IP>
```

---

## Step 4: Install MariaDB on EC2

```bash
sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
```

Verify:

```bash
systemctl status mariadb
```

---

## Step 5: Create Source Database on EC2

Login to MariaDB:

```bash
mysql -u root -p
```

(Optional) Change root password:

```sql
ALTER USER 'root'@'localhost' IDENTIFIED BY 'root';
```

Create database and table:

```sql
CREATE DATABASE insta;
USE insta;

CREATE TABLE users (
  user_id INT PRIMARY KEY AUTO_INCREMENT,
  username VARCHAR(20),
  useremail VARCHAR(20),
  userpassword VARCHAR(20)
);
```

Insert sample data:

```sql
INSERT INTO users(username, useremail, userpassword) VALUES
('sonali','sonali@gmail.com','sonali@123'),
('siya','siya@gmail.com','siya@123'),
('sita','sita@gmail.com','sita@123'),
('sara','sara@gmail.com','sara@123');
```

Exit:

```sql
exit;
```

---

## Step 6: Test Connection to RDS from EC2

```bash
mysql -h database-1.c8lo644auj93.us-east-1.rds.amazonaws.com -u admin -p
```

If login works, exit:

```sql
exit;
```

---

## Step 7: Export Database from EC2 (Dump)

Run this on EC2:

```bash
mysqldump -u root -p insta > insta.sql
```

Verify dump file:

```bash
ls -lh insta.sql
head insta.sql
```

---

## Step 8: Import Dump into RDS (Migration)

```bash
mysql -h database-1.c8lo644auj93.us-east-1.rds.amazonaws.com -u admin -p RDSdb < insta.sql
```

This command migrates all tables and data into RDS.

---

## Step 9: Verify Migration on RDS

```bash
mysql -h database-1.c8lo644auj93.us-east-1.rds.amazonaws.com -u admin -p RDSdb
```

```sql
SHOW TABLES;
SELECT * FROM users;
```
---


Migration completed successfully


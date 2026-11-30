# Cloud Lab 5 — AWS Database Lab

| Item | Details |
|---|---|
| Student | VICHETH SOKHSEDTHA |
| Student ID | e20221549 |
| Lab environment | AWS Academy Learner Lab (`voclabs/user5623390`) |
| Region | US East (N. Virginia) `us-east-1` |
| Date | 30 November 2026 |
| Technologies | Amazon EC2, Amazon S3, Amazon RDS for MySQL, Amazon Aurora MySQL, Amazon DynamoDB |

## Objective

Deploy a simple social media web application (Vite frontend + FastAPI backend) on an Amazon EC2 instance and connect it to three different AWS database services and one storage service:

| Service | Resource name | Purpose in the app |
|---|---|---|
| Amazon Aurora MySQL | `aws-dbo-aurora` | `users` table: email (primary key), username, password — used by **sign up** (writer endpoint) and **sign in** (reader endpoint) |
| Amazon RDS for MySQL | `aws-dbo-sql` | `user_post` table: post `id` (username + timestamp) and `username` |
| Amazon DynamoDB | `posts` | Post details: `post_id` (partition key), `title`, `content`, optional `media` URL |
| Amazon S3 | `clab-imagestore-vichethsokhsedtha2026` | Stores media files attached to posts |
| Amazon EC2 | `aws-database-options-lab-instance` | Hosts the frontend (port `5173`) and backend (port `8000`) |

## 1. Create a Security Group

I created `aws-database-options-security-group` in the default VPC with three inbound rules: SSH (22), Custom TCP 8000 (backend) and Custom TCP 5173 (frontend), all from `0.0.0.0/0`. The default outbound rule (all traffic) was kept.

![Security group inbound and outbound rules](01-security-group.png)

## 2. Launch an EC2 Instance

I launched `aws-database-options-lab-instance` with Ubuntu Server 24.04 LTS, `t2.micro`, an 8 GiB gp3 volume, no key pair, and the security group above. The user data script installed MySQL client, Node.js 20, npm, Python venv, cloned the `DatabaseOptions` repository and installed the frontend and backend dependencies.

![EC2 instance running with the security group attached](02-ec2-running.png)

## 3. Create an S3 Bucket

I created the bucket `clab-imagestore-vichethsokhsedtha2026`, turned **Block all public access** off, and added a bucket policy that allows `s3:GetObject` on `arn:aws:s3:::clab-imagestore-vichethsokhsedtha2026/*` so uploaded images can be displayed in the app.

![S3 bucket permissions and bucket policy](03-s3-bucket.png)

## 4. Create an RDS DB Instance

I created the MySQL DB instance `aws-dbo-sql` (Dev/Test, Single-AZ, `db.t4g.small`, gp2 20 GiB, initial database `educative_db`, Enhanced Monitoring disabled) and connected it to the EC2 instance with a new security group `DatabaseSG`.

![RDS instance available with its endpoint](04-rds-sql.png)

From the EC2 terminal I connected with `mysql -h <RDS endpoint> -P 3306 -u admin -p` and created the table:

```sql
USE educative_db;
CREATE TABLE user_post (
    id VARCHAR(255) PRIMARY KEY,
    username VARCHAR(255)
);
```

## 5. Create an Aurora DB Cluster

I created the Aurora MySQL cluster `aws-dbo-aurora` (Dev/Test, provisioned, `db.t4g.medium`, Aurora Standard storage, no replica, initial database `educative_db`, Enhanced Monitoring disabled) connected to the EC2 instance. The cluster provides a **writer** endpoint and a **reader** endpoint.

![Aurora cluster available with writer and reader endpoints](05-aurora-cluster.png)

From the EC2 terminal I connected to the writer endpoint and created the table:

```sql
USE educative_db;
CREATE TABLE users (
    email VARCHAR(255) PRIMARY KEY,
    username VARCHAR(255),
    password VARCHAR(255)
);
```

## 6. Create a DynamoDB Table

I created the table `posts` with partition key `post_id` (String) and default settings.

![DynamoDB posts table active](06-dynamodb-table.png)

## 7. Configure and Start the Application

1. In `/DatabaseOptions/socialmedia/src/Pages/axiosConfig.js` I set `baseURL` to `http://32.197.207.225:8000` (the EC2 public IP).
2. In `/DatabaseOptions/backend.py` I set the Aurora writer/reader endpoints, the RDS endpoint, the database passwords, the Learner Lab AWS credentials and the S3 bucket name. *(Passwords and keys are not included in this report.)*
3. I started the application:

```bash
cd /DatabaseOptions && source venv/bin/activate
cd /DatabaseOptions/socialmedia && npm start
```

Both servers started: Vite on port `5173` and Uvicorn (FastAPI) on port `8000`.

![Application started in the EC2 terminal](07-app-start.png)

The application is reachable at `http://32.197.207.225:5173`:

![Application open in the browser](08-app-browser.png)

## 8. Test the Application

- **Sign up** → `POST /signup 201 Created` (row inserted into Aurora `users` through the writer endpoint)
- **Sign in** → `POST /login 200 OK` (user read from Aurora through the reader endpoint)
- **Create a post** → `POST /create_post 201 Created` (row in RDS `user_post`, item in DynamoDB `posts`, media in S3)
- **Load posts** → `GET /get_posts 200 OK` (IDs read from RDS, details read from DynamoDB)

![Sign-in page and a sample post](10-signup-post.png)

## 9. Final Infrastructure

![Final infrastructure: security group, EC2, S3, DynamoDB, RDS and Aurora](09-final-infrastructure.png)

## Errors and troubleshooting

### Error 1 — RDS instance class and Performance Insights

My first RDS instance was created as `db.t4g.medium` instead of the required `db.t4g.small`. When I tried to modify it to `db.t4g.small`, the request failed with **"Performance Insights not supported for this configuration, please disable this feature."**

**Fix:** I deleted the instance (without a final snapshot) and recreated `aws-dbo-sql` with `db.t4g.small`, making sure that Performance Insights and Enhanced Monitoring were disabled. The new instance became *Available* with class `db.t4g.small`.

### Error 2 — Wrong public IP in `axiosConfig.js`

The application started, but `axiosConfig.js` contained `32.197.207.255` instead of the real public IP `32.197.207.225`, so the frontend would call the wrong backend address.

**Fix:** I stopped the app, corrected the IP with `nano`, and started the app again.

### Error 3 — `InvalidAccessKeyId` when creating a post

Sign up and sign in worked, but creating a post returned `500 Internal Server Error` with **"InvalidAccessKeyId … The AWS Access Key Id you provided does not exist in our records"** and **"The security token included in the request is invalid."**

**Cause:** I had copied the full lines from *AWS Details → AWS CLI* (for example `aws_access_key_id=ASIA…`) instead of only the values, and a stray `P` from the placeholder remained in front of the secret key. Checking the value lengths showed `aws_ 38 63 774` instead of `ASIA 20 40 …`.

**Fix:** I removed the prefixes with `sed`, verified the credentials with `sts get-caller-identity`, and deleted the half-saved row from `user_post` (it had been written to RDS but not to DynamoDB, which made `/get_posts` fail). After restarting, `POST /create_post` returned `201 Created` and `GET /get_posts` returned `200 OK`.

### Note — Login returned 401 before sign up

My first login attempt returned `401 Unauthorized` because no user had been created yet. This confirmed that the backend could reach Aurora; after signing up, login returned `200 OK`.

## Conclusion

In this lab I deployed a social media application on EC2 and connected it to three database services, each chosen for a different type of data: Aurora MySQL for structured user accounts (using separate writer and reader endpoints), RDS MySQL for the user–post relationship, and DynamoDB for flexible post content, with S3 for media files. I also learned to troubleshoot Learner Lab restrictions (instance classes, Performance Insights, Enhanced Monitoring), to verify AWS credentials before running an application, and to keep passwords and keys out of reports and screenshots.
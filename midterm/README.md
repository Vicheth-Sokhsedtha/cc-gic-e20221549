# Midterm Practical Exam — Variant 7 (Golden AMI Web Fleet with Target-Tracking Scaling)

- **Student name:** Vicheth Sokhsedtha
- **Student ID:** e20221549
- **Learner Lab user name:** voclabs/user5623390=VICHETH_SOKHSEDTHA
- **Date completed:** 4/12/2026

## 1. Custom VPC & Routing
![scale-vpc subnets and public route table](images/01-scale-vpc-routing.png)

## 2. Golden AMI
![golden-web-v1 available, builder terminated](images/02-golden-ami-available.png)

## 3. Launch Template
![golden-lt details](images/03-golden-lt-details.png)

## 4. Security Group Chaining
![app-sg allows HTTP from lb-sg only](images/04-app-sg-chained.png)

## 5. Target-Tracking Policy
![cpu50-policy on golden-asg](images/05-cpu50-policy.png)

## 6. Load Test & Scale-Out
![CPU load and AlarmHigh in alarm](images/06-load-alarm-firing.png)
![Scale-out activity and two healthy targets](images/07-scale-out-healthy.png)

## 7. Page Through the Load Balancer
![Golden AMI page through golden-alb](images/08-alb-golden-page.png)

## 8. README Question
**Started but not enabled — what happens at scale-out, and why (1–3 sentences):**
If `httpd` had only been started but not enabled on `ami-builder`, every new instance that `golden-asg` launched from `golden-web-v1` would boot with Apache stopped, so nothing would answer on port 80, the ALB health checks would fail, and the ASG would keep terminating and replacing those unhealthy instances instead of adding real capacity. This is because `systemctl start` only runs the service in the current session and an AMI saves the disk, not running processes; only `systemctl enable` writes the boot-time setting to disk, so the service starts automatically on every new server.

## Clean-Up Confirmation
- [x] `golden-asg`, `golden-lt`, `golden-alb`, `golden-tg`, AMI `golden-web-v1` (deregistered) and its snapshot, `app-sg`, `lb-sg`, `scale-igw`, and `scale-vpc` deleted.
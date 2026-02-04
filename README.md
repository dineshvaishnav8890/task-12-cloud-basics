# DevOps Internship – Task 12  
## Cloud Basics Using AWS Free Tier

### 📌 Objective
To understand cloud fundamentals by launching and managing an AWS EC2 instance using the Free Tier.

---

## 🛠 Tools Used
- AWS EC2 (Free Tier)
- Amazon Linux 2
- Apache HTTP Server
- SSH

---

## 🚀 Steps Performed

### 1️⃣ EC2 Instance Creation
- Created AWS Free Tier account
- Launched Amazon Linux 2 (t2.micro)
- Generated key pair for secure access

### 2️⃣ Security Configuration
- Allowed SSH (22) for login
- Allowed HTTP (80) for web access

### 3️⃣ SSH Connection
```bash
ssh -i task12-key.pem ec2-user@<PUBLIC-IP>





Access Application via Browser

Open browser:

http://<PUBLIC-IP>


✅ You should see your web page
📸 Deliverable #2: EC2 instance + website screenshot






Cloud Architecture (Simple)
User Browser
     |
Public IP
     |
EC2 Instance
     |
Apache Web Server







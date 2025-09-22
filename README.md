# ☁️ 3-Tier Architecture on AWS  

This project demonstrates the deployment of a **3-Tier Architecture** on **Amazon Web Services (AWS)** with a focus on **scalability, availability, and security**.  

The architecture separates the application into three layers: **Presentation, Application, and Data**, ensuring modularity and high availability.

---

## 🏗️ Architecture Overview  

### 🔹 Tier 1 – Presentation Layer  
- **Amazon EC2** instances in an **Auto Scaling Group**  
- **IAM Role** for secure access to AWS resources  
- **Application Load Balancer (ALB)** to distribute traffic across instances  

### 🔹 Tier 2 – Application Layer  
- **Amazon EC2** instances in an **Auto Scaling Group**  
- Running **Node.js + Nginx + PM2** for application hosting and process management  
- **Amazon Machine Images (AMIs)** & **Launch Templates** for scaling new instances  
- **Elastic Load Balancer (ELB)** for balancing app requests  
- **Amazon S3** for storing application code  

### 🔹 Tier 3 – Data Layer  
- **Amazon RDS (MySQL)** for structured database management  
- **Amazon S3** for backups and object storage  

---

## ⚙️ Key Features  
✅ Highly Available using **Auto Scaling & Load Balancers**  
✅ Secure using **IAM Roles & Private Subnets**  
✅ Scalable architecture with **AMIs & Launch Templates**  
✅ Fault-tolerant storage with **Amazon RDS (MySQL)**  
✅ Backup & object storage with **Amazon S3**  

---

## 📂 Project Workflow  
1. **User Request** → Hits **ALB** in Presentation Layer  
2. **ALB** routes traffic → **Application Layer (Node.js + Nginx)**  
3. Application interacts with **MySQL Database** in **RDS**  
4. Static files and backups → stored in **Amazon S3**  

---


## 🚀 How to Deploy  
1. Launch EC2 Auto Scaling Group for Presentation Layer.  
2. Configure Application Layer EC2 instances with Node.js, Nginx, and PM2.  
3. Use AMIs & Launch Templates for scaling application servers.  
4. Create RDS MySQL instance in private subnet.  
5. Store backups and static content in S3.  
6. Configure ALB & ELB for routing traffic across layers.  

---

## 🛠️ Tech Stack  
- **AWS EC2** (Auto Scaling Groups)  
- **AWS IAM**  
- **AWS Application Load Balancer (ALB)**  
- **AWS Elastic Load Balancer (ELB)**  
- **AWS RDS (MySQL)**  
- **Amazon S3**  
- **Node.js + Nginx + PM2**  

---

⭐ *If you found this project helpful, give it a star on GitHub!*  

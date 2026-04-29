# 🚀 MySQL Backup & Restore using Kubernetes Jobs

## 📌 Project Overview

This project demonstrates how to perform **MySQL database backup and restore using Kubernetes Jobs**.

We deploy MySQL using a **Deployment**, expose it using a **Service**, and then use:
- **Job (Backup)** → to take database backup  
- **Job (Restore)** → to restore database from backup  

Backup is stored on the node using **hostPath volume**.

---

## 🧠 What is a Kubernetes Job?

A **Job** in Kubernetes is used to run a task **once and complete successfully**.

### 🔑 Features:
- Runs **one-time tasks**
- Retries automatically if it fails
- Ensures task completion
- Used for **backup, migration, batch processing**

---

## 🎯 Use Case

- Database backup before deployment  
- Disaster recovery  
- Data migration  
- Batch processing tasks  

---

## 🏗️ Architecture

```
MySQL Deployment → Service
        ↓
   Backup Job (mysqldump)
        ↓
   HostPath Storage (/opt/mysql-backups)
        ↓
   Restore Job (mysql client)
```

---

## ⚙️ Tech Stack

- Kubernetes
- MySQL 8.0
- kubectl
- Linux (hostPath storage)

---

## 📂 Project Structure

```
.
├── mysql.yaml
├── backup-job.yaml
├── restore-job.yaml
└── README.md
```

---

## 🚀 Step-by-Step Setup

### 🔹 1. Deploy MySQL

```bash
kubectl apply -f mysql.yaml
```

---

### 🔹 2. Create Database

```bash
kubectl exec -it <mysql-pod> -- mysql -u root -pcentos
```

```sql
CREATE DATABASE unnati;
USE unnati;

CREATE TABLE student (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50)
);

INSERT INTO student (name) VALUES ('Rahul'), ('Amit'), ('Chintamani');
```

---

### 🔹 3. Run Backup Job

```bash
kubectl apply -f backup-job.yaml
```

Check logs:

```bash
kubectl logs job/mysql-backup-job
```

---

### 🔹 4. Verify Backup

```bash
cat /opt/mysql-backups/unnati.sql
```

---

### 🔹 5. Run Restore Job

```bash
kubectl apply -f restore-job.yaml
```

---

### 🔹 6. Verify Restore

```bash
kubectl exec -it <mysql-pod> -- mysql -u root -pcentos
```

```sql
USE unnati;
SELECT * FROM student;
```

---

## 🔥 Key Concepts

| Concept | Description |
|--------|------------|
| Deployment | Runs MySQL |
| Service | Connects jobs to MySQL |
| Job (Backup) | Takes DB backup |
| Job (Restore) | Restores DB |
| hostPath | Stores backup on node |
| mysqldump | Export database |
| mysql client | Import database |

---

## ⚠️ Limitations

- `hostPath` is **not production-safe**
- Data is tied to a single node
- No secure password management

---

## 🚀 Future Improvements

- Use **PersistentVolume (PV + PVC)**  
- Store backups in **AWS S3 / GCS**  
- Use **CronJob for automatic backup**  
- Use **Kubernetes Secrets** for passwords  
- Add **backup compression (gzip)**  

---

## 🎯 Learning Outcome

- Learned how to use **Kubernetes Jobs**
- Understood **backup & restore workflow**
- Hands-on with **kubectl & YAML**
- Built a real-world DevOps use case

---

## 👨‍💻 Author

**Chintamani Tare**  
DevOps & Cloud Enthusiast 🚀  

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and share it!

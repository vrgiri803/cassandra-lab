# 🚀 Cassandra DevOps Lab with Docker

## 📖 Overview

This project provides a hands-on Apache Cassandra environment running in Docker for learning and practicing:

* Cassandra Administration
* CQL (Cassandra Query Language)
* Data Modeling
* Backup & Restore Operations
* Authentication & Authorization
* SSTable Management
* Monitoring with Prometheus & Grafana
* DevOps Operational Tasks

---

# 🏗️ Architecture

```text
+-------------------+
|     Grafana       |
|   Port: 3000      |
+---------+---------+
          |
          v
+-------------------+
|   Prometheus      |
|   Port: 9090      |
+---------+---------+
          |
          v
+-------------------+
|    Cassandra      |
|   Port: 9042      |
+-------------------+
```

---

# 📋 Prerequisites

* Docker Desktop
* Docker Compose
* Git
* Minimum 4 GB RAM available for Docker

Verify installation:

```bash
docker --version
docker compose version
```

---

# 📁 Project Structure

```text
cassandra-lab/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
├── backup/
├── scripts/
└── README.md
```

---

# 🚀 Starting the Environment

## Clone Repository

```bash
git clone <repository-url>
cd cassandra-lab
```

## Start Services

```bash
docker compose up -d
```

## Verify Containers

```bash
docker ps
```

Expected containers:

```text
cassandra
prometheus
grafana
```

---

# 🌐 Access Services

## Cassandra

```bash
docker exec -it cassandra cqlsh
```

## Prometheus

```text
http://localhost:9090
```

## Grafana

```text
http://localhost:3000
```

Default Credentials:

```text
Username: admin
Password: admin
```

---

# 🗄️ Cassandra Fundamentals

## Keyspace (Database)

Equivalent to a database in relational systems.

### Create Keyspace

```sql
CREATE KEYSPACE devops
WITH replication = {
  'class': 'SimpleStrategy',
  'replication_factor': 1
};
```

### Use Keyspace

```sql
USE devops;
```

---

## 📋 Table

### Create Table

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  name TEXT,
  age INT,
  city TEXT
);
```

---

## ✍️ Insert Data

```sql
INSERT INTO users (id,name,age,city)
VALUES (uuid(),'John',25,'New York');
```

---

## 🔍 Read Data

```sql
SELECT * FROM users;
```

---

## 🔢 Count Records

```sql
SELECT COUNT(*) FROM users;
```

---

## ✏️ Update Data

```sql
UPDATE users
SET age = 26
WHERE id = <uuid>;
```

---

## ❌ Delete Data

```sql
DELETE FROM users
WHERE id = <uuid>;
```

---

# 🧠 Cassandra Data Modeling

Cassandra is a query-driven database.

Avoid:

```sql
SELECT * FROM users
WHERE city='New York';
```

Error:

```text
Cannot execute this query as it might involve data filtering
```

Instead create a query-specific table.

## Create Query-Optimized Table

```sql
CREATE TABLE users_by_city (
  city TEXT,
  id UUID,
  name TEXT,
  age INT,
  PRIMARY KEY (city,id)
);
```

## Query Efficiently

```sql
SELECT *
FROM users_by_city
WHERE city='New York';
```

---

# 💾 Backup and Restore

## Create Snapshot

```bash
docker exec cassandra nodetool snapshot devops
```

## List Snapshots

```bash
docker exec cassandra nodetool listsnapshots
```

## Locate Snapshot

```bash
docker exec -it cassandra bash
```

Example:

```text
/var/lib/cassandra/data/devops/users-<table-id>/snapshots/
```

---

## Copy Backup to Host

```bash
docker cp cassandra:/var/lib/cassandra/data ./backup
```

---

## Verify SSTables

```bash
find backup -name "*.db"
```

Expected:

```text
*-Data.db
*-Index.db
*-Summary.db
*-Statistics.db
```

---

# 🔄 Restore Operations

## Locate Snapshot Directory

```bash
find /var/lib/cassandra/data/devops -type d
```

## Import SSTables (Cassandra 5)

```bash
docker exec -it cassandra nodetool import \
devops \
users \
/path/to/snapshot-directory
```

Example:

```bash
docker exec -it cassandra nodetool import \
devops \
users \
/var/lib/cassandra/data/devops/users-180093a05be711f1be2dc93a275f058f/snapshots/1780118803471
```

---

# ⚙️ Cassandra Administration

## Cluster Status

```bash
docker exec -it cassandra nodetool status
```

## Table Statistics

```bash
docker exec -it cassandra nodetool tablestats devops.users
```

## Verify SSTables

```bash
docker exec -it cassandra nodetool verify devops users
```

## List Snapshots

```bash
docker exec -it cassandra nodetool listsnapshots
```

## Describe Schema

```sql
DESCRIBE KEYSPACES;
DESCRIBE TABLES;
DESCRIBE TABLE users;
```

---

# 🔐 Security Concepts

## Authentication

```text
AllowAllAuthenticator
PasswordAuthenticator
```

## Authorization

```text
AllowAllAuthorizer
CassandraAuthorizer
```

## List Roles

```sql
LIST ROLES;
```

## Create User

```sql
CREATE ROLE appuser
WITH LOGIN = true
AND PASSWORD = 'App@123';
```

## Grant Permissions

```sql
GRANT SELECT ON KEYSPACE devops TO appuser;
```

---

# 📊 Monitoring

## Prometheus

Verify Targets:

```text
http://localhost:9090/targets
```

## Grafana Dashboard Ideas

* JVM Heap Usage
* Read Latency
* Write Latency
* Pending Compactions
* Disk Utilization
* Node Availability
* Client Connections

---

# 🛠️ Troubleshooting

## Cassandra Container Not Starting

```bash
docker logs cassandra
```

## Port Already in Use

```bash
lsof -i :9042
```

or

```bash
lsof -i :7000
```

## Verify Containers

```bash
docker ps -a
```

## Check Docker Compose Configuration

```bash
docker compose config
```

---

# 🎯 Learning Objectives

After completing this lab, you will understand:

* Cassandra Architecture
* Keyspaces and Tables
* Data Modeling Principles
* CRUD Operations
* Snapshot Backup Strategy
* SSTable Import and Recovery
* Monitoring Concepts
* Authentication & Authorization
* Cassandra Operational Troubleshooting

---

# 🚀 Future Enhancements

* Multi-Node Cassandra Cluster
* Replication Factor Testing
* Consistency Level Demonstrations
* TLS Encryption
* JMX Exporter Integration
* Automated Backup Scripts
* Kubernetes Deployment
* AWS EKS Deployment
* AWS S3 Backup Integration

---

# 👨‍💻 Author

**DevOps Cassandra Learning Lab**

Built for hands-on Cassandra administration, monitoring, backup/recovery, security, and production operations practice.

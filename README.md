# AWS Services Overview: Core Cloud Infrastructure

This module provides a high-level architectural overview of core AWS services. It breaks down compute options, storage paradigms, database layers, caching strategies, global content delivery, and foundational networking.

---

## 1. Scope of AWS Services: Regional vs. Global

AWS services are architected to operate at either a regional boundary or a global scale:
* **Regional Services:** Bound to a specific geographic AWS Region (e.g., `us-east-1`, `ap-south-1`). Data and resources do not naturally leave the region unless explicitly replicated.
* **Global Services:** Managed centrally across a single global control plane. They operate across all global AWS infrastructure simultaneously.

---

## 2. Compute Services

### EC2 (Elastic Compute Cloud)
* **Service Scope:** **Regional Service**
* **Definition:** Virtual machines (Instances) in the cloud where you retain full control over provisioning, configurations, OS deployment, and maintenance.

### Elastic Load Balancer (ELB)
* **Service Scope:** Created at the **Regional Level** (does not belong to a single Availability Zone).
* **Definition:** A fully managed traffic distribution service managed entirely by AWS to ensure High Availability (HA), scalability, and performance.
* **Key Behavior:** Traffic maps to the ELB via its **DNS Name (URL)**. Administrators cannot log directly into an ELB instance like an EC2 server.

### AWS Elastic Beanstalk (PaaS)
* **Definition:** A Platform-as-a-Service (PaaS) layer designed for rapid application deployment. 
* **Key Behavior:** You upload application code (Java, Python, Tomcat, Docker, etc.) and supply basic configurations. While Beanstalk handles provisioning and autoscaling on your behalf, the underlying backbone is composed of standard EC2 instances over which you retain full root control.

### AWS Lightsail
* **Definition:** A simplified, pre-configured VPS (Virtual Private Server) engine. It comes with pre-installed software stacks (WordPress, Node.js, GitLab, Nginx).
* **Limitation:** Ideal for simple applications; it **does not support native Auto-Scaling**.

### AWS Lambda (Serverless)
* **Definition:** Event-driven, serverless compute service that executes code without provisioning or managing underlying servers.
* **Use Case:** Ideal for system automation. For example, triggering a script via **Amazon EventBridge** rules on a schedule (e.g., invoking a Python function at 9:00 PM to `Stop` all EC2 instances and at 6:00 AM to `Start` them to optimize costs).

---

## 3. Storage Services Matrix

AWS provides distinct storage tiers optimized for object, block, or file-based workflows.

| Service | Storage Type | Protocol / Characteristics | Multi-Instance Attachment | Scope |
| :--- | :--- | :--- | :--- | :--- |
| **S3** (Simple Storage) | **Object Based** | Serverless flat-file repository. Files accessed via keys. Supports Static Website Hosting. | ❌ Accessible globally via API/HTTP | **Regional** (Buckets are Regional) |
| **EBS** (Elastic Block Store) | **Block Based** | Virtual hard drive attached directly to an instance as a Root or Additional volume. | ❌ No (Must match the instance's specific AZ) | **Regional** (Volumes tied to an AZ) |
| **EFS** (Elastic File System) | **File Based** | Shared elastic network storage utilizing the **NFS Protocol**. For Linux EC2 instances. |  Yes (Can be mounted to multiple EC2 instances across AZs) | **Regional** (Replicable across regions) |
| **FSx** | **File Based** | Fully managed file storage optimized for Windows workloads and specialized high-performance systems. |  Yes | **Regional** |
| **Glacier** | **Archive** | Low-cost storage class optimized for cold, infrequently accessed archival data. | N/A | **Regional** |

### AWS Snow Family
Physical data transport hardware used to securely migrate massive data volumes between on-premises data centers and AWS S3 without consuming network bandwidth.
* **Snowcone:** Up to 8 TB
* **Snowball Edge:** Up to 100 TB
* **Snowmobile:** Multi-Petabyte capacity (shipped via a dedicated truck container)

---

## 4. Database & Caching Services

### Amazon RDS (Relational Database Service)
* **Definition:** A fully managed database service (not a database engine itself) that automates maintenance, replication, high availability, and patching.
* **Supported Engines (7):** MySQL, Oracle, MSSQL (SQL Server), PostgreSQL, MariaDB, Amazon Aurora, and IBM DB2.
* **Connectivity:** Applications connect securely via a database **Endpoint string**.

### Amazon DynamoDB
* **Definition:** A fully managed, serverless, high-performance NoSQL (Non-Relational) key-value database engine.

### Amazon Redshift
* **Definition:** An enterprise-scale cloud data warehouse service optimized for storing and running complex analytical queries on massive datasets.

### Amazon ElastiCache
* **Definition:** An in-memory database caching tier positioned between the application server and persistent storage to achieve sub-millisecond low latency.
* **Supported Engines:** Redis, Memcached.

---

## 5. Global Delivery & Core Networking

### Amazon CloudFront (CDN)
A Content Delivery Network (CDN) designed to minimize latency globally. It routes user requests to the nearest geographic **Edge Location** to serve cached static and dynamic web content based on a designated **Time to Live (TTL)** configuration.

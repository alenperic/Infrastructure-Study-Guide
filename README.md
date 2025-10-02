# Infrastructure-Study-Guide
Study notes for cloud infrastructure deployments including AWS, K3/K8, Spark & Ray.  
I’m keeping this as a living guide for myself (and anyone else who stumbles across it) with **super low-level explanations** and links to proper docs. Think of it as the “explain it to me like I’m new” version, not the over-engineered whitepaper.  

---

## Kafka
**What it is:**  
Apache Kafka is basically a **distributed system for moving messages (data) between applications in real time.**  
- Producers = apps that send data  
- Topics = lanes where the data flows  
- Consumers = apps that read data off the lanes  
- Brokers = the servers that store and handle this flow  

It’s like a **highway for events** where you can publish and subscribe at massive scale. You can even replay past events since Kafka stores them for a configurable amount of time.  

**Why it matters:**  
- Handles millions of events per second  
- Core for real-time analytics, logging pipelines, fraud detection, and event-driven architectures  

**Sources:**  
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)  
- [Confluent Kafka Overview](https://www.confluent.io/what-is-apache-kafka/)  

---

## AWS
**What it is:**  
Amazon Web Services (AWS) is a **cloud computing platform**. In plain terms: it rents out servers, storage, and higher-level services.  
- EC2 = virtual machines  
- S3 = file/object storage  
- RDS/DynamoDB = managed databases  

Think of it as a **giant data center you pay for by the hour/second**.  

**Why it matters:**  
- You don’t need to buy racks of servers  
- Instantly scale up or down  
- Most enterprises run at least some part of their stack on AWS  

**Sources:**  
- [AWS Documentation](https://docs.aws.amazon.com/)  
- [AWS Cloud Overview](https://aws.amazon.com/what-is-aws/)  

---

## Kubernetes (K3s / K8s)
**What it is:**  
Kubernetes (aka K8s) is a **system for running containers at scale.**  
- A **container** = lightweight package of software (app + dependencies)  
- K8s manages where they run, keeps them alive, scales them, and networks them together  
- **K3s** = a lightweight distribution of Kubernetes, easier to deploy on smaller/edge systems  

**Key concepts:**  
- Pod = smallest deployable unit (1+ containers)  
- Cluster = group of machines (nodes)  
- Control Plane = brains of the operation (decides what runs where)  
- Worker Nodes = machines that actually run containers  

**Why it matters:**  
- Lets you run apps across thousands of servers without chaos  
- Handles scaling, updates, fault tolerance, networking  

**Sources:**  
- [Kubernetes Documentation](https://kubernetes.io/docs/home/)  
- [Rancher K3s](https://k3s.io/)  

---

## Arrow
**What it is:**  
Apache Arrow is a **standard for how data is stored in memory**.  
- Stores columnar data (by column, not row) → much faster for analytics  
- Avoids constant serialization/deserialization when moving data between systems  

**Why it matters:**  
- Think of it as a **common language for data tables** across Python, R, Spark, Java, C++  
- Critical for high-performance analytics and interoperability  

**Sources:**  
- [Apache Arrow Documentation](https://arrow.apache.org/docs/)  
- [Apache Arrow Overview](https://arrow.apache.org/overview/)  

---

## Spark
**What it is:**  
Apache Spark is a **big data processing engine**.  
- Breaks huge datasets into smaller tasks that run in parallel across clusters  
- Handles both **batch** (stored data) and **streaming** (real-time) workloads  

**Core components:**  
- RDD = Resilient Distributed Dataset (Spark’s core distributed structure)  
- Spark SQL = query big data with SQL  
- MLlib = machine learning library  
- Spark Streaming = real-time processing  

**Why it matters:**  
- Faster and more flexible than Hadoop MapReduce  
- Industry standard for big data, ML pipelines, and ETL  

**Sources:**  
- [Apache Spark Documentation](https://spark.apache.org/docs/latest/)  
- [Databricks Spark Guide](https://www.databricks.com/spark/about)  

---

## Ray
**What it is:**  
Ray is a **framework for distributed computing in Python.**  
- Scale code from your laptop → cluster without rewriting  
- Provides primitives for:  
  - **Tasks** (functions that can run anywhere)  
  - **Actors** (stateful workers)  
  - **Datasets** (distributed data collections)  

**Why it matters:**  
- Built for scaling ML workloads, reinforcement learning, hyperparameter tuning  
- Integrates with PyTorch, TensorFlow, XGBoost  

**Sources:**  
- [Ray Documentation](https://docs.ray.io/en/latest/index.html)  
- [Anyscale Ray Overview](https://www.anyscale.com/ray)  

---

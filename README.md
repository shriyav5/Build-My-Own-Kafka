# MiniKafka – A Kafka-Inspired Distributed Messaging System

MiniKafka is my implementation of a simplified Apache Kafka-like distributed messaging system built entirely in Java. The goal of this project is to understand the internal architecture and design principles of modern event streaming platforms by implementing each core component from scratch instead of treating Kafka as a black box.

This project focuses on learning distributed systems, network programming, storage engines, replication, leader election, and client-server communication through a hands-on implementation.

---

## 🚀 Project Goals

- Understand Kafka's internal architecture
- Build a distributed messaging system from scratch
- Learn binary communication protocols
- Implement log-based message storage
- Develop broker, producer, and consumer components
- Explore leader election and broker coordination using ZooKeeper
- Gain practical experience with distributed systems design

---

## 🏗️ Development Roadmap

The project is implemented incrementally to understand each component in depth.

### Stage 1 – Project Setup
- Maven project configuration
- Project structure
- Build configuration

### Stage 2 – Core Protocol Layer
- Binary wire protocol
- Request and response serialization
- Metadata communication
- Client–broker communication

### Stage 3 – ZooKeeper Integration
- Broker registration
- Controller election
- Topic metadata management
- Failure detection
- Cluster coordination

### Stage 4 – Storage Engine
- Log segments
- Message persistence
- Offset indexing
- Sequential disk writes

### Stage 5 – Broker Implementation
- Broker startup
- Topic management
- Request processing
- Partition management

### Stage 6 – Client Library
- Metadata discovery
- Producer communication
- Consumer communication
- Broker connection management

### Stage 7 – Producer & Consumer APIs
- High-level producer interface
- High-level consumer interface
- Offset tracking
- Continuous polling

### Stage 8 – System Testing
- Multi-broker cluster
- Leader election
- Replication
- Fault tolerance
- Recovery testing

---

## 🛠️ Tech Stack

- Java
- Maven
- Apache ZooKeeper
- Java NIO
- TCP Socket Programming
- ByteBuffer
- Concurrent Programming

---

## 📂 Project Structure

```
MiniKafka
│
├── docs
├── docker
├── scripts
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com.minikafka
│   │   └── resources
│   └── test
├── pom.xml
├── README.md
└── .gitignore
```

---

## ▶️ Running the Project

### Build

```bash
mvn clean package
```

### Start ZooKeeper

```bash
zkServer start
```

### Start Brokers

Broker 1

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 1 localhost 9091 2181
```

Broker 2

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 2 localhost 9092 2181
```

Broker 3

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.broker.SimpleKafkaBroker 3 localhost 9093 2181
```

### Produce Messages

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaProducer localhost 9091 test-topic
```

### Consume Messages

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaConsumer localhost 9091 test-topic 0
```

---

## 🧪 What I'm Learning

While building MiniKafka, I'm exploring:

- Distributed system architecture
- Event-driven messaging
- Binary communication protocols
- TCP networking
- Broker discovery
- Leader election
- Data replication
- Log-based storage engines
- Concurrent programming
- Fault tolerance and recovery
- Client-server architecture

---

## 📈 Future Enhancements

- Consumer Groups
- Exactly-once delivery
- Compression
- Authentication & Authorization
- Persistent metadata service
- Monitoring dashboard
- Docker Compose deployment
- Kubernetes deployment
- Metrics & Observability

---

## 📚 References

- Apache Kafka Documentation
- Apache ZooKeeper Documentation
- Java NIO Documentation
- Medium tutorial series used as a learning reference while building the system

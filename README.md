# MiniKafka – A Kafka-Inspired Distributed Messaging System

MiniKafka is my implementation of a simplified Apache Kafka-like distributed messaging system built entirely in Java. I built this project to gain a practical understanding of how modern event streaming platforms like Apache Kafka work internally by implementing their core components from scratch.

Instead of using Kafka as a black box, I recreated its fundamental building blocks, including the binary communication protocol, broker architecture, log-based storage engine, ZooKeeper-based cluster coordination, producer and consumer APIs, and message persistence. Throughout this project, I explored how distributed systems achieve scalability, fault tolerance, and reliable message delivery.


# ✨ Features Implemented

- Custom binary wire protocol for client-broker communication
- Multi-broker distributed architecture
- ZooKeeper-based broker registration and controller election
- Topic creation and metadata management
- Log-based message storage with sequential disk writes
- Offset-based message retrieval
- Partition management
- Producer and Consumer APIs
- Client metadata discovery
- Leader election and broker coordination
- Fault tolerance through broker failure detection
- Multi-broker cluster testing


# 🏗️ System Architecture

During the implementation, I developed the project in multiple stages, with each stage focusing on a core component of a distributed messaging system.

### Stage 1 – Project Foundation
- Configured the Maven build system
- Designed the project architecture
- Organized the project into modular packages

### Stage 2 – Communication Protocol
- Designed a custom binary wire protocol
- Implemented request and response serialization
- Built metadata, produce, and fetch request formats
- Developed protocol encoding and decoding using Java ByteBuffer

### Stage 3 – Cluster Coordination
- Integrated Apache ZooKeeper
- Implemented broker registration using ephemeral nodes
- Built controller election
- Added cluster metadata management
- Implemented broker failure detection using ZooKeeper watches

### Stage 4 – Storage Engine
- Built a log-based storage engine
- Implemented sequential message appends
- Developed offset indexing
- Managed log segments and persistent storage

### Stage 5 – Broker Implementation
- Developed the Kafka broker
- Managed client requests
- Implemented topic and partition handling
- Added metadata services

### Stage 6 – Client Library
- Built a reusable Java client library
- Implemented broker discovery
- Added metadata refresh functionality
- Developed producer and consumer communication

### Stage 7 – Producer & Consumer APIs
- Created high-level Producer APIs
- Created high-level Consumer APIs
- Implemented offset tracking
- Developed continuous polling mechanism

### Stage 8 – Testing & Validation
- Deployed a three-node broker cluster
- Verified leader election
- Tested replication
- Simulated broker failures
- Validated broker recovery and message persistence


# 🛠️ Technologies Used

- Java
- Maven
- Apache ZooKeeper
- Java NIO
- TCP Socket Programming
- ByteBuffer
- Concurrent Programming
- Git & GitHub


# 📂 Project Structure

```text
MiniKafka
│
├── docs
├── docker
├── scripts
├── src
│   ├── main
│   │   ├── java
│   │   └── resources
│   └── test
├── pom.xml
├── README.md
└── .gitignore
```


# ▶️ Running the Project

## Build

```bash
mvn clean package
```

## Start ZooKeeper

```bash
zkServer start
```

## Start Broker Cluster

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

## Produce Messages

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaProducer localhost 9091 test-topic
```

## Consume Messages

```bash
java -cp target/simple-kafka-1.0-SNAPSHOT.jar com.simplekafka.client.SimpleKafkaConsumer localhost 9091 test-topic 0
```


# 📚 Key Concepts Explored

This project helped me understand and implement several important distributed systems concepts:

- Distributed messaging systems
- Event-driven architecture
- Binary communication protocols
- Client-server networking
- Log-based storage engines
- Topic partitioning
- Offset management
- Leader election
- Broker coordination
- ZooKeeper watches and ephemeral nodes
- Message persistence
- Fault tolerance
- Replication strategies
- Concurrent programming
- High-throughput system design


# 🚀 Future Improvements

The current implementation demonstrates Kafka's core architecture. Future enhancements include:

- Consumer Groups
- Exactly-once message delivery
- Message compression
- Authentication and Authorization
- Raft-based metadata management (KRaft)
- Monitoring Dashboard
- Docker Compose deployment
- Kubernetes deployment
- Metrics and Observability
- Performance benchmarking


# 🎯 Learning Outcome

Building MiniKafka gave me practical experience with distributed systems by implementing the core ideas behind Apache Kafka rather than simply using the framework. It strengthened my understanding of distributed coordination, storage engines, networking, concurrency, and scalable backend system design.

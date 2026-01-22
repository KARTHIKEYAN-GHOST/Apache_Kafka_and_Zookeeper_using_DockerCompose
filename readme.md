# Apache Kafka & Zookeeper using Docker Compose

    This repository provides a minimal Docker Compose setup to run Apache Kafka with Zookeeper locally using Confluent Platform images.

    It is intended for local development, testing, and learning Kafka fundamentals, not for production use.

## Architecture Overview

    Zookeeper

    Manages Kafka metadata and broker coordination

    Kafka Broker

    Handles message publishing, storage, and consumption

    Docker Network

    Containers communicate using service names

    Client (Host)
       |
       | localhost:29092
       |
    Kafka Broker (container)
       |
    Zookeeper (container)

## Services
    Zookeeper

    Image: confluentinc/cp-zookeeper:7.5.0

    Port: 2181

## Purpose:

    Cluster coordination

    Broker metadata management

    Kafka

    Image: confluentinc/cp-kafka:7.5.0

## Ports:

    9092 → Internal container communication

    29092 → External host access

## Depends on:

### Zookeeper

    Port Mapping Explained (Important)
    Port	Usage
    2181	Zookeeper client port
    9092	Kafka internal (Docker network)
    29092	Kafka external (host machine)

### Why two Kafka ports?

    9092 → Used by other Docker containers

    29092 → Used by applications running on your local machine

    Kafka Listeners Configuration
    KAFKA_ADVERTISED_LISTENERS: 
        PLAINTEXT://kafka:9092,
        PLAINTEXT_HOST://localhost:29092


    kafka:9092 → Docker-to-Docker communication

    localhost:29092 → Host-to-Docker communication

    This avoids common Kafka networking issues.

## Prerequisites

    Docker

    Docker Compose (v2+ recommended)

## Verify installation:

    docker --version
    docker compose version

## How to Run
    Start Kafka & Zookeeper:
    docker compose up -d

    Verify Containers:
    docker ps

### You should see:

    zookeeper

    kafka

## Testing Kafka (Optional)
### Create a Topic
    docker exec -it kafka kafka-topics \
        --create \
        --topic test-topic \
        --bootstrap-server localhost:29092 \
        --partitions 1 \
        --replication-factor 1

### Produce Messages
    docker exec -it kafka kafka-console-producer \
        --topic test-topic \
        --bootstrap-server localhost:29092

### Consume Messages
    docker exec -it kafka kafka-console-consumer \
        --topic test-topic \
        --from-beginning \
        --bootstrap-server localhost:29092


### Stopping Services
docker compose down

### To remove volumes as well:

docker compose down -v

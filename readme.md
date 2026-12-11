# Apache Kafka and ZooKeeper with Docker Compose

This repository contains a small Docker Compose configuration for running a single Kafka broker with ZooKeeper on a local machine. It is intended for development and learning Kafka's broker and client connectivity, not for production deployment.

## Services

| Service | Container image | Ports | Role |
|---|---|---|---|
| ZooKeeper | `confluentinc/cp-zookeeper:7.5.0` | `2181` | Provides coordination for the Kafka broker |
| Kafka | `confluentinc/cp-kafka:7.5.0` | `9092`, `29092` | Accepts Kafka producers and consumers |

The Compose file configures two Kafka advertised listeners:

- `kafka:9092` for clients running on the Compose network.
- `localhost:29092` for clients running on the host machine.

## Prerequisites

- Docker Engine
- Docker Compose v2 (`docker compose`)
- Available ports `2181`, `9092`, and `29092`

Check the installation:

```bash
docker --version
docker compose version
```

## Start the services

```bash
git clone https://github.com/KARTHIKEYAN-GHOST/Apache_Kafka_and_Zookeeper_using_DockerCompose.git
cd Apache_Kafka_and_Zookeeper_using_DockerCompose

docker compose up -d
docker compose ps
```

View logs:

```bash
docker compose logs -f kafka
docker compose logs -f zookeeper
```

## Test Kafka

Create a topic from inside the Kafka container:

```bash
docker exec -it kafka kafka-topics \
  --create \
  --topic test-topic \
  --bootstrap-server localhost:29092 \
  --partitions 1 \
  --replication-factor 1
```

Start a producer:

```bash
docker exec -it kafka kafka-console-producer \
  --topic test-topic \
  --bootstrap-server localhost:29092
```

In another terminal, start a consumer:

```bash
docker exec -it kafka kafka-console-consumer \
  --topic test-topic \
  --from-beginning \
  --bootstrap-server localhost:29092
```

Type messages into the producer and verify that they appear in the consumer.

## Stop the services

```bash
docker compose down
```

To remove Compose-managed volumes as well:

```bash
docker compose down -v
```

Removing volumes can delete persisted broker data.

## Configuration notes

The configuration uses one broker and sets the offsets topic replication factor to one. It is therefore suitable for local experiments only. It does not provide a production Kafka cluster, broker redundancy, authentication, TLS, monitoring, or durable multi-node fault tolerance.

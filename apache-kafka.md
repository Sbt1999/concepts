# Apache Kafka

**Author:** Shobhit Katiyar

---

## Introduction

Apache Kafka is an open-source, distributed event streaming platform originally developed by LinkedIn and later donated to the Apache Software Foundation. It is designed to handle high-throughput, real-time data feeds with fault tolerance and horizontal scalability. Companies like Netflix, Uber, and Airbnb use Kafka to build real-time data pipelines and streaming applications.

---

## Core Concepts

* **Producer:** An application that publishes messages to a Kafka topic.
* **Consumer:** An application that reads messages from a Kafka topic using an offset to track progress.
* **Topic:** A named category where messages are stored, divided into partitions for scalability.
* **Broker:** A Kafka server that stores partitions and handles read and write requests.
* **Offset:** A unique identifier for each message within a partition, allowing consumers to resume after a crash.

---

## How Kafka Works

1. A producer sends a message to a specific topic.
2. Kafka stores the message in a partition on a broker.
3. The message is replicated to other brokers for fault tolerance.
4. A consumer reads the message using its last recorded offset.
5. The consumer processes the message and commits the new offset.

---

## Key Features

* **High Throughput:** Handles millions of messages per second.
* **Fault Tolerance:** Data is replicated across multiple brokers.
* **Durability:** Messages are retained on disk for a configurable period.
* **Replayability:** Consumers can re-read past messages by resetting their offset.

---

## Getting Started with KafkaJS

KafkaJS is the most popular Kafka client library for Node.js. Install it using the following command:

```bash
npm install kafkajs
```

### Producer (Sending a Message)

```javascript
const { Kafka } = require('kafkajs')

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
})

const producer = kafka.producer()

const sendMessage = async () => {
  await producer.connect()
  await producer.send({
    topic: 'orders',
    messages: [
      { value: JSON.stringify({ order_id: 101, item: 'laptop', qty: 1 }) }
    ]
  })
  console.log('Message sent successfully.')
  await producer.disconnect()
}

sendMessage()
```

### Consumer (Receiving a Message)

```javascript
const { Kafka } = require('kafkajs')

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
})

const consumer = kafka.consumer({ groupId: 'my-group' })

const receiveMessages = async () => {
  await consumer.connect()
  await consumer.subscribe({ topic: 'orders', fromBeginning: true })

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      console.log('Received:', message.value.toString())
    }
  })
}

receiveMessages()
```

---

## Common Use Cases

* Real-time analytics and log aggregation.
* Event sourcing in microservices architectures.
* IoT data ingestion and data pipeline management.

---

## Conclusion

Apache Kafka is a powerful and reliable platform for real-time event streaming. Its scalability, durability, and flexibility make it a core component in modern distributed systems. With KafkaJS, JavaScript developers can easily integrate Kafka into their Node.js applications.

---

## References

* [Apache Kafka Official Documentation](https://kafka.apache.org/documentation/)
* [KafkaJS Official Documentation](https://kafka.js.org/docs/getting-started)
* [Confluent: What is Apache Kafka?](https://www.confluent.io/what-is-apache-kafka/)
* [Introduction to Apache Kafka — Baeldung](https://www.baeldung.com/apache-kafka)
* [Apache Kafka GitHub Repository](https://github.com/apache/kafka)
* [KafkaJS GitHub Repository](https://github.com/tulios/kafkajs)
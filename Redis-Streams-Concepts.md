Streaming data is the data that is generated continuously.

The data has high throughput & is mostly used by analytics and post-processing workloads. Apache Kafka, Apache Flink, Amazon Kinesis, etc are some solutions for managing streaming data.


### Redis Stream

Redis Stream is a data structure that persists real-time streaming data. **It stores the data in an append-only fashion**. Any data added to a Redis Stream is immutable.

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/7a6851c4-5e5b-48c6-84a5-382e7860620e" />

### Stream Entry

* Redis Stream consists of series of stream entries. Each stream entry has a unique id (timestamp) and consists of multiple key-value pairs.

* Adding a stream entry is a O(1) operation since it's append-only operation.

* Fetching an entry from the stream is a O(K) operation where K is the length of the id. Since, K is constant, fetching an entry is a constant operation.

#### Below diagram illustrates a Redis Stream Customer Orders consisting of a series of entries.

<img width="1000" height="300" alt="image" src="https://github.com/user-attachments/assets/b0a0f0f3-2ca0-4f24-8873-0f77ea846b09" />

The Streams are stored in-memory and are backed up through persistance (AOF or RDB file). Redis Streams are high-performing since all the operations are in-memory operations and avoids any disk I/O.

### Producer & Consumers
Multiple producer applications can add data to a stream. And several consumer applications can read data from the same stream. This decouples producers from consumers.

###  Reading & Deletion
* Redis streams work on a pull model. Consumers are responsible for pulling the stream entries.

* Once a stream entry is added to a stream, it exists until it’s explicitly deleted. Unlike pub-sub, the messages are not lost if the consumers are not connected.

* Multiple consumers can read from a given stream without any side-effect on other consumers.

### Consumer groups
* A single consumer reads the entries from a Stream sequentially. This can lead to slowness in processing.

* For scalability, Redis Streams introduces a concept of Consumer groups. Consumer groups are made up of multiple consumer applications.

* When a consumer group is assigned to a stream, multiple entries can be picked up in parallel by each consumer and processed. This improves the overall throughput of the system.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/8dfd0ab7-1170-4444-8e51-34e0a23cb153" />


**Note** :- Redis guarantees that a single message wouldn’t be processed multiple times by multiple consumers within a consumer group.


### Advantages
* High performance - In-memory storage results in low latencies and high throughput. Log-structured data model allows efficient reads and writes to Redis Streams.

* Flexible data model - The data model is schema-less and clients can store any set of key-value pairs.

* Integration with other Redis Data Structures - Streams can seamlessly integrate with other Redis Data Structures such as Lists, Sets and Hashes.

* Ease of use - Redis Streams provide APIs, CLIs and SDKs in multiple languages to manipulate the data structure.

* Time-series data - Each stream entry contains an id field that has timestamp. All the stream entries are ordered and hence it makes it suitable for applications that need time-series data management.

### Disadvantages
* Durability - As the data is stored in-memory, there is a risk of data loss. Hence, shouldn’t be preferred if you require strong durability guarantees.

* Limited message retention - Due to memory constraints, you can’t infinitely retain all the messages in a stream. Clients have to purge or configure Redis Streams to automatically purge the data.

* Complex event processing - Redis Streams don’t support complex event processing capabilities such as the ones provided by Apache Kafka or Apache Flink.

***

## Redis Streams Vs Redis Pub-Sub

### Redis Pub-Sub
Redis Pub-Sub (Publisher-Subscriber) is a data structure that stores the messages sent by producers and immediately sends it to consumers. In case a consumer doesn’t exist, then the message gets lost.

Below diagram illustrates how Redis Pub-Sub works.

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/a697cb68-003f-49c8-b57e-c09c334375b9" />


### Summary of differences
The below table compares the different features and its support in Redis Streams & Pub-Sub :-

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/72782c19-0f93-47a3-8877-af3eb1f385f0" />

***

## Redis Streams Vs Apache Kafka
### Apache Kafka
Apache Kafka is an open-source distributed event-streaming platform for building real-time data pipelines. There are many commonalities in the working of Kafka and Redis Streams, such as consumer groups, append-only data insertion, etc.

However, there are subtle differences in their architecture. Apache Kafka is designed to process high volumes of data with low latency. Additionally, it’s a distributed commit log and allows consumers to read and replay messages whenever needed.

Unlike Redis Streams, Apache Kafka guarantees data durability and protection from data loss. It also integrates with other stream processing frameworks, such as Apache Flink and Apache Spark.

**_Summary of differences_**
The following table captures the key differences between Redis Streams and Kafka:-

<img width="1000" height="800" alt="image" src="https://github.com/user-attachments/assets/91f8901b-63b0-45d7-8cc9-352f515efb35" />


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

## FAQ

### Can I use the .NET Client to check if my Kafka cluster is down? 

This question is not as straight forward as it sounds. What does 'cluster down' mean? Is that all brokers down? Or just the leaders for the partitions we care about? Does it include the replicas? If all brokers are down is this maybe just a configuration error on the client, or a temporary networking problem? 

If we propagate broker state information via the client, should we then make partition leader information available, and maybe consumer coordinator information? Should we provide everything you need to re-implement the capability the client already provides? 

We take the approach that as a user you shouldn't care. You configure the `message.timeout.ms` and `message.max.retries` settings and let the client take care of the rest. At the end of the day, it typically boils down to the question: what amount of time will I allow for a message to be sent before it is deemed outdated? 

### How can I ensure delivery of messages in the order specified? 

Configure `max.in.flight` to 1. 

### How many connections should we expect to see from the .NET client into the kafka brokers?
### What factors determine the connection count? (#brokers, #topics, #partitions, #client consumer instances, other?)

Refer to: https://github.com/edenhill/librdkafka/wiki/FAQ#number-of-broker-tcp-connections

The number of open connections is determined by the number of brokers. The client writes / reads data directly from the broker that is the leader for the partition of interest and commonly a client will require connections to all brokers.

The worst case number of connections held open by librdkafka is: `cnt(bootstrap.servers) + cnt(brokers in Metadata response)`. The minimum number of connections held open is `cnt(brokers in Metadata response)`. Currently, librdkafka holds connections open to all brokers whether or not they are needed. In the future, we plan to enhance librdkafka so that disused connections are not maintained.


### With Avro, is there a performance difference between the specific vs generic approach? What is preferred from the .NET client?

Working with the specific classes is much simpler and you should prefer this where possible. Use GenericRecord in scenarios where you need to dynamically work with data of any type.

I have not benchmarked this, but suspect the specific case to be a bit more efficient.


### Where can I find a list of all the configuration properties?

[Configuration parameters](https://github.com/edenhill/librdkafka/blob/master/CONFIGURATION.md) 

### What are some good resources for getting started with Kafka?

If you're new to Apache Kafka, the [introduction](http://kafka.apache.org/documentation/#introduction) 
and [design](http://kafka.apache.org/documentation/#design) sections of the Apache documentation are an excellent place to start. 

The [Confluent blog](https://www.confluent.io/blog/) has a lot of good technical information - Jay Kreps's [guide to building a streaming platform](https://www.confluent.io/blog/stream-data-platform-1/) covers many of the core concepts again, but with a focus on Kafka's role at a company-wide scale. Also noteworthy are
Ben Stopford's microservices [blog](https://www.confluent.io/blog/data-dichotomy-rethinking-the-way-we-treat-data-and-services/)[posts](https://www.confluent.io/blog/build-services-backbone-events/) for his unique take on the relationship between applications and data.

### What is Confluent Platform? 

Confluent Platform is a distribution of Apache Kafka. A good comparison of Apache Kafka, Confluent OSS and 
Confluent Enterprise can be found [here](https://www.confluent.io/product/compare/).


---

[Client Creation](https://github.com/confluentinc/confluent-kafka-dotnet/wiki/Client-Creation)

[Presentations](https://github.com/confluentinc/confluent-kafka-dotnet/wiki/Presentations)

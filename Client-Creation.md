You should generally avoid creating multiple Consumer or Producer instances in your process if possible:

- Each client will maintain a connection with all the brokers in the cluster.
- If you create multiple clients, data won't be batched as efficiently as if you had just one.
- All operation on client are thread safe (with some small exceptions documented in the API).

You can create multiple clients if you want. If you do, they won't share any data between them.

#### Should I create multiple consumer to distribute partitions?

You won't gain throughput by creating multiple clients in a single process to dispatch process - you should rather subscribe to all your topics in one consumer, and dispatch processing of message to worker tasks (TODO: examples and benchmark of those solutions). 

You should consider deploying your application on multiple machines - this way, you are more reliable and bandwidth between your Kafka cluster and the worker machine won't be the bottleneck. This is the way to do with kafka to process data from multiple partitions.

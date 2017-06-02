You should create a single Producer and a single Consumer instance in your process if possible.

- Each client will maintain a connection with all the brokers in the cluster
- If you create multiple clients, data won't be batch as efficiently as if you had a single one
- All operation on client are thread safe (some small exceptions documented in the api)

You can though create multipe client if you want, they won't share any data between them.

#### Should I create multiple consumer to distribute partitions?

You won't gain throughput by creating multiple clients in a single process to dispatch process - you should rather subscribe to all your topics in one producer, and dispatch processing of message to worker tasks (TODO: examples and benchmark of those solutions). 
You should consider deploying your application on multiple machine - this way, you are more reliable and bandwith between your kafka cluster and the worker machine won't be the bottleneck. This is the way to do with kafka to process data from multiple partitions.
When producing message, you will send data to librdkafka.
It will be enqueued on an internal queue, and send to kafka.
You will then get a delivery report in form of a Message when Polling (polling is done automatically in a dedicated LonRunning Task by default)

There are two way to send data:

- `void ProduceAsync(..., IDeliveryHandler handler)`
Your data is send to librdkafka, and the delivery report will be transmit via handler.HandleDeliveryReport
You can reuse the same delivery handler for multiple message. You are ensured that HandleDeliveryReport are called in the same order order as messages are received by the broker - if order is important for you, this is the method to use.
You can also use it with a `null` handler - in this case, this is fire-and-forget.

- `Task<Message> ProduceAsync(...)`
This will create a TaskCompletionSource linked to the message sent. The task will be completed when librdkafka return the callbacks. You can await this task.

### Ordering
Messages are sent in the same order as ProduceAsync are called. However, in case of failure (temporary network failure for example), Confluent.Kafka will try to resend the data, which can cause reordering (note that this is not happening frequently, only in case of failure)

If order is critical in your use case, you will have to produce synchronously, which will reduce the throughput a lot (wait for each message to be delivered before producing the next one) You can configure some configuration to improve this, set `queue.buffering.max.ms` and `socket.blocking.max.ms` to 1.

### Important notes
- If librdkafka can't send the message or there was an error, ProduceAsync still work, but the Message received will have a non-null Error
- If you active set delivery.report.only.error or call ProduceAsync with disableDeliveryCallback, librdkafka will not call callbacks on successfull produced messages. You must not use the Task ProduceAsync in this case, as the task will never complete (it will fail-fast, event ith ). You should not use a deliveryhandler which await a callback for every message sent.
- At current time, ProduceAsync may throw exception in some case (message too big for example). This may change in a future release (no throw but returns a message with Error instead)
- When a message fail to be reported, there are two way be informed of this:
  - The ProduceAsync fail (fail-fast : the message wasn't even sent to the broker)
  - The `Message` passed to `IDeliveryHandler `has a `Message.Error` different from `Error.NoError`
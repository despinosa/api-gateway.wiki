# Solution Design
This section outlines a master-minion architecture for the API proxy. Here, minion nodes handle incoming requests, while a central master node governs rate limiting and overall system coordination.

## Components

+ Minions: These stateless-but-not-really worker nodes receive incoming API requests. They act as the entry point for all API traffic.
+ Master: This central node manages rate limiting policies and coordinates with minions.

## Workflow

+ Request Arrival: When a request arrives at a minion node, it first forwards information about the request (source IP address, request path) to the master node.
+ Rate Limit Check: Upon receiving the request information, the master checks its internal state to determine if the combination of source IP and requested path has reached its rate limit.
+ Throttling Notification: If the rate limit is being approached or exceeded, the master sends a throttling notification to the minion that originated the request.
+ Proxy or Reject:
  * Proxy: If the minion hasn't been notified for throttling the specific scenario being processed, it proceeds by proxying the request directly to the target API endpoint on the backend. The minion then returns the response received from the backend to the client.
  * Reject: If the minion has received before a throttling notification for the scenario being processed, it rejects the request and returns an appropriate error response to the client (e.g., HTTP 429 Too Many Requests).

## Benefits

+ Scalability: This architecture allows for horizontal scaling by adding more minion nodes to handle increased request volume.
+ Centralized Rate Limiting: Rate limiting logic resides on the master node, simplifying configuration and enforcement.
+ Flexibility: The master can easily update rate limits in real-time based on pre-defined policies or dynamic conditions.

## Considerations

+ Latency: The extra communication with the master may introduce slight latency compared to a direct proxy approach.
+ Single Point of Failure: The master node becomes a single point of failure as far as rate limiting goes. Since communication downstream to the minions is asynchronous, the user-facing functionality should remain unaffected in case of an incident in the master. Furthermore, considering rate limits are meant to be reset every minute, it's a reasonable strategy to simply restart the master in case of a failure. As long as the mean time between failures is below that, failures should be nearly unnoticeable.
+ Communication Overhead: Constant communication between minions and the master can add overhead to the system. Optimizations might be needed to minimize the impact.

## Implementation Notes

+ The communication between minions and the master should be implemented using message queuing protocols like Kafka or RabbitMQ.
+ The master should maintain a distributed data store (e.g., Redis) to store statistics efficiently.
+ Since rate limits are per-minute and relatively a compact piece of data where the main concern is fast access, they should be stored in-memory, using purpose-specific data structures.
  * Every minion require having a mapping from path prefixes to throttled IP addresses.
    - Since querying for the key-value pair of the longest common prefix to each incoming request path should be most efficient, a [trie](https://en.wikipedia.org/wiki/Trie) should be used.
    - The values in the trie should be sets of throttled IP addresses since ordering is irrelevand and membership checks should be optimal.
  * The master has to keep track of the desired per-minute rate limits as a mapping from path prefixes to IP addesses and then to the target limit.
    - Similar to the above point, a trie is the most efficient data structure for this end.
    - The value to the path prefixes may be a regular hash table with IP addresses as keys and the integer per-minute rate limit as the value.
  * The master also has to keep track of the current rate limits at any point in time as a mapping from path prefixes to IP addesses and then to the target limit.
    - Similar to the above point, a trie is the most efficient data structure for this end.
    - The value to the path prefixes may be a regular hash table with IP addresses as keys and an integer current remainder of the rate limit as the value for each IP address.
    - Whenever a notification of an incoming request is processed, the corresponding entry should be subtracted one until the counter reaches zero: in that moment, minions should be broadcast-style notified to throttle the path and IP address combination.
    - Every minute, this mapping should be reset to the original value, which is a mirror of the data structure at the previous point: in that moment, minions should be broadcast-style notified to free any throttling to all path and IP address combinations.

This design offers a scalable and manageable approach for building the API proxy. The separation of concerns between minions and the master allows for independent scaling and simplified rate limit management. However, careful consideration should be given to potential latency impacts and the need for redundancy in the central master node.


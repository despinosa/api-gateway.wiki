# Next Steps
## More Granular (Pessimistic) Rate Limit

The current master-minion architecture offers a solid foundation for the API proxy but doesn't yet optimize for enforcing the most strict rate limit applicable at any given moment.

Here's the challenge:

+ Scenario: Imagine IP address 8.8.8.8 is being throttled on all paths (combined limit reached). However, the individual rate limit for the path "/non/throttled/path" hasn't been exhausted yet.
+ Current Design Behavior: With the current design, the request for "/non/throttled/path" from 8.8.8.8 would still be allowed to proceed because the minion checks the combined limit (enforced by the master) and finds it hasn't been reached for that specific path.

### Solution Idea

+ Priority Queue: To guarantee enforcement of the most restrictive limit, the master's state would need to incorporate a priority queue. This queue would be keyed by the remaining quota (ascending order) for each combination of source IP and path.
+ Data Structure Reconsideration: The current design likely relies on simpler data structures to store rate limit information. Implementing a priority queue would necessitate a more complex data structure for efficient retrieval of the strictest limit. It's likely the currently proposed data structures would act in conjunction with this hypothetical priority queue.

### Impact on Design

+ The introduction of a priority queue would affect other aspects of the design:
  * Request Processing: Minions would need to query the master not only for throttling information but also for the specific limit being enforced (retrieved from the master's priority queue) for accurate error reporting.
  * Master Updates: Updating rate limits (either globally or for specific paths) would require maintaining the integrity of the priority queue.


## Monitoring and Observability
While the current design utilizes a backing data store (e.g., Redis) to store rate limiting information, it doesn't yet fully exploit these capabilities for comprehensive monitoring and observability.

Here's the opportunity for improvement:

+ Leveraging Usage Statistics: Stored usage statistics on the master's data store offer valuable insights into API traffic patterns. However, the current design doesn't actively utilize this data for monitoring purposes.

### Solution for Enhanced Monitoring

+ Redis Function Triggers: We can leverage Redis' capabilities by implementing function triggers upon writes to the data store. This allows for real-time processing of usage statistics, potentially through a third-party integration such as Prometheus.
+ Time Series Conversion: Each data point (e.g., request count per path) could be converted into a point in a Redis time series. This data structure is specifically optimized for efficient querying and visualization in monitoring scenarios.

Benefits of Time Series

+ Fast Aggregation: Time series databases excel at aggregating data over time intervals, allowing for efficient creation of dashboards and real-time visualizations of API usage patterns.
+ Long-Term Storage: Time series databases are designed to handle large volumes of time-stamped data, making them suitable for long-term storage of historical API usage information.


## Load Balancing
The current design focuses on the core functionality of the API proxy but doesn't yet address load balancing for minion nodes. This section explores potential approaches and considerations for scaling the solution.

### Load Balancing Minions

+ Requirement: As request volume increases, it becomes crucial to distribute traffic across multiple minion nodes for optimal performance and fault tolerance.

Two alternatives are presented below for illustration purposes, but we'll assume the simpler layer 4 balancer is opted for in the bulk of the discussion.

#### Simple Solution: Network Load Balancer (Layer 4)

+ Benefits:
  * The simplest solution would be to implement a network load balancer (Layer 4). This approach efficiently distributes incoming requests across available minion nodes based on factors like round robin or least connections. Off-the-shelf components like HA Proxy are able to also segment traffic by IP ranges, which would make the most sense for the current project.
  * Since HTTP headers would remain untouched, the serving nodes may maintain reliance on the X-Client-IP header for rate limiting.
+ Limitation: This doesn't allow much intelligence in the balancing efforts (e.g. session affinity) because the content of the request is kept obscure. Moreover, since IP ranges would need to be predefined and somewhat affixed statically throughout the service lifetime, there's no guarantee traffic segmentation would be equitative across any set of them.

#### Alternative: Application Load Balancer (Layer 7)

+ Benefit: This approach would allow peeking into the request headers or path to decide which minion node might serve each request. A good starting point could be using IP ranges for partitioning the load.
+ Limitation: Since the service nodes on the backend require access to the caller's IP address for rate limiting purposes, an application load balancer (Layer 7) implementation would need inspecting the request payload and forwarding the caller's IP along with the request to the chosen minion node using the X-Forwarded-For header. Minion node code might need to account for this.

#### Challenges

+ Mirroring Partitioning: Whether using a layer 4 or 7 balancer, the messaging and data store infrastructure would need to mirror the partitioning used by the balancer for most efficiency.
  - Data Store (e.g., Redis Cluster): Ideally, IP ranges are being routed together by the balancer so they can be served by the same shard of the backing data store (e.g., leveraging Redis Cluster for sharded data storage). Thus this very same strategy for segmentation should be employed by the data storage sharding implementation.
  - Message Queue (e.g., RabbitMQ): Conversely, the message queue might need to be distributed to match those IP ranges, potentially using RabbitMQ federation to ensure messages are routed to the appropriate minion based on the caller's IP. Each federated node should be located in close proximity network-wise to the service nodes it serves.

### Master Node Scaling

+ Potential for Multiple Masters: To further enhance scalability, the architecture could be extended to include one master node per IP range. This would distribute the load of rate limit checks and data management across multiple instances.
+ Data Store Consistency: Since all master nodes would write to the same sharded data store (e.g., Redis Cluster), metric reporting wouldn't be significantly impacted as the data remains consistent across shards.


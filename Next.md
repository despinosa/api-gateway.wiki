# Next Steps
## More Granular (Pessimistic) Rate Limit
The current master-minion architecture offers a solid foundation for the API proxy but doesn't yet optimize for enforcing the most strict rate limit applicable at any given moment.

Here's the challenge:

+ Scenario: Imagine IP address 8.8.8.8 is being throttled on all paths (combined limit reached). However, the individual rate limit for the path "/non/throttled/path" hasn't been exhausted yet.
+ Current Design Behavior: With the current design, the request for "/non/throttled/path" from 8.8.8.8 would still be allowed to proceed because the minion checks the combined limit (enforced by the master) and finds it hasn't been reached for that specific path.

### Solution Proposal

+ Priority Queue: To guarantee enforcement of the most restrictive limit, the master's state would need to incorporate a priority queue. This queue would be keyed by the remaining quota (descending order) for each combination of source IP and path.
+ Data Structure Reconsideration: The current design likely relies on simpler data structures to store rate limit information. Implementing a priority queue would necessitate a more complex data structure for efficient retrieval of the strictest limit.

### Impact on Design

+ The introduction of a priority queue would affect other aspects of the design:
  * Request Processing: Minions would need to query the master not only for throttling information but also for the specific limit being enforced (retrieved from the priority queue).
  * Master Updates: Updating rate limits (either globally or for specific paths) would require maintaining the integrity of the priority queue.


## Monitoring and Observability
While the current design utilizes a backing data store (e.g., Redis) to store rate limiting information, it doesn't yet fully exploit these capabilities for comprehensive monitoring and observability.

Here's the opportunity for improvement:

+ Leveraging Usage Statistics: Stored usage statistics on the master's data store offer valuable insights into API traffic patterns. However, the current design doesn't actively utilize this data for monitoring purposes.

### Solution for Enhanced Monitoring:

+ Redis Function Triggers: We can leverage Redis' capabilities by implementing function triggers upon writes to the data store. This allows for real-time processing of usage statistics, potentially through a third-party integration such as Prometheus.
+ Time Series Conversion: Each data point (e.g., request count per path) could be converted into a point in a Redis time series. This data structure is specifically optimized for efficient querying and visualization in monitoring scenarios.

Benefits of Time Series:

+ Fast Aggregation: Time series databases excel at aggregating data over time intervals, allowing for efficient creation of dashboards and real-time visualizations of API usage patterns.
+ Long-Term Storage: Time series databases are designed to handle large volumes of time-stamped data, making them suitable for long-term storage of historical API usage information.


# Motivation

This project serves as a design playground to explore the practical considerations and architectural choices involved in building a high-performance API proxy from the ground up.  It's not intended to solve a specific production need for the organization at this time.

The core question driving this thought experiment is:  "If we were starting with a clean slate, how would we design and implement a scalable and feature-rich API proxy to manage and monitor communication between our extensive network of servers?

This exercise allows us to explore various design patterns, evaluate different technologies, and push the boundaries of what's achievable in terms of performance and control.  The learnings gained from this process can then be applied to future projects or inform potential enhancements to existing systems.

This design document will explore various aspects of building an API proxy, including:

+ Architectural considerations: Centralized vs. distributed deployment models, load balancing strategies, and fault tolerance mechanisms.
+ Technology selection: Evaluation of various open-source and commercial solutions for their suitability in handling high request volumes and implementing rate limiting features.
+ Performance optimization: Exploring techniques to achieve low latency and high throughput for API calls.
+ Monitoring and observability: Designing mechanisms to track API usage patterns, identify potential bottlenecks, and ensure overall system health.

By documenting and exploring these aspects in detail, we create a valuable resource for future decision-making and contribute to the organization's knowledge base for building robust and scalable API infrastructure.

## Notes on Production Use Cases

For an actual production use case, utilizing off-the-shelf solutions such as an AWS WAF (Web Application Firewall) in front of an AWS API Gateway presents a more straightforward, scalable, and potentially more cost-effective approach to achieve the desired rate limiting and security functionalities.

Here's why AWS WAF with API Gateway is a compelling solution:

+ Reduced Complexity: AWS WAF is a managed service, eliminating the need to build and maintain a custom API proxy from scratch. This translates to faster implementation time and lower ongoing maintenance overhead.
+ Built-in Rate Limiting: Similar to the ELB scenario, AWS WAF offers powerful rule capabilities to implement various rate limiting strategies based on source IP address, request path, or a combination of both. This directly addresses the core rate limiting requirement.
+ Scalability: AWS WAF is a highly scalable service designed to handle massive traffic volumes. It automatically scales to meet your API's needs without requiring manual intervention.
+ Seamless Integration: AWS WAF integrates seamlessly with API Gateway, allowing you to easily apply rate limiting rules and security protections directly to your API endpoints.

Implementation at a high level might look like follows.

```
aws apigateway create-rest-api \
  --name <your-api-name> \
  --description "<your-api-description>" \
  --endpoint-url "<external-api-host>"
aws wafv2 create-web-acl \
  --name <your-waf-name> \
  --scope REGIONAL \
  --default-action ALLOW
aws wafv2 create-rule \
  --name "BlockRequestsExceeding1000" \
  --scope REGIONAL \
  --priority 100 \
  --statement | jq -r '{
    "Name": "BlockRequestsExceeding1000",
    "Effect": "BLOCK",
    "Statement": {
      "RateLimit": {
        "TimeUnit": "MINUTE",
        "RateKey": "$ip.http_request.uri",  # Key based on request path and IP
        "RequestsPerSecond": 16.67  # This translates to 1000 requests per minute
      }
    }
  }' > rule.json
aws wafv2 put-rule-policy \
  --scope REGIONAL \
  --rule-name "BlockRequestsExceeding1000" \
  --policy | jq -r '{
    "Name": "<your-waf-name>",
    "Policy": {
      "Statement": [
        {
          "RuleGroupId": { "Id": "AWS-AWSManagedRulesCommonRuleSet" },
          "OverrideAction": "COUNT"
        },
        {
          "RuleGroupId": { "Id": "YOUR_RULE_GROUP_ID" },  # Replace with the ID of your rule group from step 4 (if applicable)
          "OverrideAction": "COUNT"
        }
      ]
    }
  }'
```


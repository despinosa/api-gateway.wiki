# Problem statement

The organization currently operates over 20,000 servers that communicate with each other using APIs, some of which are externally accessible through a central hostname. The challenge lies in the lack of control and measurement of these interconnections. To address this, an "API proxy" needs to be created and implemented.


## API Proxy Requirements

+ Proxy Functionality: The proxy should be able to perform proxying on the api.mercadolibre.com domain. For example, the request "curl 127.0.0.1:8080/categories/MLA97994" should return the content from https://$API_HOST/categories/MLA97994 (without redirection or caching).
+ Rate Limiting: The ability to control the maximum number of calls per minute based on different criteria is required:
    * Source IP: For example, IP address 152.152.152.152 should have a limit of 1000 requests per minute.
    * Path: For example, the path /categories/* should have a limit of 10000 requests per minute.
    * Combination of IP and Path: For example, IP address 152.152.152.152 and path /items/* should have a limit of 10 requests per minute.
    * Other Criteria: Other control criteria or alternatives are welcome.
+ Scalability: The average load on the proxy needs to handle more than 50,000 requests per second. The scalability of the solution is critical.




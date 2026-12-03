# API Flexibility Analysis

**The Over-fetching Problem: In your own words, explain the concepts of “over-fetching” and “under-fetching” in the context of a REST API. How does GraphQL’s query language inherently solve this problem?**

> When a REST enpoint returns more data than the client needs it is called over-fetching. When a enpoint retuens to little information and the client has to make more requests to get everything it needs is called under-fetching. With GraphQL the client decides the shape of the response and the endpoints no longer have to define a fixed response. This prevents over-fetching because a query gets back exactly what it ask for and nothing else. This prevents under-fetching becuase the data that is related can be all asked for in one query.


**Endpoint and Schema Philosophy: Compare the endpoint structure of a typical REST API with that of a GraphQL API. How does GraphQL’s strongly-typed schema benefit frontend developers?**

> The endpoint structure of a typical REST API uses multiple endpoints that are tied to a resource alone with an HTTP method. A GraphQL API uses one endpoint that is used to send all queries through. A GraphQL API is defined by a schema that lists every type of data that can be return. Frontend developers benefit from the schema because they can see what data there is and it mkaes sure that clients can only ask for valid data. 

**Caching and Complexity: Caching is often cited as a major advantage of REST. Explain why caching is simpler in REST compared to GraphQL. What is a use case where the flexibility of GraphQL might outweigh its caching complexity?**
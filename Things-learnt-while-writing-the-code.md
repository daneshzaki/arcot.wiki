* In a GraphQL schema, multiple queries can be present, but there should be only one root tag for Query or Mutation.

* **Subscriptions** are queries that get the results asynchronously when they are ready. They get updated through asynchronous callbacks when the result from the server is ready.

* Fragments contain definitions of types that can be reused in queries

* The repository contains code that uses the [**GraphQL-Java**](https://www.graphql-java.com/tutorials/getting-started-with-spring-boot/) library with support for Spring Boot. 

* The library uses a set of conventions for the classes, for e.g., **GraphQLProvider** is the main class that builds the schemas and uses **GraphQLDataFetchers** to resolve the fields in the schema. 

* As this is like a framework where classes and methods are wired internally, changing their names might break the flow.

* The library supports both POST and GET methods. 

* Variables can be used in queries and mutations - include **$var** and pass its value at runtime through the client. 

* **PropertyDataFetcher** class in GraphQL Java is used to map a different name to a property e.g. id instead of orderID 

* The GraphQL Java library takes the **schema** from the src location and generates a copy of it to the bin location. It gets updated whenever the graphql schema under src/resources changes.
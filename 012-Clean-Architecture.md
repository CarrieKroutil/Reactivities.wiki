This diagram - https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html represents the ideal clean architecture pattern to follow. 

To achieve the clean architecture depicted above, we need to implement the CQRS and Mediator patterns for our use case (not a fit for all use cases!).

# CQRS Pattern

CQRS stands for Command and Query Responsibility Segregation and uses to separate read(queries) and write(commands).
In that, queries perform a read operation, and command performs writes operations like create, update, delete, and return data.

Command | Query 
--- | --- 
Does something | Answers a question
Modifies State | Does not modify State
Should not return a value | Should return a value 

In a lot of applications, a single data model to read and write data will work fine and perform CRUD operations easily. But, when the application out grows that case, and queries need to return different types of data as an object it becomes harder to manage with different DTO objects. Also, the model becomes more comples when the same model is used to perform a write operation.

When the same model is used for both reads and write operations the security is also hard to manage when the application is large and the entity might expose data in the wrong context due to the workload on the same model.

In summary, CQRS helps to decouple operations and make the application more scalable, securable, and flexible on a large scale.

Best use case is when separate read and write databases are used:

``` mermaid
flowchart TD
    A(API) --> B(Query)
    B --> C(Data access)
    C --> |Optimized for read| E[fa:fa-database No SQL DB]
    
    A --> F(Command)
    F --> G(Domain)
    G --> H(Persistence) 
    H --> |Optimized for write| I[fa:fa-database SQL DB]
```

NOTE: The SQL DB pushes data to the No SQL DB to be eventually consistent.

# Mediator Pattern

Mediator design pattern is one of the important and widely used behavioral design pattern. Mediator enables decoupling of objects by introducing a layer in between so that the interaction between objects happen via the layer. If the objects interact with each other directly, the system components are tightly-coupled with each other that makes higher maintainability cost and not hard to extend. Mediator pattern focuses on providing a mediator between objects for communication and help in implementing loose-coupling between objects. 

Air traffic controller is a great example of mediator pattern where the airport control room works as a mediator for communication between different flights. Mediator works as a router between objects and it can have it’s own logic to provide way of communication.

## Implementation

Open Nuget Gallery and then add Nuget package: MediatR for ASP.NET Core

- [shift + command + p] = opens command pallet.
    - Then type: “Nuget Gallery"
    - Search "MediatR" 
    - Select `MediatR.Extensions.Microsoft.DependencyInjection` by Jimmy Bogard
    - Check "Application.csproj" and click "Install"

# Handlers for CRUD Operations
### Steps for creating a new query

1. create a new query in the schema folder
2. add newly created query into toplevel query object, in query.cs in schema folder.
3. create a service interface in services\interfaces
4. implement the service in services folder
5. add type that your service will return, in the types folder. returnable types need to inherit from ObjectGraphType.
6. add service DI into startup.cs 
7. add new query into startup.cs 
8. add newly created types into startup.cs
9. add result types into startup.cs
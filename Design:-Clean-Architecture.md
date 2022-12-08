This program follows a clean architecture design system. We organized our code using the four layers highlighted in the clean architecture design. 
### Entities
Beginning with our innermost layer are the entities. Our entities are what represent our domain object and are purely responsible for applying logic relevant to the entity. 
### Use Cases
Our second layer is the use case layer. This layer is responsible for pure business logic, a single business action for each case. 
### Interface Adapters
The third layer is the code's interfaces and adapters. This layer is responsible for retrieving and storing data. It makes it so that business logic gets converted into a format the mechanisms can understand. 
### User Interface
Finally, the fourth and outermost layer is the frameworks and drivers which allow the user to interact with the program.

***
 ## Make Request UML Use Case Diagram
![uml](https://user-images.githubusercontent.com/79030515/206550944-b63b141a-5703-4bfc-987e-c1a6056b4556.png)

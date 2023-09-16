A domain model is a conceptual representation of the data, relationships, and rules within a specific problem domain. It often serves as a blueprint for designing software systems, helping to identify the core entities, attributes, relationships, and the logic governing them. Domain models are typically used in object-oriented design and can be visualized using tools like UML (Unified Modeling Language) diagrams.

## KU Polls
## Domain model
<a href="https://ibb.co/wKZ4ZQp"><img src="https://i.ibb.co/cNKQK82/Image-16-9-2566-BE-at-11-30.jpg" alt="Image-16-9-2566-BE-at-11-30" border="0"></a>

The picture describe the domain model of this project
* One `Question` has many `Choice`.
* A `Choice` belongs to one `Question`.
* A `Vote` relate relate with one `User` and `Choice`
* A `User` has many `Vote` with different `Question`.
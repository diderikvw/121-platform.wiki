The system offers services via Application Programming Interfaces (APIs). 

TODO:
- Decide how to document the specification of the APIs.
- This can be done using Swagger, with an OpenAPI Specification as source file in YAML or JSON.
- The developers can generate a OpenAPI Specification YAML/JSON as the APIs currently exist in the code.
- Not sure if the OpenAPI Specification and Swagger are the optimal tools for specifications as well. If so, that would result in a YAML/JSON source file in the diagrams repo, which can then be generated into a Swagger documentation like so: [Open example API documentation spec](http://editor.swagger.io/?url=https://raw.githubusercontent.com/global-121/diagrams/master/Diagrams%20source/Services/121%20service.json) 

For now Ruben has used the [pikturr tool](https://github.com/nrekretep/pikturr) to reverse engineer the currently built (19 Nov 2019) APIs into a Class Diagram. Using a Class Diagram in a specific way seems like a best practice for documenting APIs using UML. See the internet.

See the following pages:
- [121 service](121-service)
- [Person affected accounts service](person-affected-accounts-service)



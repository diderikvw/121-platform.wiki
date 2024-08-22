This page contains the guidelines we have for 121 Service and 121 Portal development.The intended audience is anyone who wants to develop for the 121-platform. The current code base does not follow all these guidelines, but the intent is that any new code or refactoring follows these guidelines.

## 121 Service

### A. NestJS Module Dependency Structure and Hierarchy

1. **Single Responsibility Principle (SRP)**: Each module should have a single responsibility or purpose. This makes your code base more modular and easier to maintain.
2. **Minimal Coupling**: Modules should be loosely coupled to promote re-usability and easier testing. Avoid tight coupling between modules, as it can lead to dependencies that are difficult to manage.
3. **Hierarchical Structure**: Organize modules in a hierarchical manner, with higher-level modules depending on lower-level ones. This helps in maintaining a clear structure and promotes encapsulation.
    1. **Higher-Level Modules**: These modules typically encapsulate broader functionality or business logic. They often depend on lower-level modules to provide specific implementations. Higher-level modules are usually closer to the application's entry point and orchestrate the interaction between different parts of the system. 
    2. **Lower-Level Modules**: These modules are more focused on specific tasks or functionalities and provide the building blocks for higher-level modules. They tend to have fewer external dependencies and can be reused across different parts of the application. Lower-level modules often implement generic functionalities, such as database access, logging, or utility functions. They are typically more abstract and independent of the application's specific domain logic.
4. Considerations to determine the hierarchical level of a module:
    1. **Check Dependencies**: Modules with many dependencies are often higher level, as they rely on other modules to provide functionality.
    2. **Abstraction Level**: Consider the level of abstraction the module provides. Lower-level modules tend to offer more generic functionality, while higher-level modules deal with specific application features or business logic.
    3. **Responsibilities**: Modules with broader responsibilities, such as orchestrating interactions between multiple parts of the system or implementing complex business logic, are usually higher level. Modules with narrower responsibilities, such as handling data access or providing utility functions, are typically lower level.
    4. **Application Context**: Analyze where the module fits within the overall architecture of the application. Modules closer to the entry point or responsible for coordinating interactions between different parts of the system are likely higher level.
5. **Aim for Feature Modules**: Group related functionality into feature modules. This makes it easier to reason about the code and promotes re-usability.
6. **Avoid Circular Dependencies**: Circular dependencies can lead to runtime errors and make the codebase difficult to understand. Keep an eye on module dependencies to avoid circular references.


### B. Data Model and Entities

1. Use 3NF: 3rd Normal Form. Reference: https://en.wikipedia.org/wiki/Third_normal_form
2. An Entity is defined in and "belongs to" a NestJS Module.
3. Only this NestJS Module and NestJS Modules that depend on this NestJS Module use (import) the Entity class. In other words: Entity dependency follows (/is same as) NestJS Module dependency.
4. All data access is done via Repositories, which also is defined in and belongs to this NestJS Module.
5. An Entity can only be created, updated and deleted within this NestJS Module.
6. When getting data of Entities with related Entities: the functionality goes in the repository of the "base" Entity. For example, when retrieving Program data with all of its Registrations, there would be a function in the ProgramsRepository. But when only retrieving all Registrations of a Program (so without Program data itself), there would be a function in the RegistrationsRepository. Reason: this is a "weird" consequence of using 3NF together with NestJS Module Hierarchy: in the database the FK goes into the "lower" table.
- Put static function that are used in multiple places in the code in separate 'utils' module:
  - https://stackoverflow.com/a/40547841
- When a service is needed from another module:
  - Import the full module under 'modules', not just the service under 'providers'
  - The above also applies for repositories
    - This way there is no need to import entities in other modules 
- ~~When to import entities from other modules:~~
  - ~~do not import entities from another module if you are gonna use it to create/update/delete the entity~~
  - ~~no general guidelines, but should be used sparsely. check case-by-case if it's really needed~~


### B. API Design

- Organize API around entities and not use cases
- Apply proper HTTP methods:
  - GET/POST/DELETE/PUT/PATCH
  - Don't use POST for GET to be able to pass payload/body
- Apply proper status codes in response:
  - Document all specifically relevant status codes per endpoint
- Naming:
  - Don't use verbs, only nouns; there can be exceptions, for example for tasks that go beyond simple manipulation of a resource, like retrying or approving a payment. In that case use /retry or /approve at the end.
  - Use plural/singular per best practice
  - Use IDs in names as per this table
  - Limit to 2 levels in naming ("/noun/id/noun/id") > figure out how this works in practice
- Limit response to 2 levels deep (so relation of a relation is still OK)
- Use same endpoint with query-parameter for response format options (e.g. export vs json for PA-table)
- Improve documentation in separate PBI: #18132


### C. Naming

- Name things with their full name, do not use abbreviations. Let your IDE auto-complete names, so no RSI because of long names.
- Class names are plural for Modules, Controllers and Services. For example: ProgramsModule, ProgramsService, ProgramsController. Reflected in the file names as well. For example: programs.module.ts, programs.service.ts, programs.controller.ts.
- Class names are singular for Entities and Repositories. For example: ProgramEntity, with file name: program.entity.ts. And: FinancialServiceProviderRepository, with file name: financial-service-provider.repository.ts.
- Base folder names of a Module are plural. For example: src/programs/



### D. Services

- Every Service has a single and clearly defined responsibility.
- All database interactions are in Repositories.
- A NestJS Module only uses Repositories that belong to their own and Modules lower in the NestJS Module Hierarchy.
- Functions only accept and return DTOs and not Entities.
- Properties in entities and DTOs should
  - not use `JSON` as their TS type
  - include `| null` as part of their TS type when they are `nullable: true`
- In Entity definition: if a column must contain a value, then do not add the "nullable: true" property (I have seen this in various places)
- An instance of a DTO, an Entity, a Service, ... has the name of the class, starting with a small letter. For example: const createCustomer : CreateCustomer {...}
  - Use the full name, not an abbreviation. So intersolveCustomerRepository and not customerRepo, and financialServiceProviderService and not fspService.
- Enums: each enum in own file. 1 file = 1 enum.
- Entities: for FK object properties, use the full name of the foreign entity. For example, IntersolveVisaCustomer.intersolveVisaParentWallet and not IntersolveVisaCustomer.parentWallet.
- Use interfaces to define data structures in the 121 Service instead of classes. Except when classes are required for NestJS (DTOs that relate to the Swagger API) and TypeORM (Entities).
- Add suffix "orThrow" to each method where you deliberately throw an error.

#### Practical module guidelines
- Use interfaces for complex input of public functions in exported services (=shared between modules).
  - Use a "Params" suffix.
  - In case the interface contains complex type properties of itself, then define these in-line, unless they are re-used across multiple interfaces. e.g. ContactInformation. If the partial is also used on its own, then add the "Params" suffix.
  - Name the file according to the name of the interface: contact-information-params.interface.ts
  - Use /interfaces folder.
  - If there are many interfaces, consider dividing them logically into sub-folders.
- Use interfaces for complex return types of public functions in exported services (=shared between modules).
  - Use "ReturnType" suffix.
  - Name the file according to the name of the interface: contact-information-return-type.interface.ts
  - Use /interfaces folder.
  - If there are many interfaces, consider dividing them logically into sub-folders.
- For "module internal" methods and private methods:
  - For 1 or 2 input params, define them in-line
  - For 3+ params, define them in-line as destructered object.
  - Use common sense, sometimes for 2 params an object already makes sense, because that makes naming the parameters explicit for the caller.
- Format of request bodies received by the 121 Service API and response bodies sent by the 121 Service API:
  - Use classes as required. Suffix class name with "Dto".
  - In case the DTO contains complex type properties of itself, then define these in-line, unless they are re-used across multiple DTOs. In that case it becomes a separate class, in its own file. If the class is also used stand-alone, then it gets the "Dto" suffix.
  - Use /dtos folder.
  - Every DTO and Partial DTO goes into its own file. Name the file according to the name of the DTO.
  - If there are many DTOs, consider dividing them logically into sub-folders.
  - Input DTOs: start with verb to indicate the related action it is used in, unless the DTO is used in multiple actions, then omit the verb. 
  Example: CreateAddressDto would be used to create an address, UpdateAddressDto to update it. If the DTOs are identical, it will be 1 DTO called AddressDto.
  - Output DTOs:
    - For sending data in an API response: suffix with "Response".
    - Leave the prefix verb in Response DTO: only when used for that single action. If used in multiple actions, then omit the verb. E.g. if we have CreateUserDto and UpdateUserDto and they both return the same User data, then it will be UserResponseDto. If they have different return data, then they would be CreateUserResponseDto and UpdateUserResponseDto.
    - All attributes of a DTO are defined as "readonly" => see AI for pros and cons.
    - Both for request DTOs and response DTOs: use appropriate decorators.
- Format of request and response bodies of externally used APIs, like the Intersolve API:
  - Use interfaces.
  - Name the interfaces like we name DTOs for our 121 Service API. Including the Dto suffix.
  - Notice: do not use a prefix to identify the external API, so do not name a DTO e.g. "IntersolveDoThisDto", but instead "DoThisDto".
- Do not share (partial) DTOs for communication with a 3rd party API and for the 121 Service API, for clear separation of concerns. 
  - Example: In the "old" IntersolveVisa Module (partial) DTOs for formatting responses from Intersolve are used also to shape the response sent by the 121 Service. If then Intersolve's API changes, this forces us to change our API as well. Or to then split it up. IMO this sharing makes the code more complex and is a less clean separation of concerns.


## 121 Portal

### A. File / Folder structure

This is our desired file & folder structure:

```md
app
├── components
│   └── component-name
│       ├── component-name.component.html
│       ├── component-name.component.scss
│       ├── component-name.component.spec.ts
│       └── component-name.component.ts
├── directives
│   ├── directive-name.directive.spec.ts
│   └── directive-name.directive.ts
├── enums
│   └── enum-name.enum.ts
├── mocks
│   ├── mock-name.mock.ts
│   └── helpers.ts
├── models
│   ├── model-name.api.model.ts
│   └── model-name.model.ts
├── pages/
│   └── page-name/
│       ├── components/
|       |   └── page-specific-component/
|       |       ├── ...
│       ├── page-name.module.ts
│       ├── page-name.page.html
│       ├── page-name.page.scss
│       └── page-name.page.ts
└── services
    ├── service-name.service.spec.ts
    └── service-name.service.ts
```

- No new top-level (ie. direct descendants of `app`) folders should be added.
- Domain-specific folders should be inside `app/pages`
- The `models` folder should only contain the representation of entities that come from the backend
- A domain-specific folder (such as `app/pages/payment`) or a top-level component folder (such as `app/components/data-table`) can replicate app's top-level folder structure. For example, we could have a `components` and `directives` folder within `app/pages/payments` or an `enum` folder/file within `app/components/data-table`.

**When creating a new component/enum/directive, where do I put it?**

By default, create it close to where it would be used. (ie. create a component that is specific to `payments` within the `payments` domain). 

Only move it to the equivalent top-level folder when
- It will inevitably be used by more than one domain (eg. a design atom like `Button`)
- It becomes used by more than one domain
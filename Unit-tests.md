## What are Unit tests?
Unit tests are a type of software testing that evaluate that a single unit works as expected. 

Unit tests are conducted before integartion testing, which tests if different components integrate well together, while the the unit tests first test if all individual components are functioning in isolation.

## How to write & run Unit test(s)

- A test-file is set up within an invididual Nest.js component folder as e.g. `notes.service.spec.ts`. 
  - The `.service.` part in the name reflects that we test the service, not the controller.
  - The `.spec.` part in the name is needed, as we use it to distinguish it from Integration/API-test (which follow `.test.ts`) in the `package.json` commands.
- Tests are written and running using Jest, see `notes.service.spec.ts` as an example.
- To run all unit tests you can use: `docker exec 121-service npm run test:unit:all`
- Tu run all tests (including integration test) run: `docker exec 121-service npm run test`
- To run an individual file use e.g. `docker exec 121-service npm run test notes`


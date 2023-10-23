## What are Integration tests?
Integration tests are a type of software testing that evaluates how multiple software components work together in an application or system. They test the interactions between different modules, components, or services to ensure that they function correctly and produce the expected results.

In an integration test, the individual components are combined and tested as a group, rather than tested individually in isolation. Integration tests are often conducted after unit testing to verify that the different units or modules work correctly when integrated together.

We use a form of integration tests called API tests. API tests can be used to ensure that APIs work as expected and that they meet the specifications and requirements of the application. API tests can verify that the API functions correctly, handles inputs and outputs properly, and returns the expected results.

## How to describe Integration (API) tests?
We use SuperAgent for these API tests:

https://ladjs.github.io/superagent/

## How to write & run the integration test(s)

The test files can be found in the /test folder of the 121-service. You can make a new *.test.ts file to create a new test. Note that the `test` part in the name is obligatory, as this is used to distinguish Integration test files from Unit test files in the `package.json` commands.

To run the tests you can use the following the commands 
- To run all integration tests once: `docker exec 121-service npm run test:e2e:all`
- To run and watch all intgration tests: `docker exec 121-service npm run test:watch`
- Tu run all tests (including also unit tests) run: `docker exec 121-service npm run test`
- To run all tests in a specific file (in this example it will run update-pa.test.ts): `docker exec 121-service npm run test -t update-pa`


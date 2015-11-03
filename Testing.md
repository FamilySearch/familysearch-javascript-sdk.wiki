Testing is done with [Jasmine](http://jasmine.github.io/) as the test runner. 

[Mitm](https://github.com/moll/node-mitm) is used to intercept HTTP requests and return recorded responses. Requests are mapped to a JSON file containing the recorded response. Responses are stored in the `test/mock` directory. The response filename is calculated by the `getFilename` function in `test/unit/helpers.js`.

When tests are run, the SDK is attached to the global scope as `FamilySearch`. An instance of the client is attached to the global scope as `FS`.
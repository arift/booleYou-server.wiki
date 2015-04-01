For our testing tools we're using `mocha`, `should`, and `supertest` libraries to help us test our booleYou server. 
These libraries are installed as _devDependencies_ in our _package.json_ file.
To install all dependencies, including the _devDependencies_, enter 
`npm install`
In order to run all of the server side tests, simply enter 
`npm test`
This will run all of the unit tests on the server side. The test should complete within few seconds.
The tests are run on the user and booleOut API calls. 
This is a basic setup guide for using mocha/chai to test JS in the terminal. 

```npm init
npm install mocha chai --save-dev

(in package.json): 'scripts':{"test":"mocha||true"}
```

```  |-- Project
         |-- test
         |   |-- appTest.js
         |-- app.js
         |-- package-lock.json
         |-- package.json
```

Project/test/appTest.js
Project/app.js
Project/package.js
Project/package-lock.js

in appTest.js:
```
const assert = require('chai').assert
const app = require('../app')
```

In "app.js":
```
module.exports = {
***insert test here***
}
```

Example test:

```
describe('App', function() {
  it('says hello', function() {
    assert.equal(app.sayHello(), 'hello')
  })
})
```
Use
```
npm run test
```
To run the tests (once they have been written!)
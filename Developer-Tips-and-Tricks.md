### nodemon

Use `nodemon` to automatically restart the node.js server upon code changes.

```
nodemon app.js
```

### eslint

Use [eslint](https://eslint.org) to find stylistic and other code problems.  See the `.eslintrc.js` config file.  Run the checker using:

```
./node_modules/.bin/eslint .
```

### Functional unit-testing with [Casperjs](http://casperjs.org)

Run the following to run the test suite:

```
npm test
```
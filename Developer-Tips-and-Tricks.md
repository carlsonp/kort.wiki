## Mongoose

The Mongoose NPM package provides the connectivity to MongoDB.  See [here for compatibility](http://mongoosejs.com/docs/compatibility.html) of Mongoose versions and MongoDB versions.  Right now with Mongoose 5.X it supports MongoDB 3.0+.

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

### MongoDB management through a web UI

Install [mongo-express](https://github.com/mongo-express/mongo-express) in the main kort folder:

```
npm install mongo-express
```

Start the app with:

```
node app.js
```

View the web UI via: [http://localhost:8081](http://localhost:8081)

### Docker

Check if the Kort and Mongo containers are running:

```
sudo docker ps
```
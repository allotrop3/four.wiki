# Contributing

Four is and always will be open-source. Get involved and contribute to the development Four. Here's how:

Fork the repository on GitHub.

Four relies on [npm](https://www.npmjs.com/). If you do not have this installed, install [Node.js](https://nodejs.org/en/).

Once installed, run the following command in your terminal at the root of your project folder:

```
$ npm install
```

Once completed, npm will have installed [Gulp](http://gulpjs.com/). This is a helpful task runner used to compile your ES6 code into ES5 using [Babel](https://babeljs.io/). Run the following command, again at the root of your project folder, to start watching the `src/` folder for changes:

```
$ gulp watch
```

Compiled assets are place in the `dist/` folder.

Tests are critical to ensuring that the code we develop works and integrates well into Four. The framework uses [QUnit](https://qunitjs.com/) and [Blanket.js](http://blanketjs.org/) to run tests and code coverage checks, respectively. Add your own tests to the `/tests` folder. Navigate to `/tests` in your browser to see the results.

When you're ready, create a pull request to Four to have your features reviewed and merged.
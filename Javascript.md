## Javascript Dependencies

These are automatically installed by maven, but just in case you need to know:

We have two kinds of dependencies in this project: tools and angular framework code.  The tools help
us manage and test the application.

* We get the tools we depend upon via `npm`, the [node package manager][npm].
* We get the angular code via `bower`, a [client-side code package manager][bower].

Behind the scenes this will also call `bower install`.  You should find that you have two new
folders in your project.

* `node_modules` - contains the npm packages for the tools we need
* `app/bower_components` - contains the angular framework files

*Note that the `bower_components` folder would normally be installed in the root folder but
angular-seed changes this location through the `.bowerrc` file.  Putting it in the app folder makes
it easier to serve the files by a webserver.*


## Javascript Directory Layout

All of the HTML/Javascript code lies in src/{main,test}/webapp.

    app/                --> all of the files to be used in production
      css/              --> css files
      img/              --> image files
      index.html        --> app layout file (the main html template file of the app)
      js/               --> javascript files
      partials/             --> angular view partials (partial html templates)

    test/               --> test config and source files
      protractor-conf.js    --> config file for running e2e tests with Protractor
      e2e/                  --> end-to-end specs
      karma.conf.js         --> config file for running unit tests with Karma
      unit/                 --> unit level specs/tests

### Javascript Unit Tests

These are written in
[Jasmine][jasmine], which we run with the [Karma Test Runner][karma]. We provide a Karma
configuration file to run them.

* the configuration is found at `test/karma.conf.js`
* the unit tests are found in `test/unit/`.

You can run just the javascript unit tests with:

```
npm test
```
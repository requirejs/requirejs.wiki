A community maintained list of instructions on how to use RequireJS with different test frameworks. 

Also check out [amd-testing](http://github.com/geddesign/amd-testing) for working examples of testing AMD modules with busterjs, mocha, nodeunit, qunit, and jasmine. 

## Buster JS

Buster currently supports testing async code using the `run` callback. They are also working on a buster-amd extension
but I prefer using the run callback.

```html
        <link rel="stylesheet" href="../scripts/spec/buster-test.css"/>
        <script type="text/javascript" src="../scripts/spec/buster-test.js"></script>
        <script type="text/javascript" src="../scripts/lib/require.js"></script>

        <script>
            var assert = buster.assert;
            buster.testCase("Buster specs", function(run){
                require.config({baseUrl:"/path/to/js"});
                require(["mymodule"],function(module) {
                   
                    run({
                       setUp : function() {

                       },
                       "some test" : function(done) {
                          module.somethingAsync({herp:"derp"}, function(something) {
                               assert(something);
                               done();
                          }) 
                        }
                    });
                });
            });
        </script>


```

## Jasmine / travis-ci
https://github.com/tkellen/requirejs-library-skeleton

http://manuel.kiessling.net/2012/03/30/true-universal-javascript-modules-with-write-once-run-anywhere-jasmine-specs/

## JsTestDriver

Three things are required to test modules loaded with require.js with JsTestDriver.

 * Tests must be wrapped into modules
 * Modules under test must be loaded prior to tests
 * Modules must be named

Then in the jsTestDriver config file, simply add:

```yaml
load:
 - lib/require.js
 - src/*.js

test:
 - tests/*.js
```

Example test:

```js
require(["HelloWorld"], function (HelloWorld) {
	
	TestCase("HelloWorldTest", {
		"test should return hello world!": function () {
			assertEquals("hello world!", HelloWorld());
		}
	});
	
});
```

There's a github repository with a working example [here](https://github.com/podefr/reqjs-jstd)

## JsTestDriver + Jasmine

Based on the previous example, it's also possible to use [Jasmine BDD coupled with JsTestDriver](https://github.com/podefr/jasmine-reqjs-jstd)

## QUnit

QUnit has a problem being async loaded. We really need to identify the fix. I think it has to do with testing for DOM ready?

However, you can get it to work by including it in a script tag before require.js, then turning off autostart, and then manually calling start() once your modules with tests are loaded. Simplified example:

```html
<script src="qunit.js"></script>
<script src="require.js"></script>
<script>
QUnit.config.autostart = false;
require(['one', 'two'], function (one, two) {
    //one and two loaded some tests.
    //now trigger them.
    QUnit.start();
});
</script>
```

Use Qunit.stop() if you need to stop the tests, do some more async work then start them again with QUnit.start().

## [testr.js](https://www.github.com/mattfysh/testr.js)

Unit testing require.js modules, with both stubbed and script-loaded dependencies. Compatible with all test frameworks - Jasmine, QUnit, JsTestDriver, Buster JS, etc.

Modules requested via the `testr` method will be re-initialised, as will all dependencies of the test subject.

```javascript
testr('path/to/module', stubs);
testr('path/to/module', useExternal);
testr('path/to/module', stubs, useExternal);
```

**stubs**: *(optional)* a collection of stubs to use in place of dependencies. Each key is the requirejs path name of the module to be stubbed; each value is the stub.

**useExternal**: *(optional)* a boolean to indicate if you wish to load in stubs from an external file.

Visit https://www.github.com/mattfysh/testr.js for real examples.

## [bunit.js](https://github.com/bebraw/bunit.js)

It just works.
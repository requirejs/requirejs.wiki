A community maintained list of instructions on how to use RequireJS with different test frameworks.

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

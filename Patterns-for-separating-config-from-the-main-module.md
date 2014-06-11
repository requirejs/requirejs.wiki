These are some patterns for setting up the config options either before the require.js script tag, or for separating the config options from the main module used on the page. Originally started from [this issue comment](https://github.com/jrburke/requirejs/issues/354#issuecomment-6631063), others added/maintained by the community.

### 1

```html
<script>
// you can register settings like this before require.js is loaded
var require = {
    baseUrl : 'js'
};
</script>
<script src="js/lib/require.js" data-main="js/main"></script>
```

### 2

```html
<script src="js/lib/require.js"></script>
<script src="js/config.js"></script>
<script>
  // same as data-main
  require.config({baseUrl : 'js'});
  require(['js/main']);
</script>
```

### 3

This won't affect r.js since it's on the HTML itself not on the JS file, r.js
won't read the HTML file.

```html
<script src="js/lib/require.js"></script>
<script>
  require(['js/config'], function(){
    require(['js/main'])
  });
</script>
```

### 4 

Load config in html, let main be loaded by config. Works with r.js and makes life easier when using the jasmine-maven plugin for unit tests. 

```html
<script data-main="scripts/config" src="scripts/vendor/require/require.js"></script>
```
config.js: 
```js
require.config({
  // app entry point
  deps: ["main"],
  ...
```
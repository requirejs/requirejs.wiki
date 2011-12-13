RequireJS has an internal hook that can be used to get notifications of when a module is created/has an exports value, so that it is possible to trace the modules and their dependencies.

This is considered a private API, **subject to change at any time**. If you build on it, it is best to contact the [requirejs list](http://groups.google.com/group/requirejs), and **[add your name below](#notify)** so that you can be notified of changes.

By using this API, you are signing up for future maintenance and changes.

This API is used by the [requirejs optimizer](https://github.com/jrburke/r.js) to trace dependencies for a build.

## Usage

### Implement requirejs.onResourceLoad

Create a file that implements the following signature:

```javascript
requirejs.onResourceLoad = function (context, map, depArray) {
}
```

You do not need to return any value from the function. The return value is not used by RequireJS.

Arguments to `onResourceLoad`:


### Load after require.js

Load this file after require.js has been loaded. You can either do that via a script tag, or, use the [priority config](http://requirejs.org/docs/api.html#config-priority) to make sure it is the first thing loaded before other modules are traversed:

```javascript
requirejs.config({
    priority: ['onResourceLoad']
});
```

That should be it. Your implementation of `onResourceLoad` should be triggered for each module that is loaded and executed.

## Notify me of changes <a name="notify"></name>

Add your name in this section if you want to be notified to changes in this API.

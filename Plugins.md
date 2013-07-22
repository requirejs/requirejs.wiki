RequireJS allows you to write loader plugins that can load different types of resources as dependencies, and even include the dependencies in optimized builds.

Some plugins may also work with other AMD loaders like [curl](https://github.com/unscriptable/curl) and [backdraft](http://bdframework.org/bdLoad/docs/bdLoad-tutorial/bdLoad-tutorial.html), compatibility isn't ensured though, some plugins may require access to RequireJS internal methods to work.

For info about how to use and/or write plugins, [check the documentation](http://requirejs.org/docs/plugins.html).


# List of plugins curated by the community

 - [Official Plugins](#official)
 - [File Type](#file_type)
 - [Templating](#templating)
 - [Unit Testing](#unit_test)
 - [Script Helpers](#script)
 - [Miscellaneous](#misc)


## <a href="#official" name="official">Official Plugins</a>

 - [domReady](http://requirejs.org/docs/api.html#pageload) by James Burke
   - Waits for the DOM to be ready for modifications. Includes domReady.withResources(), which is RequireJS-specific. However the basic domReady plugin should be usable in other AMD loaders.
 - [i18n](http://requirejs.org/docs/api.html#i18n) by James Burke
   - Localization plugin. Loads dependencies based on the locale.
 - [text](http://requirejs.org/docs/api.html#text) by James Burke
   - Loads dependencies as plain text files.
 - [step](https://github.com/requirejs/step) by James Burke
   - Loads scripts in steps. Only works with AMD loaders that support [module config](http://requirejs.org/docs/api.html#config-moduleconfig), like RequireJS 2.0. Prefer the RequireJS 2.0 [shim config](http://requirejs.org/docs/api.html#config-shim) over this when possible. 
 - [order](http://requirejs.org/docs/api.html#order) by James Burke
   - Evaluate scripts in sequence. Useful for non-AMD modules which should be loaded in sequence. Only works with RequireJS, not other AMD loaders. **Only works in RequireJS 1.0, not in RequireJS 2.0**. Use [shim config](http://requirejs.org/docs/api.html#config-shim) or the step plugin instead.

## <a href="#file_type" name="file_type">File Type</a>
 - [cs](https://github.com/jrburke/require-cs) by James Burke
   - Load CoffeeScript files and also compiles modules into JavaScript during optimization.
 - [amd-loader](https://github.com/guybedford/amd-loader) by Guy Bedford
   - A base plugin helper to easily make template and compiler plugins.
 - [ES6](https://github.com/guybedford/es6) by Guy Bedford
   - Dynamically load and build ES6 modules using Traceur.
 - [CJS](https://github.com/guybedford/cjs) by Guy Bedford
   - Load CommonJS modules from RequireJS dynamically supporting cross origin and builds.
 - [font](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Loads web fonts using the [WebFont Loader API](https://code.google.com/apis/webfonts/docs/webfont_loader.html).
 - [image](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Loads image files.
 - [json](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Loads JSON files and parses it. Converts it into JS during optimization.
 - [mdown](https://github.com/millermedeiros/requirejs-plugins/) by Miller Medeiros
   - Loads Markdown files and compiles into HTML, will also work during optimization.
 - [require-css](https://github.com/guybedford/require-css) by Guy Bedford
   - Fully compatible CSS requiring and build optimization.
 - [require-less](https://github.com/guybedford/require-less) by Guy Bedford
   - Extends require-css, allowing for LESS injection and builds.

## <a href="#templating" name="templating">Templating</a>
 - [jade](https://github.com/rocketlabsdev/require-jade) by Dan Williams
   - For [jade](http://jade-lang.com/) templates.
 - [handlebars](https://github.com/SlexAxton/require-handlebars-plugin) and [sc-handlebars](https://github.com/SlexAxton/sc-handlebars) by Alex Sexton
   - For (Sproutcore) Handlebars Templates
 - [micro-templates](https://github.com/ZeeAgency/requirejs-tpl) by Julien Cabanès
   - Uses [underscorejs](http://documentcloud.github.com/underscore/#template) micro-templates implementation.
 - [micro-templates](https://github.com/eeroan/requirejs-tpl) Updated fork by Eero Anttila. This version works with latest r.js and with both Node and Rhino. The implementation is based on latest text plugin and latest _.template
 - [mustache / hogan](https://github.com/millermedeiros/requirejs-hogan-plugin) by Miller Medeiros
   - For mustache templates, compiles templates during build.
 - [speck] (https://github.com/wshaver/speck) by Will Shaver
   - For using [linkedin dustjs] (https://github.com/linkedin/dustjs) templates in [Backbone] (https://github.com/documentcloud/backbone/) views.

## <a href="#i18n" name="i18n">Localization/Internationalization</a>
 - [l20n](https://github.com/fernandogmar/L20n-RequireJS) by Fernando Gómez
  - Localization with l20n.

## <a href="#unit_test" name="unit_test">Unit Testing</a>

 - [factory](https://github.com/tigbro/requirejs-factory-plugin) by Tobias Bosch  **(Obsolete: Overcome by another project)**
   - Allow calling the module factory function multiple times passing different mock objects.
***

## <a href="#script" name="script">Script Helpers</a>

 - [async](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Load asynchronous scripts (e.g. Google Maps) and also for JSONP.
 - [depend](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Load JS files that have dependencies but aren't wrapped into define calls.
 - [goog](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Load [Google APIs](http://code.google.com/apis/loader/) asynchronously.
 - [noext](https://github.com/millermedeiros/requirejs-plugins) by Miller Medeiros
   - Load scripts without appending the ".js" extension, useful for dynamic scripts.
 - [mootools](https://github.com/xsokev/mootools-requirejs-plugin) by Kevin Armstrong
   - Load mootools classes.
 - [use](http://tbranyen.com/post/amdrequirejs-shim-plugin-for-loading-incompatible-javascript) by Tim Branyen
  - Load JS files that aren't wrapped into define calls with the option to set dependencies and the value that should be used by the module.
 - [wrap](https://github.com/geddesign/wrapjs) by Dave Geddes
  - Wrap regular scripts as AMD modules.
 - [cache](https://github.com/jensarps/AMD-cache) by Jens Arps
  - Store modules in localStorage
 - [feature](https://github.com/jensarps/AMD-feature) by Jens Arps
  - Load different implementations of same functionality by providing an implementation map or feature tests
 - [require-is](https://github.com/guybedford/require-is) by Guy Bedford
  - Conditional script loading and optimizer build variation. Also useful as a base for writing feature-detected polyfills such as [json](https://github.com/guybedford/json).
 - [require-inline](https://github.com/guybedford/require-inline) by Guy Bedford
  - Allows for synchronous inline script requires, useful for instant progressive enhancement of HTML while the HTML page is still streaming.
 - [replace](https://github.com/SBoudrias/require.replace) by Simon Boudrias
  - Modify script paths based on a pattern and value specified. (Useful for third-party i18n sdk)
 - [registry](https://github.com/dmkuznetsov/requirejs-registry) by Dmitry Kuznetsov
  - Wrap for requirejs.config(). Extended work with config.
 - [shim](https://github.com/brettz9/shim/) by Brett Zamir
  - Conditional shim loading, avoiding additional document loads when the feature is already detected as supported
 - [priv](https://github.com/brettz9/asyouwish/tree/master/requirejsPrivPlugin) by Brett Zamir
  - Experimental wrapper for [AsYouWish Firefox add-on](https://github.com/brettz9/asyouwish/) API allowing privileged access to Firefox's internal Addon SDK (also using require() in its own [API](https://addons.mozilla.org/en-US/developers/docs/sdk/latest/)) from regular client-side HTML
 - [amdquery](https://github.com/guybedford/amdquery) by Guy Bedford
  - A small modular jQuery replacement. Includes bridges to Ender modules for DOM manipulation and eventing and allows customization support.
 - [namespace](https://github.com/atesgoral/requirejs-namespace-plugin) by Ates Goral
  - Boilerplate-free creation of nested namespaces.
 - [rq](https://github.com/asengupta/requirejs-q) by Avishek Sen Gupta
  - A RequireJS plugin to transparently load modules which return Q promises.

## <a href="#misc" name="misc">Miscellaneous</a>
 - [locate](https://github.com/atesgoral/requirejs-locate-plugin) by Ates Goral
  - An experimental Service Locator implementation that doesn't require consumer modules to know about a global Service Registry.

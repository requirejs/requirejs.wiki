These are some AMD API providers that can be used after a build is done and no dynamic loading is needed. Typically these AMD API implementations are smaller than RequireJS because they do not do dynamic loading or deferred loading, and they may cut out some other features of RequireJS to get to a smaller size.

* [almond](https://github.com/jrburke/almond): Tracks RequireJS features, but cuts out dynamic loading. See README for full list of restrictions.
* [almond+onResourceLoad](https://github.com/EisenbergEffect/almond): A special fork of almond that adds support for the onResourceLoad callback. Just 4 LOC difference in the source.
* <https://gist.github.com/3861744> AMD in 11 lines of code. No script loading. It offers a valid subset of AMD features for browsers (so you can switch to a loader at any time). Intended for distributing browser builds of your library to folks that don't use a script loader.
* [Vaccine](http://www.vaccinejs.com): Configureable AMD (and CommonJS) shims for libraries. Takes your library's specific needs into account to keep the size as small as possible.

---------

Have a small AMD shim? Add it to the list, and either list the feature restrictions in this page or list them with the implementation in some fashion.
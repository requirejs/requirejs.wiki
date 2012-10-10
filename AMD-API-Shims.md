These are some AMD API providers that can be used after a build is done and no dynamic loading is needed. Typically these AMD API implementations are smaller than RequireJS because they do not do dynamic loading or deferred loading, and they may cut out some other features of RequireJS to get to a smaller size.

* [almond](https://github.com/jrburke/almond): Tracks RequireJS features, but cuts out dynamic loading. See README for full list of restrictions.


---------

Have a small AMD shim? Add it to the list, and either list the feature restrictions in this page or list them with the implementation in some fashion.
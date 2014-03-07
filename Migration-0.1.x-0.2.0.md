# Migrating from `0.1.x` to `0.2.0`

The upgrade to version `0.2.0` involves some changes to the way that the less middleware works.
Unfortunately this includes some changes that need to be made to the way you use the middleware.

## Changed Middleware Arguments

This is the first and most important change that all users of the middleware will need to update.
Previously the source directory was specified in the `options` argument of the middleware like so:

```js
lessMiddleware({
  src: path.join(__dirname, '/public')
})
```

Since the source directory is really a required argument this was a bit of a misnomer.
So starting in version `0.2.0` the first argument to the middleware is the source directory and is required:

```js
lessMiddleware(path.join(__dirname, '/public'))
```

## Splitting Options From Less Options

One of the big pain points with the earlier version of the middleware was the inability to pass options directly to the less parser and compiler.
To fix this there are now three different option objects that get passed into the middleware:

```js
lessMiddleware(source, [{options}], [{parserOptions}], [{compilerOptions}])
```

The `options` objects contains options that are specific to the middleware and have no bearing on the less parser or compiler.
The `parserOptions` and `compilerOptions` do not affect the middleware but are passed into the Less parser and compiler directly.

More information on the option objects can be found in the [readme][readme].

## Changed Options

The following options have been changed from earlier versions:

  * `compress`: Removed from `options`. Can be specified in the `compilerOptions`.
  * `optimization`: Removed from `options`. Can be specified in the `parserOptions`.
  * `paths`: Removed from `options`. Can be specified in the `parserOptions`.
  * `prefix`: Removed in favor of using the `preprocess.path` option. *May make a return depending on how hard it is to implement.*
  * `yuicompress`: Removed from `options`. Can be specified in the `compilerOptions`.
  * `sourceMap`: Removed from `options`. Can be specified in the `compilerOptions`.
  * `dumpLineNumbers`: Removed from `options`. Can be specified in the `parserOptions`.
  * `relativeUrls`: Removed from `options`. Can be specified in the `parserOptions`.
  * `preprocessor`: Moved to be available at `preprocessor.less`.

## Removed Options

While reorganizing, the `treeFunctions` option was removed from the `options`.
Instead custom tree functions can be added directly to `Less` like so:

```js
less.tree.functions.custom = function(){...}
```

## New Options

To make thing easier to extend, a few new options have been added: preprocessing and postprocessing.
Specific [examples][examples] are available on the wiki, but in the following are available:

  * `postprocess.css`: Modifies the compiled css output before being stored.
  * `preprocess.less`: Modifies the raw less before being parsed and compiled.
  * `preprocess.path`: Modifies the less pathname before being loaded from the filesystem.

[examples]: https://github.com/emberfeather/less.js-middleware/wiki/Examples "Examples of using the Less Middleware"
[readme]: https://github.com/emberfeather/less.js-middleware/blob/rewrite/readme.md "Less Middleware Readme"

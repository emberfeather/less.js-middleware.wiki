# Examples of the Less Middleware

The Less middleware is designed to allow for many different types of uses. Herein are some of the more common uses or methods for achieving awesomeness with [Less](http://lesscss.org).

## Different `src` and `dest`

By default, the compiled css files are stored in the same directory as the source files. A `dest` option specifies that the compiled css will be stored in a different directory.

```js
var lessMiddleware = require('less-middleware');

var app = express();
app.use(lessMiddleware(path.join(__dirname, 'source', 'less'), {
  dest: path.join(__dirname, 'public')
}));
app.use(express.static(path.join(__dirname, 'public')));
```

Requests for static assets (like stylesheets) made to the express server use a `pathname` to look up the file. So if the request is for `http://example.com/stylesheets/styles.css` the `pathname` will be `/stylesheets/styles.css`.

The Less middleware uses that `pathname` to determine where to look for Less files. In the example it looks for the Less file at `/source/less/stylesheets/styles.less` and compiles it to `/public/stylesheets/styles.css` to be served by the static middleware.

Using a different `source` and `dest` options causes for more complex directories structures unless you do some preprocessing on the less path. In our example all the less files would need to be under `/source/less/stylesheets/` when you really just want to have all your Less files in `/source/less`. To make this work you can add a preprocess option for the path:

```js
var lessMiddleware = require('less-middleware');

var app = express();
app.use(lessMiddleware(path.join(__dirname, 'source', 'less'), {
  dest: path.join(__dirname, 'public', 'stylesheets'),
  preprocess: {
    path: function(pathname, req) {
      return pathname.replace('/stylesheets', '');
    }
  }
}));
app.use(express.static(path.join(__dirname, 'public')));
```

## Shared Paths for `source` and `dest`

Another way of organizing your Less files is to use a shared path and use separate directories for the Less and CSS files. From this shared root, you would specify a URI style path to the appropriate source and destination sub directories:

```js
var lessMiddleware = require('less-middleware');

var app = express();
app.use(lessMiddleware('/less', {
  dest: '/css',
  pathRoot: path.join(__dirname, 'public')
}));
app.use(express.static(path.join(__dirname, 'public')));
```

This will use Less files from the `/public/less` path to be compiled to `/public/css`.

## Using a temp directory for `dest`

Since less middleware relies on static content to be served by `express.static`, using temp directories requires that you inform the static middleware about the location of the generated files:

```js
var lessMiddleware = require('less-middleware');

var app = express();
var tempDir = path.join(os.tmpDir(), 'css-cache');
app.use(lessMiddleware(path.join(__dirname, 'source', 'less'), {
  dest: tempDir
}));
app.use(express.static(tempDir));
```

Using a temp directory is useful for read-only file systems, such as a Heroku deployment. By using a temp directory the css files can still be written and served.

**Security warning**: Make certain that you use a subfolder within the temp directory so the entire temp directory is not publicly serving.

## Importing less

By default the directory in which the compiled files lives in is already set as an import directive:


### `file1.less`

```css
@import 'file2.less';

body {
  color: @bodyColor;
}
```

### `file2.less`

```css
@bodyColor: #333333;
```

However, you can use the `paths` option if you need to specify other directories in which to search for importable less files.

```js
var lessMiddleware = require('less-middleware');

var app = express();
app.use(lessMiddleware(path.join(__dirname, 'public'), {}, {
  paths: [ path.join(__dirname, 'module', 'less') ]
}));
app.use(express.static(path.join(__dirname, 'public')));
```

### `public/base.less`

```css
@import 'colors';

body {
  color: @bodyColor;
}
```

### `module/less/colors.less`

```css
@bodyColor: #333333;
```

===============

## Using bootstrap

Here's an example on how to use Twitter's bootstrap within an Express.js set-up:

```js
// app.js
var express  = require('express')
  , path     = require('path')
  , app      = express()
  , lessMiddleware     = require('less-middleware');

app.configure(function(){
  // ...
  var bootstrapPath = path.join(__dirname, 'node_modules', 'bootstrap');
  app.use(express.bodyParser());
  app.use(express.methodOverride());
  app.use('/img', express['static'](path.join(bootstrapPath, 'img')));
  app.use(app.router);
  app.use(lessMiddleware(path.join(__dirname,'assets','less'),{
        dest: path.join(__dirname, 'public'),
        preprocess: {
          path: function(pathname, req) {
            return pathname.replace('/stylesheets', '');
          }
        }
    },
    {
      paths: [path.join(bootstrapPath, 'less')],
    }
  ));
  app.use(express['static'](path.join(__dirname, 'public')));
  // ...
});

// ...
```

```css
// assets/less/base.less

@import 'bootstrap';
@import 'responsive';

@bodyBackground: #FAF7EC;
@navbarBrandColor: #989CAE;

.brand {
  font-family: @monoFontFamily;
}
```

**The following has not been updated yet for version 0.2.0:**

### Preprocessing

```js
var lessMiddleware = require('less-middleware');

var app = express();

app.configure(function () {
    // Other configuration here...

    app.use(lessMiddleware({
        source: path.join(__dirname, 'public'),
        preprocessor: function(src, req) {
            if (req.param("namespace")) {
                src = req.param("namespace") + " { " + src + " }";
            }

            return src;
        },
        compress: true
    }));

    app.use(express.static(path.join(__dirname, 'public')));
});
```

### Extending Less

See the page on [extending Less](https://github.com/emberfeather/less.js-middleware/wiki/Extending-Less) for details on adding behavior to the Less library for use with the Less middleware.
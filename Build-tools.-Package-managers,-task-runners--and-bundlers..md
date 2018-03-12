# Package managers

Package managers(`npm`, `bower` and etc.) simplify installing and updating project dependencies, which are libraries such as: `jQuery`, `Bootstrap`, etc - everything that is used on your site and isn't written by you. They don't know how to build projects on their own. What they know is to call `webpack/gulp/grunt` after fetching all the dependencies. 

Browsing all the library websites, downloading and unpacking the archives, copying files into the projects — all of this is replaced with a few commands in the terminal.

* `NPM` stands for: `Node JS package manager` helps you to manage all the libraries your software relies on. You would define your needs in a file called `package.json` and run `npm install` in the command line... then BANG, your packages are downloaded and ready to use. Could be used both for `front-end and back-end` libraries.

* `Bower`: for front-end package management, the concept is same with NPM. All your libraries are stored in a file named `bower.json` and then run `bower install` in the command line.

* `bower` is like `npm`, but builds flattened dependencies trees (unlike `npm` which do it recursively). Meaning `npm` fetches the dependencies for each dependency (may fetch the same a few times), while bower expects you to manually include sub-dependencies. Sometimes `bower` and `npm` are used together for front-end and back-end respectively (since each megabyte might matter on front-end).

* `Yarn`: A new package manager for `JavaScript` published by `Facebook` recently with some more advantages compared to `NPM`. And with `Yarn`, you still can use both `NPM` and `Bower` registry to fetch the package. If you've installed a package before, yarn creates a cached copy which facilitates `offline package installs`.

* `jspm`: is a package manager for the `SystemJS` universal module loader, built on top of the dynamic `ES6` module loader. It is not an entirely new package manager with its own set of rules, rather it works on top of existing package sources. Out of the box, it works with `GitHub` and `npm`. As most of the `Bower` based packages are based on `GitHub`, we can install the those packages using `jspm` as well. It has a registry that lists most of the commonly used front-end packages for easier installation.

# Task Runners

Task runners and build tools are primarily command-line tools. Why we need to use them: In one word: **automation**. The less work you have to do when performing repetitive tasks like **minification, compilation, unit testing, linting** which previously cost us a lot of times to do with command line or even manually.

### Grunt

You can create automation for your development environment to pre-process codes or create build scripts with a config file and it seems very difficult to handle a complex task. Popular in last few years. Every task in Grunt is an array of different plugin configurations, that simply get executed one after another, in a strictly independent, and sequential fashion. Grunt is a tool for running tasks which you’ve defined. And so it might surprise you that out of the box it basically can’t do anything. The reason for this is that Grunt tasks are not defined with JavaScript code, but with configuration objects; they’re defined declaratively. And in order to keep the core Grunt package to a reasonable size, each of these configurations objects are handled by plugins – from watching for changes, to copying and concatenating files. This does have its advantages; there are thousands of plugins, and you can often find one which does what you want without writing any code. The major issue is that if you do want to do something a little unusual, you can’t just write a task in plain ol’ JavaScript. Instead, you’ll have to write your own plugin. And then hope that nobody else ever has to look at your huge configuration file which is littered with obscure options for unmaintained plugins.

GruntJS is a command-line tool for front-end developers to run predefined repetitive tasks. Whereas, tasks are defined declaratively with configuration objects, which are handled by plugins to keep the core package at a sufficient size. It is used to automate JavaScript workflows like concatenating and minifying JS files, carrying out tests, refreshing browser to upload script changes and so on.
Pros:
Huge ecosystem of plugins to perform various tasks at the same time (over 6010 items in Grunt plugin registry)
Cons:
Can become complicated as the configuration grows
Lack of flexibility with uncommon tasks
Tend to outdating
```
grunt.initConfig({
  clean: {
    src: ['build/app.js', 'build/vendor.js']
  },

  copy: {
    files: [{
      src: 'build/app.js',
      dest: 'build/dist/app.js'
    }]
  }

  concat: {
    'build/app.js': ['build/vendors.js', 'build/app.js']
  }

  // ... other task configurations ...

});

grunt.registerTask('build', ['clean', 'bower', 'browserify', 'concat', 'copy']);
```

### Gulp

Automation just like Grunt but instead of configurations, you can write JavaScript with streams like it's a node application. Prefer these days. This is a Gulp sample task declaration. Gulp, like Grunt, is a tool for defining and running tasks. The major difference between Grunt and Gulp is that where Grunt defines tasks declaratively using configuration objects, Gulp defines tasks as JavaScript functions. And since Gulp knows how to handle functions which return streams and promises, you have a lot of flexibility in how you write your tasks. Gulp, like Grunt, has a massive plugin library. But seeing Gulp tasks are just plain old functions, you’ll find you can also use a lot of vanilla node modules for your Gulp tasks too. The biggest issue people have with Gulp is that streams and promises can be a little hard to grok at first. But this is a double edged sword; the practice you’ll get from using them will allow you to better apply them across your other code too.

Eighteen months later after Grunt, GulpJS was released. It is another toolkit for defining and running time-consuming tasks, but it takes a different approach. Comparing Grunt vs Gulp, the core difference is that where GruntJS uses configuration objects to define tasks declaratively, Gulp defines them as JavaScript functions. It builds on top of the piping concepts (sources, filters, sinks), similar to Unix operating systems.
Pros:
Greater clarity of current processes and more control over the flow
Large ecosystem of Gulp plugins, while each of them can accomplish a particular task (over 2770 various plugins for different purposes)
Faster performance due to the stream usage and in-memory operations
Requires less amount of code, comparing to Grunt
Cons:
Initially streams and promises are hard to understand

```js
//import the necessary gulp plugins
var gulp = require('gulp');
var sass = require('gulp-sass');
var minifyCss = require('gulp-minify-css');
var rename = require('gulp-rename');

//declare the task
gulp.task('sass', function(done) {
  gulp.src('./scss/ionic.app.scss')
    .pipe(sass())
    .pipe(gulp.dest('./www/css/'))
    .pipe(minifyCss({
      keepSpecialComments: 0
    }))
    .pipe(rename({ extname: '.min.css' }))
    .pipe(gulp.dest('./www/css/'))
    .on('end', done);
});
```
* `grunt` and `gulp` are task runners to automate everything that can be automated (i.e. compile CSS/Sass, optimize images, make a bundle and minify/transpile it).
* `grunt` vs. `gulp` (is like `configuration` vs. `code`). `Grunt` is based on configuring separate independent tasks, each task opens/handles/closes file. `Gulp` requires less amount of code and is based on Node streams, which allows it to build pipe chains (w/o reopening the same file) and makes it faster.
* `npm/bower` + plugins may replace task runners. Their abilities often intersect so there are different implications if you need to use `gulp/grunt` over `npm` + plugins. But task runners are definitely better for complex tasks (e.g. "on each build create bundle, transpile from ES6 to ES5, run it at all browsers emulators, make screenshots and deploy to dropbox through ftp").
* `browserify` allows packaging node modules for browsers. `browserify` vs `node's` require is actually `AMD` vs `CommonJS`.

# Module Loader/Bundlers

Most projects of any scale will have their code split between a number of files. You can just include each file with an individual <script> tag, however, <script> establishes a new http connection, and for small files – which is a goal of modularity – the time to set up the connection can take significantly longer than transferring the data. While the scripts are downloading, no content can be changed on the page. The problem of download time can largely be solved by concatenating a group of simple modules into a single file, and minifying it. Computers can do that better than you can, and that is why you should use a tool to automatically bundle everything into a single file.

**Then we heard about RequireJS, Browserify, Webpack and SystemJS**

* **RequireJS**: is a JavaScript file and module loader. It is optimized for in-browser use, but it can be used in other JavaScript environments, like Node.
* **Browserify**: set out to allow use of CommonJS formatted modules in the browser. Consequently, Browserify isn’t as much a module loader as a module bundler: Browserify is entirely a build-time tool, producing a bundle of code which can then be loaded client-side. Browserify is a tool for bundling Node packages for the browser. It also happens to work for browser-based apps pretending to be Node packages. This Node-centric philosophy has a number of benefits; bundling an app with Browserify is simple, you can using built-in Node modules like path, and you can use any code you’ve written for Node as is. The downside, of course, is that your Single Page App will generally need types of resources that Node apps won’t: CSS, images and fonts. But this isn’t much of a downside, because a number of people have written plugins which teach Browserify to handle these resources too. There are plugins which let you transform ES6 to ES5, bundle CSS, split your bundle into multiple files, and even make you sandwiches. But given that these plugins are cajoling Browserify into doing something it wasn’t designed for, the configuration can get a little messy. So while Browserify is a wonderful tool for bundling node modules for the browser, if you’re writing a Single Page App then you may prefer a tool designed for bundling anything.
* **Webpack**: It bundles all of your static assets, including JavaScript, images, CSS and more, into a single file. It also enables you to process the files through different types of loaders. You could write your JavaScript with `CommonJS` or `AMD` modules syntax. Initially, Webpack is a module bundler, though it is quite often used instead of Gulp or Grunt task runners. This advanced tool provides developers with control over how it splits the modules, allowing them to adjust builds to particular situations and workaround solutions that don’t function properly out of the box. Comparing `Webpack` vs `Grunt`, the first of those offers more flexibility and advanced functionality for modern front-end projects. It comes with a functional core and can be extended using particular loaders and plugins. Essentially it is used for bundling JavaScript modules with dependencies into files, but for complex JavaScript applications with lots of non-code assets (images, fonts, CSS, etc.) it can provide great benefits. Talking about `Webpack` vs `Gulp` vs `Grunt` performance, the two latter look into a defined path for files that match your configuration, while the Webpack analyzes the whole project. It looks through all the dependencies, processes them with loaders and produces a bundled JS file. **Pros:** 1). The idea of dependency graph in Webpack ensures easier splitting of code, control over assets processing, and elimination of dead assets. 2). Multiple options and features right out of the box. 3).Webpack-dev-server supports hot and live reloading. **Cons:** 1).Initially it is difficult to configure
* **SystemJS**: is a module loader that can import modules at run time in any of the popular formats used today (CommonJS, UMD, AMD, ES6). It is built on top of the ES6 module loader polyfill and is smart enough to detect the format being used and handle it appropriately. `SystemJS` can also transpile ES6 code (with `Babel` or `Traceur`) or other languages such as `TypeScript` and `CoffeeScript` using plugins.

# Scaffolding tools

* `Slush` and `Yeoman`: You can create starter projects with them. For example, you are planning to build a prototype with HTML and SCSS, then instead of manually create some folder like scss, css, img, fonts. You can just install `yeoman` and run a simple script. Then everything here for you.
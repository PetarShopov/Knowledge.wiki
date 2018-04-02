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

# Webpack in details

Webpack is the latest and greatest in front-end development tools. It is a module bundler that works great with the most modern of front-end workflows including Babel, ReactJS, CommonJS, among others.

## Getting Started

### Webpack Conventions

1. Webpack works best with NPM, not Bower
1. Uses a module system (AMD, CommonJS, ES6)

## The most basic of builds:

In your root directory create 2 files: index.html & app.js

### In app.js:
```js
document.write('welcome to my app');
console.log('app loaded');
```
### In index.html:
```html
<html>
  <body>
    <script src="bundle.js"></script>
  </body>
</html>
```
Open your console, and run:
```
webpack ./app.js bundle.js
```
The above command uses the webpack command (webpack) to reference our app file (./app.js) and the last argument is the name of the file that we want Webpack to create for us (bundle.js).

The above command should have created a file called bundle.js that is our first Webpack bundle! Easy huh?

## Defining a config file

A configuration file in Webpack is basically a common.js module. The config file is a place to put all of your configuration, loaders (explained later), and other specific information relating to your build.

In your root directory, create a file called webpack.config.js, and add the following code:
```
module.exports = {
  entry: './app.js',
  output: {
    filename: 'bundle.js'
  }
}
```
**entry** — name of the top level file or set of files that we want to include in our build, can be a single file or an array of files. In our build, we only pass in our main file (app.js).

**output** — an object containing your output configuration. In our build, we only specify the filename key (bundle.js) for the name of the file we want Webpack to build.

Now, to run our app, go to your command line and run the following command:
```
webpack
```
Once a webpack.config file is present, the webpack command will build your application based on the configuration made available in the file.

## Expanding the functionality of our config file and webpack

### Watchmode
With watchmode, Webpack will watch your files and when one of them changes, it will immediately rerun the build and recreate your output file.

There are 2 ways to enable watchmode

1. From the commmand line
```
webpack --watch
```
2. Go into the config file, and add a key called watch, and set it to true
```
module.exports = {
  entry: "./app.js",
  output: {
    filename: "bundle.js"
  }, 
  watch: true
}
```
After watch is set to true, when you run the webpack command, webpack will rebuild your bundle when any of your files change.

### Webpack Dev Server

Webpack has a web server called webpack-dev-server.

From the command line, install webpack-dev-server globally:
```
npm install webpack-dev-server -g
```
From the command line, run the following command:
```
webpack-dev-server
```
If you go to http://localhost:8080/webpack-dev-server/, you should see your application running there, along with any log statements in your app.

From the webpack docs:

'The dev server uses Webpack’s watch mode. It also prevents webpack from emitting the resulting files to disk. Instead it keeps and serves the resulting files from memory.' — This means that you will not see the webpack-dev-server build in bundle.js, to see and run the build, you must still run the webpack command.

With Webpack dev server running, you will notice that if you go back to your app and make a change, the browser will automatically refresh (hot-loading).

The default is to have hot-loading enabled. To disable hot-loading and remove the App Ready status bar at the top, remove the /webpack-dev-server/ from the url, and go to http://localhost:8080/ .

To enable hot-loading and remove the App Ready status bar at the top, terminate the webpack-dev-server and rerun webpack-dev-server with the inline flag:
```
webpack-dev-server --inline 
```
Navigate to http://localhost:8080/. Now you will see that hot-loading is still enabled, but the status bar is now removed.

### Building multiple files

1. Requiring files

Add a file called logger.js to your project.
In logger.js, add the following code:
```js
console.log('logger.js is now loaded...');
```
In app.js, add the following to require the logger.js file at the very top before any other code:
```js
require('./logger');
```
Now, close and rerun webpack-dev-server, you should see ‘logger.js is now loaded’ being logged to the console when you reload http://localhost:8080/webpack-dev-server/.

2.  Adding an additional entry file to our webpack.config.js file

Add a file called global.js to your project. In global.js, add the following code:
```
console.log('global.js is now loaded...');
```
Now, open webpack.config.js, and make the entry key an array:
```js
module.exports = {
  entry: ["./global.js", "./app.js"],
  output: {
    filename: "bundle.js"
  }
}
```
Now, close and rerun webpack-dev-server, you should now also see ‘global.js is now loaded’ being logged to the console when you reload http://localhost:8080/webpack-dev-server/.

### Webpack loaders and preloaders

Loaders are how Webpack learns new functionality.

**From the documentation:** “Loaders allow you to preprocess files as you require() or “load” them. Loaders are kind of like “tasks” are in other build tools, and provide a powerful way to handle frontend build steps. Loaders can transform files from a different language like CoffeeScript to JavaScript, or inline images as data URLs. Loaders even allow you to do things like require() css files right in your JavaScript!”

Below, we will install and use two loaders: Babel and JSHint. Before we start using these loaders, we will install a few npm modules. First, use npm init (answer yes to all questions) to create a package.json file. Then in the terminal, type the following:
```
npm install babel-core babel-loader jshint jshint-loader node-libs-browser babel-preset-es2015 babel-preset-react webpack  --save-dev
```
**babel-core** is the babel npm package

**babel-loader** is the babel module loader for Webpack

**jshint** is a tool that helps to detect errors and potential problems in your JavaScript code

**jshint-loader** is the jshint loader module for Webpack

**node-libs-browser** is a peer dependency of Webpack. It provides certain Node libraries for browser usage.

**babel-preset-es2015** is a babel preset for all es2015 plugins.

**babel-preset-react** is a babel preset for all React plugins.

**— save-dev** saves these modules as development dependencies

#### Using Babel with Webpack:

Now that we have babel installed, let’s write some es6, then include the babel loader.

1. Open logger.js. Delete the console.log statement, and replace it with the following:

```js
let checkName= (firstName, lastName) => {
 if(firstName !== 'nader' || lastName !== 'dabit') {
   console.log('You are not Nader Dabit');
 } else {
    console.log('You are Nader Dabit');
  }
}
checkName('nader', 'jackson');
```

2. Rename logger.js to logger.es6

3. Open webpack.config.js and add babel loader. To add a loader in Webpack, you must first create a key named module that is an object. In the module object, create a key named loaders that is an array. In the array, create an object for each loader. Below we have added the configuration for the babel-loader:

```js
module.exports = {
 entry: ["./global.js" , "./app.js"],
 output: {
   filename: "bundle.js"
 },
 module: {
   loaders: [
     {
       test: /\.es6$/,
       exclude: /node_modules/,
       loader: 'babel-loader',
       query: {
         presets: ['react', 'es2015'] 
       }
     }
   ]
 },
 resolve: {
   extensions: ['', '.js', '.es6']
 },
}
```
As you can see above, we have added three keys to our first loader.

1. **test** — a regular expression that tests what kind of files to run through this loader. As you can see, we have added a regex to test all files with an es6 extension.
1. **exclude** — which files the loader should exclude /ignore. We have added the node_modules folder.
1. **loader** — the name of the loader we are going to use (babel-loader).
1. **query** — You can pass options to the loader by writing them as a query string or by using the query property as we have done above.
1. **cacheDirectory** — Default false. When set, the given directory will be used to cache the results of the loader. Future webpack builds will attempt to read from the cache to avoid needing to run the potentially expensive Babel recompilation process on each run
1. **presets** — lets us use the react and es2015 presets that were installed earlier

We have also added a key named ‘resolve’ to our module.exports object. resolve is a section which lets us specify what kind of file types we can process without specifically giving them a file extension. This will allow us to use syntax such as:
```js
require('./logger');
```
instead of:
```js
require('./logger.es6');
```
We have given ‘resolve’ a key of ‘extensions’ which takes an array of extensions, and we have passed three types of extensions.
We are now ready to rerun Webpack in our project. Close and relaunch the webserver by typing webpack-dev-server, and you should see the new console.log statement of “You are not Nader Dabit”.

Congrats, you are now running babel with Webpack!

#### Preloaders: Using JSHint with Webpack:

We will be utilizing JSHint as a preloader. As you could have probably guessed, preloaders run before loaders do. Change your webpack.config.js to the following, including the preLoaders key:
```js
module.exports = {
 entry: ["./global.js" , "./app.js"],
 output: {
   filename: "bundle.js"
 },
 module: {
   preLoaders: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        loader: 'jshint-loader'

      }
   ],
   loaders: [
     {
       test: /\.es6$/,
       exclude: /node_modules/,
       loader: 'babel-loader',
       query: {
          cacheDirectory: true, 
          presets: ['react', 'es2015'] 
       }
      }
   ]
 },
 resolve: {
   extensions: ['', '.js', '.es6']
 }
}
```
Close and rerun webpack-dev-server. You should see an error message.

### Creating a Start Script

This is actually a feature of npm and the functionality you can use in your package.json file, but it is something worth doing to make your process easier.

In package.json, there is a key called scripts. Delete the contents of the scripts key, and replace it with the following:
```json
"scripts": {
  "start": "webpack-dev-server"
},
```
Now when we need to run webpack-dev-server, we can run the following instead:
```
npm start
```
This will make more sense in the future as we add more options into our webpack-dev-server command, and make it easier to rerun often, but is still nice to have even now.

### Separate production and development Builds
#### Production Webpack bundles

To run a production bundle, letting webpack minify your code, run Webpack with a -p flag:
```
webpack -p
```
This will produce a minified bundle.

#### Working with different config files for production vs development

Install strip-loader:
```
npm install strip-loader --save-dev
```
strip-loader is a loader to strip arbitrary functions out of your production code (we will use this later) .

Create webpack-production.config.js

In webpack-production.config.js, write the following code:
```js
var WebpackStripLoader = require('strip-loader');
var devConfig = require('./webpack.config.js');
var stripLoader = {
 test: [/\.js$/, /\.es6$/],
 exclude: /node_modules/,
 loader: WebpackStripLoader.loader('console.log')
}
devConfig.module.loaders.push(stripLoader);
module.exports = devConfig;
```
1. **WebpackStripLoader** — we require the strip-loader npm module
2. **devConfig** — we require the original webpack configuration file

3. **var stripLoader** — we create a new object, and pass in the test and exclude keys as seen before. Worth noting is the
```js
loader:WebpackStripLoader.loader('console.log')
```
line. Here we are asking strip-loader to remove any console.log statements from our build. WebpackStripLoader.loader() takes any number of arguments.

4. **devConfig.module.loaders.push(stripLoader);** — we push the new object into our loaders array from our original config.

5. **module.exports = devConfig;** — we export our new config object

In the terminal, run:
```
webpack --config webpack-production.config.js -p
```
This runs webpack with the config flag, letting us specify a custom config file. -p minifies the code for production.

Open bundle.js. If you do a find and replace you will notice there are no console.log statements in our bundle.

## Implementing React with Webpack

Now that we have Webpack configured, let’s add React.

First, install react by going to the terminal and entering:
```
npm install react react-dom --save
```
Next, create a file named hello.js, and enter the following code:
```jsx
import React from "react";
export default React.createClass({
 render: function() {
   return (
     <div>
         Hello, {this.props.name}!
     </div>
   );
 },
});
```
Open app.js. Remove the contents of app.js, and replace with the following:
```jsx
import React from "react";
import ReactDOM from "react-dom";
import Hello from "./hello";
ReactDOM.render(
  <Hello name="World" />,
  document.body
);
```
Open webpack.config.js, and change the babel-loader test key to the following array:
```
loaders: [
   {
     test: [/\.js$/, /\.es6$/],
     exclude: 'node_modules',
     loader: 'babel-loader'
   }
 ]
```
This allows for both .js and .es6 files to be passed to babel, letting us use jsx in our code.

Rerun webpack-dev-server, and you should see the following:
```
Hello, World!
```
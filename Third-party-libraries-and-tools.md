# Third Party Libraries and Tools

Add any tools, libraries, APIs etc we're using in Meteor Pi here, along with license details. Partly to give credit, partly to ensure that we're not violating licenses, using commercial software where we should't be, that kind of thing.

## Languages and runtimes
> Not distributed, but required by server and client systems at either build or runtime.

 * [Python 2.7](https://www.python.org/) - runs on the servers to provide the database and API server modules, used by the API client.
 * Javascript
   * [Node.js](https://nodejs.org/) (used to run some of the build tools, in particular those for the web UI)
   * Web Browser Javascript VM (the primary UI is browser based)

## IDEs etc
> These must be optional - it must always be possible to build the entire codebase from a basic linux-like command line (ideally also from OSX and Windows but Linux is the primary target).

 * [PyCharm](https://www.jetbrains.com/pycharm/) - Excellent all-round IDE for Python, [Tom](https://github.com/tomoinn) is using the professional version, but the community edition (which is free in terms of cost) has most of the same functionality when it comes to the Python parts of the project. The professional version includes Javascript and database tooling missing from the community one, it's a paid license but there's the option for a license for non-commercial (i.e. you're not being paid) work on open source projects such as Meteor Pi. The Meteor Pi team can't use that (we're paid) but contributors could potentially do so.

## Build tools
> Necessary software to build the server and client components, including Python modules, web UI and image processing logic.

 * Standard Python tooling (included in Python platform)
   * Setuptools
 * [Virtualenv](https://virtualenv.pypa.io/en/latest/) - Virtualenv is a tool to create isolated Python environments. (not required, but extremely helpful)
 * [Yeoman](http://yeoman.io/) - Yeoman helps you to kickstart new projects, prescribing best practices and tools to help you stay productive.
   * [Yeoman generator-ko](https://github.com/SteveSanderson/generator-ko) - Generator to help stub out projects based on Knockout.
 * [Bower](http://bower.io/) - A package manager for the web.
 * [Grunt](http://gruntjs.com/) - The JavaScript Task Runner.
 * [Gulp](http://gulpjs.com/) - The streaming build system. (used to assemble optimised versions of our web applications, including CSS and JS minification, module separation etc).
 * [Nose](https://nose.readthedocs.org/en/latest/) - Unit testing for Python.
 * [Karma](http://karma-runner.github.io/0.12/index.html) - Unit testing for JavaScript.  
 * [Scons](http://www.scons.org/) - SCons is a replacement for GNU Make.

## Python libraries and server-side components
> Installed on cameras, central server and installed as dependencies of the Meteor Pi client libraries when users install those libraries. We don't directly distribute them, but if someone were to make a product using the Meteor Pi libraries they'd inherit them as dependencies.

 * [Firebird](http://www.firebirdsql.org/) - Firebird is a relational database offering many ANSI SQL standard features that runs on Linux, Windows, and a variety of Unix platforms.
 * [Flask](http://flask.pocoo.org/) - Flask is a microframework for Python based on Werkzeug, Jinja 2 and good intentions.
 * [Tornado](http://www.tornadoweb.org/en/stable/) - Tornado is a Python web framework and asynchronous networking library, originally developed at FriendFeed. (we use this during development, we will almost certainly use LightHTTPD and Apache or similar on the production cameras and central server respectively)

## Location determination
> Runs on the Raspberry Pi in the camera to acquire location from GPS etc.

 * gpsd

## Video processing and analysis
> Tools run on the Raspberry Pi in the camera to perform image analysis and registration.

 * libpng
 * libgsl
 * libav
 * libx264
 * [astrometry.net](astrometry.net) - Automatic determination of camera orientation by star recognition
 * [luvcview](http://sourceforge.net/projects/v4l-lib/files/Luvcview/) - luvcview. We don't depend on this, but we do use source code from it.

## Web client libraries 
> Distributed to client browsers by the camera and central servers. These aren't stored in our source code, they're pulled in by Bower during the build.

 * [RequireJS](http://requirejs.org/) (choice of MIT or new BSD, see [license on github](https://github.com/jrburke/requirejs/blob/master/LICENSE)) - RequireJS is a JavaScript file and module loader. 
 * [JQuery](https://jquery.com/) ([custom license](https://github.com/jquery/jquery/blob/master/LICENSE.txt)) - jQuery is a fast, small, and feature-rich JavaScript library. It makes things like HTML document traversal and manipulation, event handling, animation, and Ajax much simpler with an easy-to-use API that works across a multitude of browsers.
 * [Knockout](http://knockoutjs.com/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Client-side component framework.
 * [JS-Signals](https://millermedeiros.github.io/js-signals/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Custom event/messaging system for JavaScript inspired by [AS3-Signals](https://github.com/robertpenner/as3-signals). Used by Knockout.
 * [Crossroads.js](https://millermedeiros.github.io/crossroads.js/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Crossroads.js is a routing library inspired by URL Route/Dispatch utilities present on frameworks like Rails, Pyramid, Django, CakePHP, CodeIgniter, etc.
 * [Hasher](https://github.com/millermedeiros/hasher/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Hasher is a set of JavaScript functions to control browser history for rich-media websites and applications.
 * [Bootstrap](http://getbootstrap.com/) ([MIT](http://www.opensource.org/licenses/mit-license.php)) - Bootstrap is a sleek, intuitive, and powerful front-end framework for faster and easier web development.
 * [Kendo UI Core](https://github.com/telerik/kendo-ui-core) ([ASL2.0](http://www.apache.org/licenses/LICENSE-2.0.html)) - Kendo UI is everything you need to build sites and apps with HTML5 & JavaScript. Kendo UI Core is the free and open-source version of Kendo UI that provides access to the web's best UI widgets and key framework features, essential for developing great experiences for the web and mobile.
 * [Knockout-Kendo](http://rniemeyer.github.io/knockout-kendo/) ([ASL2.0](http://www.apache.org/licenses/LICENSE-2.0.html)) - A project to create a complete and robust set of Knockout.js bindings for the Kendo UI widgets.
 * [Chart.js](chartjs.org) ([MIT](http://opensource.org/licenses/MIT)) - Simple HTML5 Charts using the canvas element.
 * [Knockout-Postbox](https://github.com/rniemeyer/knockout-postbox) ([MIT](http://opensource.org/licenses/MIT)) - knockout-postbox is a Knockout.js plugin designed to use Knockout's basic pub/sub capabilities to facilitate decoupled communication between separate view models / components.
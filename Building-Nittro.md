If you find yourself needing to do more advanced stuff than just dropping one of the pre-built packages onto your website, you'll probably need to build Nittro on your own. There are multiple ways to achieving this, not to mention the numerous build tools that you can use for this task, so I'll focus on the common tasks you'll need to do:

1. First, if you haven't already done so, create a `bower.json` in your project root. This is easily done using the interactive command `bower init` in your project root.
2. Then install Nittro, obviously. The easiest way to do this is to issue `bower install nittro --save` from the command line in your project root. This will install all of Nittro's packages (nittro-core, nittro-page, nittro-application and nittro) along with dependencies (currently nette-forms and promiz) in the bower_components directory in your project root.
3. Now configure your build tool to create your custom Nittro package. You'll need to concatenate the following files in your build, in the following order:
   * `bower_components/promiz/promiz.js`
   * `bower_components/nette-forms/src/assets/netteForms.js`
   * `bower_components/nittro-core/dist/js/nittro-core.js`
   * `bower_components/nittro-page/dist/js/nittro-page.js`
   * `bower_components/nittro-application/dist/js/nittro-application.js`
   * `bower_components/nittro/dist/js/nittro.js`
   * your application's bootstrap
   * `bower_components/nittro-core/src/js/stack.js` (if you plan on using the [[_stack pattern|_stack]])
4. The stylesheet builds should contain the following files:
   * `bower_components/nittro-page/dist/css/nittro-page.css`
   * `bower_components/nittro/dist/css/nittro.css`

### Notes

#### promiz.js
The promiz.js polyfill is only needed if you need to support platforms that don't have a native Promises/A+ implementation; but since it's pretty lightweight, it's usually a good idea to just put it there and be done with it.

#### netteForms.js
The distribution netteForms.js, if you were to use them without modification, register event handlers on window load. That's bad behaviour and isn't compatible with Nittro. There's a pull request pending to fix this problem, but until it's merged you'll have to fend for yourself. The one change that you (or rather your build script) need to do is comment out the line close to the beginning of the netteForms.js file that says `global.Nette.initOnLoad()`.

#### What can you leave out
Nittro is built to be as customisable as possible, which means that you can only include those parts of the framework which you intend to use.

* You can leave out the `bower_components/nittro/dist/js/nittro.js` and `bower_components/nittro/dist/css/nittro.css` files if you don't intend to use any of the widgets (Dialogs and Paginator)
* You can leave out `bower_components/nette-forms/src/assets/netteForms.js` and `bower_components/nittro-application/dist/js/nittro-application.js` if you don't need to support Forms and Dependency injection. Note that you _can't_ leave these out if you want widget support.

#### Additional libraries
You can, of course, include additional libraries in your build, e.g. jQuery. They can be placed anywhere in your build, but probably before your application's bootstrap if it depends on them. The easiest way to be sure is to put these libraries at the start of your build.

#### Bootstrap
You need to initialise Nittro to make it work. This is done in the bootstrap portion of your build. See the `bower_components/nittro-page/src/js/bootstrap.js` (if you don't use a DI container) and `bower_components/nittro-application/src/js/bootstrap.js` or `bower_components/nittro/src/js/bootstrap.js` files (if you do use DI) to get started. Additionally there's a [[page|Dependency Injection & Bootstrap#bootstrap]] here on the wiki explaining how the bootstrap works and what it does.
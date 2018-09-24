### Getting Nittro

The easiest way to obtain a copy of Nittro is to simply download one of the prebuilt packages available from the [Nittro website](https://www.nittro.org/download). Alternatively, if you're a Bower fan, you can get the same prebuilt packages by running the appropriate `bower install nittro-...` command in your project directory (the available Bower packages are also listed at the download site). Later, when you're ready, you can roll your own custom build using either the online builder that is also available at the download site, or even better, build your custom packages locally using either the Gulp or Grunt plugin.


### Installing Nittro and integrating it with your Nette application

Once you've somehow obtained a Nittro build you need to place the `nittro.min.*` files somewhere within your document root and link Nittro from your layout template like this:

```html
<link rel="stylesheet" type="text/css" href="path/to/nittro.min.css" />
<script type="application/javascript" src="path/to/nittro.min.js" async defer></script>
```

Next, install the Nette Bridges Composer package:

```
composer require nittro/nette-bridges
```

This package provides a number of Latte macros which will come in handy later along with a couple of Traits and a base presenter class which uses said Traits to simplify some of the common tasks you'll be dealing with on the server side of things. If you don't need your base presenter class to extend something different than `Nette\Application\UI\Presenter`, you can simply make it extend `Nittro\Bridges\NittroUI\Presenter` instead; alternatively make your base presenter class use the `Nittro\Bridges\NittroUI\PresenterUtils` Trait and take a look at how the Trait is used in the Nittro base presenter to get started. At the very least you should consider which snippets you wish to redraw by default on every request. The default behaviour is to redraw the `content` snippet. If you need to change that, simply call `$this->setDefaultSnippets(['snippet1', 'snippet2', ...]);` from your base presenter's `startup()` method.

### Do I need `netteForms.js` or `nette.ajax.js` or jQuery or ...?

**No.** Nittro is built to have no outside dependencies on libraries like jQuery (although you may want to use some polyfills if you want to support older browsers). Nittro aims to replace `nette.ajax.js` and if you include both in the same page, things will probably break horribly. And as for `netteForms.js`, it is automatically bundled in both in the prebuilt packages and custom builds made using the online builder as well as builds made using the Gulp or Grunt plugins, so you don't need to load it separately (and in fact you shouldn't, because in order to work in an AJAX environment, the `netteForms.js` asset needs custom initialisation code loaded before it; the builders take care of that for you).
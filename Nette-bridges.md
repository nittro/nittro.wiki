The `nittro/nette-bridges` Composer package provides a DI Extension which will automatically register a number of useful Latte macros, as well as a couple of Traits and a base Presenter class that you can use to simplify backend development.

### Installation
Get the package:
 - **Nette ^2.4 stable**:
   ```bash
   composer require nittro/nette-bridges
   ```
 - **Nette 3.0 alpha and up** (needs `minimum-stability: dev` in `composer.json`):
   ```bash
   composer require nittro/nette-bridges:^2.1
   ```

Next, add `Nittro\Bridges\NittroDI\NittroExtension` to the `extensions` section in your application config file.

### Configuration

If you find that Nittro defines some macros that conflict with your own custom macros or with macros from a third party, you can enable the "no-conflict" mode in your application config:

```neon
nittro:
    noconflict: true
```

All Nittro macros will then be available only with the `ntr.` prefix.
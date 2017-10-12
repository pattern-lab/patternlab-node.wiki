# Pattern Lab Node Public API

## Pattern Lab Node 2.X API

### Instance Methods

``` javascript
// instantiation. assumed first step for below
const config = require('./patternlab-config.json');
const patternlab = require('patternlab-node')(config);
```

``` javascript
// print help
patternlab.help();
```

``` javascript
// build
patternlab.build(callback, deletePatternDir);
```

``` javascript
// build patterns only
patternlab.patternsonly(callback, deletePatternDir);
```

``` javascript
// log version to console
patternlab.version(); // v3.0.0
```

``` javascript
// return package.json version as string
patternlab.v(); // v3.0.0
```

``` javascript
// log available starterkits
// https://api.github.com/search/repositories?q=starterkit+in:name+user:pattern-lab&sort=stars&order=desc
patternlab.liststarterkits(); // [{"name": "starterkit-mustache-demo", "url": "https://github.com/pattern-lab/starterkit-mustache-demo" }, ..] 
```

``` javascript
// load starterkit already available via `node_modules/`
patternlab.loadstarterkit(starterkitname, clean); // void
```

``` javascript
// install plugin already available via `node_modules/`
patternlab.installplugin(pluginname); // void
```

``` javascript
// returns all file extensions supported by installed PatternEngines
patternlab.getSupportedTemplateExtensions(); // ['.handlebars', '.hbs']
```

## Pattern Lab Node 3.X API

### Instance Methods

> All 2.X methods, except where noted below.

build (callback, options)

patternsonly(callback, options)

enablePlugin

disablePlugin

export

getSupportedTemplateExtensions renamed to getsupportedtemplateextensions

serve
 - assumes watch

### Properties

events

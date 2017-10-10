
##### Instance Methods

``` javascript
// instantiation. assumed first step for below
const config = require('./patternlab-config.json');
const patternlab = require('patternlab-node')(config);
```

``` javascript
// print help
patternlab.help(() => {}, getConfiguredCleanOption())
```

``` javascript
// build
patternlab.build(() => {}, getConfiguredCleanOption())
```

``` javascript
// log version to console
patternlab.version(); // v3.0.0
```

``` javascript
// return package.json version as string
patternlab.v(); // v3.0.0
```
> This page is out of date and in need of update. [This issue will resolve it](https://github.com/pattern-lab/patternlab-node/issues/662)

# Known Issues
A known issue may or may not have an associated issue - it could just be a documented "quirk," gap, or oddity of the current system.
* [Some keyboard shortcuts may not work, depending on browser](https://github.com/pattern-lab/patternlab-node/issues/201) 


# Deviations from Pattern Lab PHP
Conscious decisions that are different. Because it's okay to be different. Pattern Lab Node still attempts to adhere to the [published spec](https://github.com/pattern-lab/the-spec/blob/draft/SPEC.md) wherever possible.
* Pattern Lab Node has not implemented [the CSS Rule Saver Feature](http://patternlab.io/docs/advanced-generating-css.html)
* Pattern Lab Node has not implemented [the QR Code Generator](http://patternlab.io/docs/pattern-mobile-view.html). Use BrowserSync!
* Pattern States are applied through `config.json` and not specified by changing file names.
* Pattern Parameter values that are a string are expected to be wrapped in quotes under most circumstances.
* Pattern Lab Node allows for verbose partials. To be documented better...
* ~~Pattern Lab Node supports a [baseurl](https://github.com/pattern-lab/patternlab-node#baseurl)~~


# Deviations from Style Guide Assets Default
A place to document things to reconcile with [the target repository](https://github.com/pattern-lab/styleguidekit-assets-default)

* ~~baseurl~~
* [defaultPattern](https://github.com/pattern-lab/patternlab-node/pull/270)

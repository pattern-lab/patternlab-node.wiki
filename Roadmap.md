#PATTERN LAB NODE ROADMAP
The following is Brian's attempt to forecast future development. This is my internal work direction, so please provide feedback if something needs to be differently prioritized, or [contribute!](https://github.com/pattern-lab/patternlab-node/blob/master/CONTRIBUTING.md)

## v2.X.X (further future)
- [ ] **IN PROGRESS**: [Pattern Engines](https://github.com/pattern-lab/patternlab-node/tree/pattern-engines)
- [ ] ADD Plugin support
- [ ] ADD PLUGIN: [Show "CSS" and "JS" tabs in code section](https://github.com/pattern-lab/patternlab-node/issues/113)
- [ ] ADD PLUGIN [Theme Support](https://github.com/pattern-lab/patternlab-node/issues/136)
- [ ] ADD Figure out how to hook into the [styleguidekit-assets-default](https://github.com/pattern-lab/styleguidekit-assets-default) and [starterkit-mustache-default](https://github.com/pattern-lab/starterkit-mustache-default)
- [ ] ADD: [Support HTML entities within pattern parameters](https://github.com/pattern-lab/patternlab-node/issues/145)
- [ ] ADD: Add more unit tests!
  - [ ] Nav Building / Front end
  - [ ] Rendering Pattern with pattern-specific data
  - [ ] Rendering Pattern with default data
  - [ ] more coverage of getpatternbykey()
- [ ] ADD: Official demo version off of github pages branch?
- [ ] ADD: [Native controls](https://github.com/pattern-lab/patternlab-node/issues/10)

## v1.2.0 (Early 2016)
- [ ] ADD: [Implement pattern state lowest common denominator](https://github.com/pattern-lab/patternlab-node/issues/203)
- [ ] ADD: [Support for Pattern Type View All Pages](https://github.com/pattern-lab/patternlab-node/issues/217)
...
- [ ] ADD: [Restructure filesystem to better align concerns and support upgrades](https://github.com/pattern-lab/patternlab-node/issues/133)
   - [ ] ADD: [meta patterns missing?](https://github.com/pattern-lab/patternlab-node/issues/169)

## v1.1.0 (January 2016)

- [x] ADD: [Implement support for fuzzy pattern partials](https://github.com/pattern-lab/patternlab-node/issues/202)
- [x] FIX: [Patterns incorrectly inheriting styleModifier when it has not been set](https://github.com/pattern-lab/patternlab-node/issues/190)
- [x] FIX: [Fuzzy partial matching should prefer exact match](https://github.com/pattern-lab/patternlab-node/issues/226)
- [x] FIX: [gulpfile: style.css not copied after clean install & browser-sync watching wrong css directory](https://github.com/pattern-lab/patternlab-node/issues/227)
- [x] ADD: [Support Flexible Pattern Lab Filesystem](https://github.com/pattern-lab/patternlab-node/issues/220)
  - [x] FIX: [Config Paths only work with `./` prefix](https://github.com/pattern-lab/patternlab-node/issues/222)
- [ ] **IN PROGRESS** ADD: [Become `require()`-able by allowing to become a dependency](https://github.com/pattern-lab/patternlab-node/issues/221)
- [ ] FIX: [Parameter submission broken](https://github.com/pattern-lab/patternlab-node/issues/240)
- [ ] FIX: [Bug fix #171 - pattern links inside base data object](https://github.com/pattern-lab/patternlab-node/pull/239)



## v1.0.0 (end 2015) - [Issue Filter](https://github.com/pattern-lab/patternlab-node/issues?q=is%3Aopen+is%3Aissue+milestone%3Av1.0.0)
- [X] ADD: [Document pl node features on patternlab.io](https://github.com/pattern-lab/patternlab-node/issues/70)
- [X] ADD: [Consider support for pattern links inside base data object](https://github.com/pattern-lab/patternlab-node/issues/171)
- [X] FIX: [Hiding patterns not working](https://github.com/pattern-lab/patternlab-node/issues/165)
- [X] FINISH: [Add More Unit Tests](https://github.com/pattern-lab/patternlab-node/issues/97)
- [X] FIX: [Look to see if example pattern vendor js needs to be updated ](https://github.com/pattern-lab/patternlab-node/issues/85)
- [X] FIX: [ctrl+shift+0 does not set viewport to 320px per documentation](https://github.com/pattern-lab/patternlab-node/issues/201)
- [X] ADD: [Add note about running some installation commands with admin rights](https://github.com/pattern-lab/patternlab-node/pull/197)
- [X] DEL: Remove https://github.com/pattern-lab/patternlab-node/blob/master/public/data/annotations.js from initial installs.

## v0.15.0 (Mid November 2015)
- [x] SUPPORT: Node v4.X and v5.X
- [x] CLOSE: [PSA: Pattern Lab Node may have trouble installing on Windows with Node 4.X](https://github.com/pattern-lab/patternlab-node/issues/162)
- [x] FIX: [Failed at the contextify@0.1.14 install script 'node-gyp rebuild'](https://github.com/pattern-lab/patternlab-node/issues/180)

## v0.14.0 (end October 2015)
- [x] ADD: [Support for style modifiers](https://github.com/pattern-lab/patternlab-node/issues/95)
- [x] ADD: [Support for styleGuideExcludes](https://github.com/pattern-lab/patternlab-node/issues/158)
- [X] FIX: [ListItems blocks are only parsed when they contain a partial themselves](https://github.com/pattern-lab/patternlab-node/issues/177)

## v0.13.0 (mid October 2015)
- [x] FIX: [Pattern directories with spaces do not display anything after first word](https://github.com/pattern-lab/patternlab-node/issues/138)
- [X] CHG: [Update property priority during of object merge function](https://github.com/pattern-lab/patternlab-node/issues/150)
- [X] ADD: [Support for recursive partial inclusion](https://github.com/pattern-lab/patternlab-node/issues/156)
- [X] FIX: [Improve capitalization across generated menu and styleguide](https://github.com/pattern-lab/patternlab-node/issues/160)

## v0.12.0 (mid September 2015)
- [x] ADD: [Gulp support](https://github.com/pattern-lab/patternlab-node/issues/57)
- [x] ADD: [Reinvestigate page-follow](https://github.com/pattern-lab/patternlab-node/issues/103)
- [x] FIX: [Support the auto-reload and page follow options as part of BrowserSync support ](https://github.com/pattern-lab/patternlab-node/issues/102)
- [x] ADD: [Allow more flexible Mustache partial syntax](https://github.com/pattern-lab/patternlab-node/issues/146)

## v0.11.0 (mid/late August 2015)
- [x] ADD: [Support List Item Data](https://github.com/pattern-lab/patternlab-node/issues/92)
- [x] ADD: [Support for ignoring _directories](https://github.com/pattern-lab/patternlab-node/issues/128)
- [x] ADD: [Support a fluid viewport](https://github.com/pattern-lab/patternlab-node/issues/122)
- [x] FIX: [Found pattern parameter data bleeding into global data object](https://github.com/pattern-lab/patternlab-node/issues/139)

## v0.10.1
- [x] CHECK FOR ANY OTHER MAJOR GAPS TO [PL PHP V1](https://github.com/pattern-lab/patternlab-php)
- [x] BUG: [Lineage not working for patterns with pattern parameters](https://github.com/pattern-lab/patternlab-node/issues/135)
- [x] ADD: Unit test coverage of some of the newer features / newly modular code
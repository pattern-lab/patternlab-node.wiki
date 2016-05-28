#PATTERN LAB NODE ROADMAP
The following is our attempt to forecast future development. Please provide feedback if you feel something needs to be differently prioritized, or [contribute!](https://github.com/pattern-lab/patternlab-node/blob/master/CONTRIBUTING.md)

## v2.X.X (upcoming / future)
- [ ] **IN PROGRESS**: [Pattern Engines](https://github.com/pattern-lab/patternlab-node/tree/pattern-engines)
- [ ] CHG: [Split up patternlab-node for better inclusion in existing projects and add a cli.](https://github.com/pattern-lab/patternlab-node/issues/281)
  - patternlab-node
    - core/*
    - tests/*
    - master instructions
    - **Optional** some sort of CLI generator like [281](https://github.com/pattern-lab/patternlab-node/issues/281) mentions or [edition-php-thin](https://github.com/pattern-lab/edition-php-thin) is doing. Could npm do this? I know yeoman exists too, but I want to avoid even more dependencies. Could we just let the community build this?
  - patternengine-node-\[engine] (if not included in patternlab-node) 
  - edition-node-grunt
    - patternlab-node as dependency
    - patternengine-node-mustache as a default engine dependency (if not included in patternlab-node)
    - namespaced config
    - basic namespaced grunt tasks
    - styleguidekit-assets-default
    - starterkit-mustache-* support
  - **IN PROGRESS** [edition-node-gulp](https://github.com/pattern-lab/edition-node-gulp)
    - [x] patternlab-node as dependency
    - [ ] patternengine-node-mustache as a default engine dependency (if not included in patternlab-node)
    - [x] namespaced config
    - [x] basic namespaced gulp tasks
    - [ ] **IN PROGRESS** styleguidekit-assets-default | @bmuenzenmeyer
    - [x] starterkit-mustache-* support
- [ ] [Show "CSS" and "JS" tabs in code section](https://github.com/pattern-lab/patternlab-node/issues/113)
- [ ] ADD: Official demo version off of github pages branch?

## v1.X.X (upcoming / future)
- [ ] **In Review** FIX: [Patterns with Pattern Parameters Cannot Be Overwritten Downstream](https://github.com/pattern-lab/patternlab-node/pull/277)
- [ ] ADD: [Pattern Lab has no useful error messages for missing meta patterns](https://github.com/pattern-lab/patternlab-node/issues/310)
- [ ] FIX: [Fix #176 infinite reload when index.html is used and custom public/ folder](https://github.com/pattern-lab/patternlab-node/pull/309)

## Unprioritized Enhancements / Ideas
- [ ] ADD: [Native controls](https://github.com/pattern-lab/patternlab-node/issues/10)
- [ ] ADD Plugin support?
- [ ] ADD PLUGIN [Theme Support](https://github.com/pattern-lab/patternlab-node/issues/136)
- [ ] Refactor Nav building logic
- [ ] ADD: [Support HTML entities within pattern parameters](https://github.com/pattern-lab/patternlab-node/issues/145)
- [ ] ADD: Add more unit tests!
  - [ ] Nav Building / Front end
  - [ ] Rendering Pattern with pattern-specific data
  - [ ] Rendering Pattern with default data
  - [ ] more coverage of getpatternbykey()

----

###### Looking for history?
Check out the [CHANGELOG](https://github.com/pattern-lab/patternlab-node/wiki/CHANGELOG) for what's been done recently.
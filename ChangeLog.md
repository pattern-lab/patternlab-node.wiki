<!--
###### v3.X.X
WIP on `dev` not yet released
<h2></h2>
--> 

###### v3.X.X
WIP on `dev` not yet released

- ADD: [Add Prettier](https://github.com/pattern-lab/patternlab-node/pull/777) | @bmuenzenmeyer
- ADD: [Add standard-version](https://github.com/pattern-lab/patternlab-node/pull/778) | @bmuenzenmeyer

<h2></h2>

###### [v3.0.0-alpha.6](https://github.com/pattern-lab/patternlab-node/releases/tag/v3.0.0-alpha.6)
January 16th, 2018

- ADD: [First couple of unit tests for the React engine](https://github.com/pattern-lab/patternlab-node/pull/774) | @geoffp
- CHG: **[Support Async Rendering](https://github.com/pattern-lab/patternlab-node/pull/764)** | @bmuenzenmeyer
- CHG: **[Rework Pattern Parameter Algorithm](https://github.com/pattern-lab/patternlab-node/pull/771)** | @bmuenzenmeyer
- CHG: [Separate `patternlab.js` into two files](https://github.com/pattern-lab/patternlab-node/commit/86233ca5e3ba3c81e88f8d582fec2455d8403ec5) | @bmuenzenmeyer
   - `patternlab.js` now only contains the class
   - `index.js` will contain a cleaner public entry point.
- FIX: [Fix directory duplication when serving files](https://github.com/pattern-lab/patternlab-node/pull/768) | @raphaelokon, @danwhite85 for issue report
- FIX: [Use patterns created by processMetaPattern for rendering](https://github.com/pattern-lab/patternlab-node/pull/770) | @danwhite85
- DEL: [Remove `postinstall.js`](https://github.com/pattern-lab/patternlab-node/pull/757) | @raphaelokon

<h2></h2>

###### [v3.0.0-alpha.5](https://github.com/pattern-lab/patternlab-node/releases/tag/v3.0.0-alpha.5)
November 15th, 2017

- ADD:[Add getDefaultConfig function to core](https://github.com/pattern-lab/patternlab-node/pull/750) | @raphaelokon
- CHG [Add jsdoc comments to annotation_exporter](https://github.com/pattern-lab/patternlab-node/pull/740) | @nielsonm
- CHG [Add jsdoc comments to pattern_engines](https://github.com/pattern-lab/patternlab-node/pull/739) | @nielsonm
- CHG: [Alphabetize and set defaults for `patternlab-config.json`](https://github.com/pattern-lab/patternlab-node/commit/9b8bf2e5d02410f454acefc192fe5be9be6fdfc0) | @bmuenzenmeyer
- CHG: [Update link to configuration documentation in README](https://github.com/pattern-lab/patternlab-node/pull/748) | @raphaelokon
- CHG: [Refactor the root Pattern Lab build into a proper class](https://github.com/pattern-lab/patternlab-node/pull/742) | @geoffp
- CHG: [Improve Logging](https://github.com/pattern-lab/patternlab-node/pull/743) | @bmuenzenmeyer
- FIX: [Prevent pseudopatterns polluting their base patterns](https://github.com/pattern-lab/patternlab-node/pull/744) | @bmuenzenmeyer
- DEL: [Remove the callback from `build` and `patternsonly` in favor of the promise](https://github.com/pattern-lab/patternlab-node/pull/753) | @bmuenzenmeyer 

<h2></h2>

###### [v3.0.0-alpha.4](https://github.com/pattern-lab/patternlab-node/releases/tag/v3.0.0-alpha.4)
October 24th, 2017

- ADD: [Adding better traverse for pattern engines](https://github.com/pattern-lab/patternlab-node/pull/736) | @raphaelokon
- CHG: [Change Travis CI to use scoped @pattern-lab PatternEngines](https://github.com/pattern-lab/patternlab-node/commit/c511e7d06e4303ebfb8d0ef844ad4e196a823720) | @bmuenzenmeyer

<h2></h2>

###### [v3.0.0-alpha.3](https://github.com/pattern-lab/patternlab-node/releases/tag/v3.0.0-alpha.3)
October 20th, 2017

**BREAKING CHANGES**
- [X] ADD: [Move watches and source to public asset copying into core](https://github.com/pattern-lab/patternlab-node/issues/706) | @bmuenzenmeyer
- [X] CHG: [Specify template files via configuration](https://github.com/pattern-lab/patternlab-node/issues/683) | @bmuenzenmeyer
- [X] DEL: [Remove patternengine-node-mustache as shipped with core](https://github.com/pattern-lab/patternlab-node/issues/617) | @bmuenzenmeyer

**INTERNAL**
- [X] ADD: [Config access for pattern engines](https://github.com/pattern-lab/patternlab-node/pull/646) | @geoffp
- [X] ADD: [Alter each engine to spawn its meta patterns if not found](https://github.com/pattern-lab/patternlab-node/issues/611) | @bmuenzenmeyer
- [X] ADD: [Add support for pattern parameter links](https://github.com/pattern-lab/patternlab-node/pull/708) | @dagjaneiro, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)\
- [X] ADD: [Document the public API](https://github.com/pattern-lab/patternlab-node/pull/723) | @bmuenzenmeyer
- [X] ADD: [More helpful json/yaml error messages](https://github.com/pattern-lab/patternlab-node/pull/691) | @phawxby
- [X] feat(package): Add default theme config to patternlab-config.json #731 | @bmuenzenmeyer
- [X] CHG: [Change var to const or let](https://github.com/pattern-lab/patternlab-node/pull/608) | @benhalverson
- [X] CHG: [Improvement to plugin installation, supporting options right on `patternlab-config.json`](https://github.com/pattern-lab/patternlab-node/commit/8f92ec08b1b47dca32d7f4aca16024a1f732bd1f) | @bmuenzenmeyer
- [X] CHG: [Defer pattern engine load to the caller](https://github.com/pattern-lab/patternlab-node/issues/610) | @bmuenzenmeyer
- [X] CHG: [Replace common utils](https://github.com/pattern-lab/patternlab-node/pull/659) | @raphaelokon
- [X] CHG: [Remove excessive logs when bootstrapping core](https://github.com/pattern-lab/patternlab-node/issues/636) | @bmuenzenmeyer
- [X] CHG: [Allow engines to support multple extensions](https://github.com/pattern-lab/patternlab-node/pull/694) | @bmuenzenmeyer
- [X] FIX: [Fix broken lineage unit test(s)](https://github.com/pattern-lab/patternlab-node/pull/640) | @kingofzeal
- [X] DEL: [Finally remove deprecated pattern states logic from `patternlab-config.json` in favor of markdown](https://github.com/pattern-lab/patternlab-node/pull/620) | @benhalverson 

**TOOLING / META**
- [X] ADD: [Add code coverage output to `npm test`](https://github.com/pattern-lab/patternlab-node/pull/622) | @benhalverson @raphaelokon
- [X] ADD: [Added coveralls support](https://coveralls.io/github/pattern-lab/patternlab-node) | @kingofzeal
- [X] ADD: [Add coveralls badge to README)[https://github.com/pattern-lab/patternlab-node/pull/729] | @bmuenzenmeyer
- [X] ADD: [Add an `.nvmrc` file](https://github.com/pattern-lab/patternlab-node/issues/682) | @bmuenzenmeyer
- [X] ADD: [Add package-lock.json support](https://github.com/pattern-lab/patternlab-node/pull/710) | @bmuenzenmeyer, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] CHG: [Pin all dependencies](https://github.com/pattern-lab/patternlab-node/pull/703) | @ms10398, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] ADD: [Add branching scheme to contribution guidelines](https://github.com/pattern-lab/patternlab-node/pull/696) | @tburny
- [X] CHG: [Improved README](https://github.com/pattern-lab/patternlab-node/commit/6e10b68dcd8ce26f962d2ab7e13fea71834e0c6e) and [again](https://github.com/pattern-lab/patternlab-node/pull/725) | @bmuenzenmeyer

<h2></h2>

###### [v2.12.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.12.0)
October 1st, 2017

[Hacktoberfest!](https://hacktoberfest.digitalocean.com/)

- [X] ADD: [Add Stale Bot](https://github.com/pattern-lab/patternlab-node/pull/699) | @bmuenzenmeyer, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] ADD: [Add a version / upgrade check](https://github.com/pattern-lab/patternlab-node/pull/697) | @gillesdemey, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] ADD: [Pass theme from `patternlab-config.json` to client](https://github.com/pattern-lab/patternlab-node/issues/700) | @bmuenzenmeyer, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] CHG: [Update contribution guidelines](https://github.com/pattern-lab/patternlab-node/pull/690) | @prateekiiest, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)
- [X] FIX: [New `data_loader.js` module `loadFile` method loads the wrong file](https://github.com/pattern-lab/patternlab-node/pull/693) | @phawxby, [Hacktoberfest!](https://hacktoberfest.digitalocean.com/)

<h2></h2>

###### [v2.11.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.11.1)
September 19th, 2017 

- [X] FIX: [Data from listItems are not passed through in the loop](https://github.com/pattern-lab/patternlab-node/issues/685) | @bmuenzenmeyer, with report from @bramsmulders

<h2></h2>

###### [v2.11.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.11.0)
September 11th, 2017 

- [X] ADD: [Use js-yaml to parse json, yaml, and yml config files](https://github.com/pattern-lab/patternlab-node/issues/349) | @fillerwriter
- [X] CHG: [Attempt to parse the JSON to see if it is already well formed](https://github.com/pattern-lab/patternlab-node/pull/672) | @cjpete
- [X] FIX: [Fix verbosePartial property](https://github.com/pattern-lab/patternlab-node/pull/675) | @gergan

<h2></h2>

###### [v2.10.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.10.0)
September 1st, 2017

- [X] ADD: [Title is now read from the markdown file, overrides file name](https://github.com/pattern-lab/patternlab-node/pull/678) | @jdagerot
- [X] ADD: [Extra pattern frontmatter added to output](https://github.com/pattern-lab/patternlab-node/pull/678) | @jdagerot
- [X] ADD: [Add Code of Conduct](https://github.com/pattern-lab/patternlab-node/issues/661) | @bmuenzenmeyer, with thanks to all the work Coraline Ada Ehmke does. | [Thread](http://where.coraline.codes/blog/my-year-at-github/)
- [X] FIX: [Fixing URL in Readme](https://github.com/pattern-lab/patternlab-node/pull/666) | @EvanLovely @iansoper


<h2></h2>

###### [v2.9.3](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.9.3)
May 19th, 2017

- [X] FIX: [Multiple pattern parameters down a render tree cause issues](https://github.com/pattern-lab/patternlab-node/pull/663) | @bmuenzenmeyer
  - Shoutout to @c1rrus for finally putting the [starterkit-mustache-acidtest](https://github.com/pattern-lab/starterkit-mustache-acidtest/issues/1) to good use.

<h2></h2>

###### [v2.9.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.9.2)
April 26th, 2017

- [X] FIX: [Fix an order of operations problem between data links and pattern processing](https://github.com/pattern-lab/patternlab-node/commit/893a05b8cdc54ebde4f5cb75ab93bd766a743652) along with a rather awesome [unit test](https://github.com/pattern-lab/patternlab-node/pull/654), the first of its kind directly on `patternlab.js` | @bmuenzenmeyer

<h2></h2>

###### [v2.9.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.9.1)
March 21st, 2017

- [X] CHG: [Revert JSON parsing to stock implementation](https://github.com/pattern-lab/patternlab-node/pull/639) | @bmuenzenmeyer
- [X] CHG: [Improved README](https://github.com/pattern-lab/patternlab-node/commit/6e10b68dcd8ce26f962d2ab7e13fea71834e0c6e) | @bmuenzenmeyer

<h2></h2>

###### [v2.8.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.8.0)
March 2nd, 2017

- [X] ADD: [Option of excluding sub pattern types from the styleguide](https://github.com/pattern-lab/patternlab-node/pull/626) | @AndrewLeedham
- [X] ADD: [Accept either case of styleguideExcludes ](https://github.com/pattern-lab/patternlab-node/issues/627) | @bmuenzenmeyer
- [X] ADD: [Expose getSupportedTemplateExtensions](https://github.com/pattern-lab/patternlab-node/issues/625) | @bmuenzenmeyer
- [X] CHG: [Backported 3.0 improvement to plugin installation, supporting options right on `patternlab-config.json`](https://github.com/pattern-lab/patternlab-node/commit/0b173829edf35783b8c10c539443874a0f251d8f) | @bmuenzenmeyer
- [x] CHG: [Use path.sep to match omitted directories](https://github.com/pattern-lab/patternlab-node/pull/597) | @carlosliu
- [X] FIX: [Race condition when loading starter kits](https://github.com/pattern-lab/patternlab-node/issues/629) | @tburny 

<h2></h2>

###### [v2.7.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.7.2)
January 14th, 2017

- [X] ADD: [chalk must be a dependency](https://github.com/pattern-lab/patternlab-node/pull/594) | @bmuenzenmeyer

<h2></h2>

###### [v2.7.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.7.1)
January 13th, 2017

- [X] ADD: [Hide "All" nav item if JSON flag is set](https://github.com/pattern-lab/patternlab-node/pull/547) | @tommcc
  * Requires a new version of [styleguide-assets-default](https://github.com/pattern-lab/styleguidekit-assets-default)
- [X] ADD: [add .npmignore file to exclude `test/` and a few other files](https://github.com/pattern-lab/patternlab-node/pull/591) | @bmuenzenmeyer
- [X] FIX: [Fix batch of pattenGraph bugs](https://github.com/pattern-lab/patternlab-node/pull/585) | @tburny
- [X] FIX: [Updating an individual pattern breaks viewall page rendering](https://github.com/pattern-lab/patternlab-node/issues/586) | @tburny
- [X] CHG: [Updated repo badge to svg](https://github.com/pattern-lab/patternlab-node/pull/579) | @amilajack

<h2></h2>

###### [v2.7.1-alpha](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.7.1-alpha)
December 19th, 2016

- [X] ADD: [Implement Build Algorithm for Only Changed/Affected Patterns](https://github.com/pattern-lab/patternlab-node/issues/540) | @tburny
- [X] ADD: [Add test cases for @block-partial issue in Handlebars engine](https://github.com/pattern-lab/patternlab-node/pull/548) | @teehemkay
- [X] ADD: [Expose the pattern engines as a property of the patternlab object](https://github.com/pattern-lab/patternlab-node/pull/555) | @bleathem
- [X] ADD: [Add chalk and use it to make the build and engine loading process prettier](https://github.com/pattern-lab/patternlab-node/pull/565) | @geoffp
- [X] FIX: [Default plugins array if none found](https://github.com/pattern-lab/patternlab-node/pull/558) | @giuseppepaul
- [X] FIX: [Fix link to help wanted and up for grabs issues](https://github.com/pattern-lab/patternlab-node/pull/574) | @scottgruber
- [X] CHG: [Finish #565 by replacing our lo-tech color solution found within core/lib/utilities.js](https://github.com/pattern-lab/patternlab-node/pull/568) | @bmuenzenmeyer

<h2></h2>

###### [v2.6.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.6.2)
November 12th, 2016

- [X] FIX: [Fix relativeDepth check](https://github.com/pattern-lab/patternlab-node/pull/500) | @tommcc
- [X] FIX: [View All is not working on some patterns](https://github.com/pattern-lab/patternlab-node/issues/549) | @bmuenzenmeyer

<h2></h2>

###### [v2.6.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.6.1)
November 4th, 2016

_Hacktoberfest!_
- [X] ADD: [Add tap support for unit tests](https://github.com/pattern-lab/patternlab-node/pull/498) | @dbradf
- [X] ADD: [Added patternlab-pattern-before-data-merge event](https://github.com/pattern-lab/patternlab-node/pull/533) | @DavidEmanuelsen
- [X] ADD: [Allow engines to control how output files' code is formatted](https://github.com/pattern-lab/patternlab-node/issues/541) | @geoffp
- [X] FIX: [Fix hidden pattern references across all engines](https://github.com/pattern-lab/patternlab-node/pull/509) | @geoffp
   - **SYNTAX CHANGE** 
       - This means that the previous workaround to include a hidden pattern: `{{> atoms-_icon }}` may now be directly included: `{{> atoms-icon }}`
- [X] CHG: [Better Handle Errors Thrown When Looking for a Deleted/Missing Pattern](https://github.com/pattern-lab/patternlab-node/issues/543) | @bmuenzenmeyer
- [X] CHG: [Convert lineage_hunter_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/502) | @bmuenzenmeyer
- [X] CHG: [Convert list_item_hunter_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/504) | @bmuenzenmeyer
- [X] CHG: [Convert markdown_parser_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/506) | @bmuenzenmeyer
- [X] CHG: [Convert object_factory_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/508) | @bmuenzenmeyer
- [X] CHG: [Convert parameter_hunter_tests.js to use tap/tape to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/525) | @bmuenzenmeyer
- [X] CHG: [Convert pattern_assembler_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/527) | @bmuenzenmeyer
- [X] CHG: [Convert pattern_engines_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/528) | @bmuenzenmeyer
- [X] CHG: [
Convert patternlab_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/529) | @bmuenzenmeyer
- [X] CHG: [
Convert pseudopattern_hunter_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/530) | @bmuenzenmeyer
- [X] CHG: [
Convert style_modifier_hunter_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/531) | @bmuenzenmeyer
- [X] CHG: [
Convert ui_builder_tests.js to use tap/tape](https://github.com/pattern-lab/patternlab-node/pull/532) | @bmuenzenmeyer
- [X] CHG: [Convert engine_handlebars_tests.js to use tape](https://github.com/pattern-lab/patternlab-node/pull/526) | @alexbenic
- [X] CHG: [Convert engine_mustache_tests.js to use tape
](https://github.com/pattern-lab/patternlab-node/pull/524) | @alexbenic
- [X] CHG: [Convert engine_twig_tests.js to use tape](https://github.com/pattern-lab/patternlab-node/pull/523) | @alexbenic
- [X] CHG: [Convert engine_underscore_tests.js to use tape](https://github.com/pattern-lab/patternlab-node/pull/522) | @alexbenic
- [X] CHG: [Add proper jsdoc comments to core/lib/starterkit_manager.js](https://github.com/pattern-lab/patternlab-node/pull/494) | @spezzino
- [X] CHG: [Add proper jsdoc comments to core/lib/pattern_exporter.js](https://github.com/pattern-lab/patternlab-node/pull/495) | @spezzino
- [X] CHG: [Add proper jsdoc comments to core/lib/style_modifier_hunter.js](https://github.com/pattern-lab/patternlab-node/pull/496) | @spezzino
- [X] CHG: [Add proper jsdoc comments to core/lib/plugin_manager.js](https://github.com/pattern-lab/patternlab-node/pull/497) | @spezzino
- [X] DEL: Removed Node 5 from Travis builds per my understanding of [https://github.com/nodejs/LTS](https://github.com/nodejs/LTS) | @bmuenzenmeyer
- [X] DEL: [Removed nodeunit as a devDependency](https://github.com/pattern-lab/patternlab-node/pull/509/commits/a84292f81f363f4bf0c27e54598ac740644c2a3c) | @bmuenzenmeyer
- [X] DEL: [Grunt no longer needed as a devDependency](https://github.com/pattern-lab/patternlab-node/pull/537) | @bmuenzenmeyer

<h2></h2>

###### [v2.6.0-alpha](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.6.0-alpha)
September 27th, 2016

- [X] ADD: [Basic support for frontend and backend plugins](https://github.com/pattern-lab/patternlab-node/issues/432) | @bmuenzenmeyer
   * Wiki: https://github.com/pattern-lab/patternlab-node/wiki/Creating-Plugins
   * First Plugin / Reference Plugin: [Plugin Node Tab](https://github.com/pattern-lab/plugin-node-tab)
- [X] ADD: [Add ability to beautify code pane output](https://github.com/pattern-lab/patternlab-node/pull/449) | @gael-boyenval
- [X] FIX: [defaultPattern is not rendering on styleguide view](https://github.com/pattern-lab/patternlab-node/issues/467) | @bmuenzenmeyer
- [x] FIX: [styleModifiers are not included in pseudo patterns](https://github.com/pattern-lab/patternlab-node/issues/474) | @bmuenzenmeyer
- [X] FIX: [Alter postinstall to support editions being installed as dependencies](https://github.com/pattern-lab/patternlab-node/issues/478) | @bmuenzenmeyer
- [x] CHG: [Make listStarterkits return an array of repo objects](https://github.com/pattern-lab/patternlab-node/issues/463) | @raphaelokon
- [X] CHG: [Make the absence of source/_data/listitems.json a warning instead of an error](https://github.com/pattern-lab/patternlab-node/issues/475) | @bmuenzenmeyer

<h2></h2>

###### [v2.5.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.5.1)
September 2nd, 2016

- [X] REFIX: [StyleModifier included patterns pollute other pattern inclusions](https://github.com/pattern-lab/patternlab-node/commit/b0060865e633a2b011a3eee094b15235a4313cda) | @bmuenzenmeyer
- [X] FIX: [blank page display with deep included patterns](https://github.com/pattern-lab/patternlab-node/issues/461) | @bmuenzenmeyer

<h2></h2>

###### [v2.5.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.5.0)
August 31st, 2016

- [X] FIX: [Allow pattern includes and data within pattern meta/head and meta/foot](https://github.com/pattern-lab/patternlab-node/issues/410) | @bmuenzenmeyer
- [X] FIX: [Pattern Type View All not working](https://github.com/pattern-lab/patternlab-node/issues/452) | @bmuenzenmeyer
- [X] FIX: [Typo in README](https://github.com/pattern-lab/patternlab-node/pull/454) | @jeremykenedy
- [X] ADD: [Add warning about too-deep-nested patterns](https://github.com/pattern-lab/patternlab-node/commit/59dc7e35cc6735669abdefeb76ff661297a66860) | @bmuenzenmeyer
- [X] FIX: [StyleModifier included patterns pollute other pattern inclusions](https://github.com/pattern-lab/patternlab-node/issues/444) | @bmuenzenmeyer
- [X] FIX: [Pseudo-Pattern links 404 on the styleguide](https://github.com/pattern-lab/patternlab-node/issues/458) | @bmuenzenmeyer


<h2></h2>

###### [v2.4.4](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.4.4)
August 25th, 2016

- [X] FIX: [Attempt to single-thread pattern lab builds and clean up between them](https://github.com/pattern-lab/patternlab-node/issues/450) | @bmuenzenmeyer
- [X] CHG: [Support patternengine name rather than file extension in the template tab](https://github.com/pattern-lab/patternlab-node/issues/447) | @geoffp

<h2></h2>

###### [v2.4.3](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.4.3)
WIP on `dev` not yet released

- [X] FIX: [Fix regression with styleguideExcludes not rendering on the menu](https://github.com/pattern-lab/patternlab-node/pull/440) | @bmuenzenmeyer
- [X] FIX: [Fix unstable file watches by making file writes synchronous](https://github.com/pattern-lab/patternlab-node/issues/439) | @bmuenzenmeyer
- [X] FIX: [Tests for Underscore, Handlebars, and Twig fail](https://github.com/pattern-lab/patternlab-node/issues/438) | @bmuenzenmeyer
- [X] ADD: [Added all patternengines as part of travis pre-install](https://github.com/pattern-lab/patternlab-node/commit/80c9c97c3392f0cec270107230e08bac9c010c81) | @bmuenzenmeyer
- [X] FIX: [Pattern Links in "view all" ignore configured outputFilePaths](https://github.com/pattern-lab/patternlab-node/issues/437) | @geoffp

<h2></h2>

###### [v2.4.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.4.2)
August 17th, 2016

- [X] FIX: [Better handle missing outputfile suffixes](https://github.com/pattern-lab/patternlab-node/issues/433) | @bmuenzenmeyer

<h2></h2>

###### [v2.4.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.4.1)
August 16th, 2016

- [X] FIX: [loadstarterkit failed with "TypeError: Path must be a string.](https://github.com/pattern-lab/patternlab-node/issues/429) | @nilshartmann
- [X] FIX: [Cannot navigate using data.links - again](https://github.com/pattern-lab/patternlab-node/issues/428) | @bmuenzenmeyer

<h2></h2>

###### [v2.4.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.4.0)
August 15th, 2016

- [X] ADD: [Implement npm postinstall script that loads installed starterkit right away](https://github.com/pattern-lab/patternlab-node/issues/362) | @bmuenzenmeyer
- [X] ADD: [Hide underscored directories from the navigation altogether](https://github.com/pattern-lab/patternlab-node/issues/408) | @e2tha-e
- [X] CHG: Rewrote `ui_builder.js` for more unit-testable, more maintainable structure. | @bmuenzenmeyer
  - [Implement SubType Documentation](https://github.com/pattern-lab/patternlab-node/issues/360)
  - **Known Issues**: [Subtype View all is not at the end of the menu](https://github.com/pattern-lab/patternlab-node/issues/423)
  - **Please report** any issues you see with Pattern Lab frontend after upgrading.
- [X] FIX: [Pattern markdown files with no description text render raw text into description field](https://github.com/pattern-lab/patternlab-node/issues/396) | @bmuenzenmeyer - includes `js-yaml` dependency for more robust annotation and frontmatter yaml parsing. Paves the way for [full yaml support](https://github.com/pattern-lab/patternlab-node/issues/349) soon!
- [x] FIX: [Cachebuster not outputting on view-all pages](https://github.com/pattern-lab/edition-node-gulp/issues/56) | @bmuenzenmeyer, reported by @brianjhanson
- [X] FIX: [Error Parsing link.patterns inside `.json`](https://github.com/pattern-lab/patternlab-node/issues/409) | @bmuenzenmeyer
- [X] CHG: [Rename `findPartial` to `getPartial`](https://github.com/pattern-lab/patternlab-node/issues/407) | @e2tha-e
- [X] ADD: [Added an underscore unit test](https://github.com/pattern-lab/patternlab-node/pull/417) | @geoffp
- [X] ADD: [Missing user-editable header / footer error handling](https://github.com/pattern-lab/patternlab-node/pull/420) | @geoffp
- [X] FIX: [Remove dead code and correct upgrade instructions](https://github.com/pattern-lab/patternlab-node/issues/405) | @bmuenzenmeyer, reported by @josketres

<h2></h2>

###### [v2.3.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.3.0)
Jul 25th, 2016

- [X] FIX: [Allow Pattern Groups (atoms, molecules, etc...) to not be Prefixed with Two Integers and a Hyphen](https://github.com/pattern-lab/patternlab-node/commit/c35e4babbeb10ab9ad758dc13014c4cf0d4f76e1) | @bmuenzenmeyer
- [x] ADD: [Parse _data/*.json files into a single data object, excluding listitems.json](https://github.com/pattern-lab/patternlab-node/pull/400) | @stevemartin
- [x] ADD: [Configurable output file suffixes](https://github.com/pattern-lab/patternlab-node/pull/401) | @bmuenzenmeyer
- [x] FIX: [Remove a typo](https://github.com/pattern-lab/patternlab-node/pull/403/commits/881737b0d86cdb45f3a73de5b05c39b225632c62) | @e2tha-e

<h2></h2>

###### [v2.2.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.2.1)
July 18th, 2016

- [X] ADD: [Parse _annotations/*.md files into a single annotations array](https://github.com/pattern-lab/patternlab-node/pull/387) | @stevemartin
- [X] FIX: [styleguideExcludes excludes pattern folders from navigation](https://github.com/pattern-lab/patternlab-node/pull/397) | @geoffp

<h2></h2>

###### [v2.2.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.2.0)
July 13th, 2016

- [X] ADD: [Initial support for Pattern Subtype Documentation Markdown](https://github.com/pattern-lab/patternlab-node/pull/390/commits/e0b62e4a37f6e14cb77c30cebdc6f8d0b5c6ebc4) | @bmuenzenmeyer
  - Does not yet display on main styleguide screen
- [x] FIX: [Fix issue with annotations not parsing correctly if already valid json](https://github.com/pattern-lab/patternlab-node/pull/390/commits/e9ed6a1afb4b47564486bf219176bd93b1ece168) | @bmuenzenmeyer
- [X] DEL: [Remove an unused dependency](https://github.com/pattern-lab/patternlab-node/pull/390/commits/e0b62e4a37f6e14cb77c30cebdc6f8d0b5c6ebc4) | @bmuenzenmeyer

<h2></h2>

###### [v2.1.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.1.1)
July 6th, 2016

- [X] CHG: [Markdown & frontmatter parsing improvements](https://github.com/pattern-lab/patternlab-node/pull/382) | @bmuenzenmeyer
  - Parses markdown even when no frontmatter exists 
  - No longer attempts to strip quotes from frontmatter values
  - Unit test coverage

<h2></h2>

###### [v2.1.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.1.0)
July 3rd, 2016

- [x] ADD: [More shields for the README](https://github.com/pattern-lab/patternlab-node/commit/a525628fa8d442759f18bd02808bc1445acb39fa) | @bmuenzenmeyer
- [x] CHG: [Refactored frontmatter / markdown parser into a shared library](https://github.com/pattern-lab/patternlab-node/commit/80c28e8d2cc08929c97e6240deabe47c739d35ab) | @bmuenzenmeyer
- [X] ADD: [Parse patternState out of pattern.md frontmatter](https://github.com/pattern-lab/patternlab-node/commit/80c28e8d2cc08929c97e6240deabe47c739d35ab) | @bmuenzenmeyer
- [X] WARN: [Added deprecation warning of old patternStates configuration](https://github.com/pattern-lab/patternlab-node/commit/9a33208affd25d959e7b7ffcbe8a328dc6aa2400) | @bmuenzenmeyer
- [X] ADD: [Broke out patternengine-node-mustache tests into own file](https://github.com/pattern-lab/patternlab-node/commit/92b70538edca19d742aa387115f9dd74ed1d21af) in attempt to fix better cover a fix for #377 | @bmuenzenmeyer

<h2></h2>

###### [v2.0.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.0.1)
June 26th, 2016

- [X] DEL: [Removed the media query hunter as not on spec](https://github.com/pattern-lab/patternlab-node/pull/372) | @james-nash

<h2></h2>

###### [v2.0.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.0.0)
June 21st, 2016

- [X] ADD: [Better error handling around JSON](https://github.com/pattern-lab/patternlab-node/commit/b7797c78fe7ddf1ba85ec744d8589976730c4da4) | @bmuenzenmeyer 
- [X] ADD: [Support patternBreadcrumb as object](https://github.com/pattern-lab/patternlab-node/commit/29438741a9c318e87516e87f9fc68d8d35f18d78) | @bmuenzenmeyer

<h2></h2>

###### [v2.0.0-alpha2](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.0.0-alpha.2)
June 20th, 2016
- [X] CHG: Added callback hooks to build and buildPatterns methods
- [x] CHG: More explicitly deleting `paths.public.patterns/` when told to do so 
- [x] ADD: [Support a clean option when loading starterkits](https://github.com/pattern-lab/patternlab-node/pull/367) | @bmuenzenmeyer - note, this feature seems a bit buggy. feedback welcome
- [X] FIX: [Support expanding link.patterPartial links inside listitems.json](https://github.com/pattern-lab/patternlab-node/pull/369) | @bmuenzenmeyer
- [x] DEL: [Remove baseUrl](https://github.com/pattern-lab/patternlab-node/issues/365) | @bmuenzenmeyer
- [x] ADD: [Core spec enhancements: `defaultPattern` and `defaultShowPatternInfo` config options](https://github.com/pattern-lab/patternlab-node/commit/49538bd93bd6cd0281dbdb1c3d7d8139fd0ce5f4) | @bmuenzenmeyer
<h2></h2>

###### [v2.0.0-alpha](https://github.com/pattern-lab/patternlab-node/releases/tag/v2.0.0-alpha) - [relevant pull request](https://github.com/pattern-lab/patternlab-node/pull/361)
June 11th, 2016
- [x] ADD: Template rendering extracted into Pattern Engines | @geoffp
  - Mustache Engine | @geoffp
  - Handlebars Engine | @geoffp
  - Underscore Engine | @geoffp
  - Twig Engine | @geoffp
- [x] ADD: Patterns engines are searched for alongside core and the consumer (usually an edition) | @geoffp
- [x] CHG: Improved pattern object, with a better constructor and engine interface| @geoffp
- [x] CHG: Moved utility functions into their own file | @geoffp
- [x] CHG: Refactor UI builder into its own file | @geoffp
- [x] DEL: Removed all styleguide code | @bmuenzenmeyer
- [x] DEL: Removed all `public/` code | @bmuenzenmeyer
- [x] DEL: Removed all `source/` code | @bmuenzenmeyer
- [x] DEL: Removed gulp and grunt CLI tasks in favor of editions| @bmuenzenmeyer
- [x] CHG: Massive Refactor from pattern.key to pattern.patternPartial to align with styleguide-assets-default | @bmuenzenmeyer
- [x] CHG: Refactor UI navigation to align with styleguide-assets-default | @bmuenzenmeyer
- [x] CHG: Refactor lineage to align with styleguide-assets-default | @bmuenzenmeyer
- [x] CHG: Refactor patternName to align with styleguide-assets-default | @bmuenzenmeyer
- [x] CHG: Refactor expected location of meta patterns to align with stylguide-assets-default | @bmuenzenmeyer
- [x] ADD: Enhance annotations to support `.md` | @bmuenzenmeyer
- [x] ADD: Support `.md` pattern descriptions | @bmuenzenmeyer
- [x] ADD: Support starterkits | @bmuenzenmeyer
- [x] ADD: Support pattern breadcrumbs | @bmuenzenmeyer
- [x] ADD: Better error handling around expected files / engines | @bmuenzenmeyer & @geoffp
- [x] CHG: Hopefully improve cross-platform support by always using Node API for pathing | @bmuenzenmeyer & @geoffp
- [x] FIX: countless bugs! | @bmuenzenmeyer & @geoffp
- [x] FIX: [View all pages are not completely rendered](https://github.com/pattern-lab/patternlab-node/pull/323) | reported on 1.X by @hinok - fixed manually

<h2></h2>

###### [v1.3.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.3.0)
April 16th, 2016
- [x] CHG: [Improvements to paramtoJson](https://github.com/pattern-lab/patternlab-node/pull/293) | @e2tha-e
- [x] ADD: [Test to show support for #145 - Support HTML entities within pattern parameters](https://github.com/pattern-lab/patternlab-node/pull/307) | @james-nash
- [x] FIX: [Pattern States Should Always Inherit to Consuming Patterns, Not Just When The Consuming Pattern Has a State](https://github.com/pattern-lab/patternlab-node/issues/313) | @bmuenzenmeyer via Jesse

<h2></h2>

###### [v1.2.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.2.2)
April 4th, 2016
- [x] FIX: [Underscored Patterns are being built on the UI](https://github.com/pattern-lab/patternlab-node/issues/300) | @bmuenzenmeyer

<h2></h2>

###### [v1.2.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.2.1)
March 27th, 2016
- [x] FIX: [Remove extra '>' from body tag](https://github.com/pattern-lab/patternlab-node/pull/294) | @tannerhodges
- [x] FIX: [fix documentation links in the header bar](https://github.com/pattern-lab/patternlab-node/pull/295) | @stevedesmond-ca

<h2></h2>

###### [v1.2.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.2.0)
March 11th, 2016
- [x] DEL: [Remove CHANGELOG in favor of Wiki](https://github.com/pattern-lab/patternlab-node/issues/268) | @bmuenzenmeyer
- [x] FIX: [Whitespace is not consistent across files](https://github.com/pattern-lab/patternlab-node/issues/274) | @geoffp & @bmuenzenmeyer
- [x] FIX: [BrowserSync still happens on the outer frame after full refresh on pattern](https://github.com/pattern-lab/patternlab-node/issues/273) | @geoffp
- [X] CHG: [More robust pattern parameter to json conversion](https://github.com/pattern-lab/patternlab-node/pull/276) | @e2tha-e
- [x] ADD: [Added meta patterns](https://github.com/pattern-lab/patternlab-node/issues/169) | @bmuenzenmeyer
- [x] ADD: [Added cacheBuster support](https://github.com/pattern-lab/patternlab-node/commit/d167a97b694d73987a2de43f58f07fcfb2a38b58) | @bmuenzenmeyer
- [x] CHG: [Restructure filesystem to better align concerns and support upgrades](https://github.com/pattern-lab/patternlab-node/issues/133) | @bmuenzenmeyer
- [x] ADD: [Support for configuring a default pattern in config.json](https://github.com/pattern-lab/patternlab-node/pull/270) | @geoffp
- [x] CHG: [Namespacing config settings](https://github.com/pattern-lab/patternlab-node/issues/192) | @bmuenzenmeyer
- [x] ADD: [Implement pattern state lowest common denominator](https://github.com/pattern-lab/patternlab-node/issues/203) | @bmuenzenmeyer
- [x] CHG: [`.gitignore` changes: `Thumbs.db` and `public` directory (with all subdirectories and files)](https://github.com/pattern-lab/patternlab-node/pull/283) | @zacanger
- [x] ADD: [Add js directory to watch:all grunt task](https://github.com/pattern-lab/patternlab-node/commit/c53440a73838fa4bdef97624ae2d8ef42e6cdd71) | @bmuenzenmeyer

<h2></h2>   
 
###### [v1.1.3](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.1.3)
February 26th, 2016 
- [x] ADD: [Support for Pattern Type View All Pages](https://github.com/pattern-lab/patternlab-node/issues/217)

<h2></h2>   
 
###### [v1.1.2](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.1.2)
February 22nd, 2016 
- [x] ADD: [BrowserSync still happens on the outer frame after full refresh on pattern](https://github.com/pattern-lab/patternlab-node/issues/273)
- [x] FIX: [Update destination of fonts to public.fonts](https://github.com/pattern-lab/patternlab-node/pull/262)
- [x] ADD: [Better regex and tests for pattern parameter parsing](https://github.com/pattern-lab/patternlab-node/pull/263)

<h2></h2>  

###### [v1.1.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.1.1)
February 15th, 2016 
- [x] FIX: [Alternate Patterns Are Added to the End of Styleguide and not Inline with their Parent Pattern](https://github.com/pattern-lab/patternlab-node/issues/242)

<h2></h2>  

###### [v1.1.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.1.0)
February 8th, 2016 

- [x] ADD: [Implement support for fuzzy pattern partials](https://github.com/pattern-lab/patternlab-node/issues/202)
- [x] FIX: [Patterns incorrectly inheriting styleModifier when it has not been set](https://github.com/pattern-lab/patternlab-node/issues/190)
- [x] FIX: [Fuzzy partial matching should prefer exact match](https://github.com/pattern-lab/patternlab-node/issues/226)
- [x] FIX: [gulpfile: style.css not copied after clean install & browser-sync watching wrong css directory](https://github.com/pattern-lab/patternlab-node/issues/227)
- [x] ADD: [Support Flexible Pattern Lab Filesystem](https://github.com/pattern-lab/patternlab-node/issues/220)
  - [x] FIX: [Config Paths only work with `./` prefix](https://github.com/pattern-lab/patternlab-node/issues/222)
- [x] ADD: [Become `require()`-able by allowing to become a dependency](https://github.com/pattern-lab/patternlab-node/issues/221)
- [x] FIX: [Parameter submission broken](https://github.com/pattern-lab/patternlab-node/issues/240)
- [x] FIX: [Bug fix #171 - pattern links inside base data object](https://github.com/pattern-lab/patternlab-node/pull/239)

<h2></h2>

###### [v1.0.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v1.0.0)
December 8th, 2015

- [X] ADD: [Document pl node features on patternlab.io](https://github.com/pattern-lab/patternlab-node/issues/70)
- [X] ADD: [Consider support for pattern links inside base data object](https://github.com/pattern-lab/patternlab-node/issues/171)
- [X] FIX: [Hiding patterns not working](https://github.com/pattern-lab/patternlab-node/issues/165)
- [X] FINISH: [Add More Unit Tests](https://github.com/pattern-lab/patternlab-node/issues/97)
- [X] FIX: [Look to see if example pattern vendor js needs to be updated ](https://github.com/pattern-lab/patternlab-node/issues/85)
- [X] FIX: [ctrl+shift+0 does not set viewport to 320px per documentation](https://github.com/pattern-lab/patternlab-node/issues/201)
- [X] ADD: [Add note about running some installation commands with admin rights](https://github.com/pattern-lab/patternlab-node/pull/197)
- [X] DEL: Remove https://github.com/pattern-lab/patternlab-node/blob/master/public/data/annotations.js from initial installs.

<h2></h2>

###### [v0.15.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.15.1)
November 25th, 2015
- FIX: Resolve issue with styleModifiers not being replaced when the partial has spaces in it.
- ADD: Support multiple styleModifier classes using the | pipe syntax
- FIX: Resolve issue with styleModifiers not being applied correctly when mixed with pattern parameters

<h2></h2>

###### [v0.15.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.15.0)
November 12th, 2015
- [x] SUPPORT: Node v4.X and v5.X
- [x] CLOSE: [PSA: Pattern Lab Node may have trouble installing on Windows with Node 4.X](https://github.com/pattern-lab/patternlab-node/issues/162)
- [x] FIX: [Failed at the contextify@0.1.14 install script 'node-gyp rebuild'](https://github.com/pattern-lab/patternlab-node/issues/180)

<h2></h2>

###### [v0.14.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.14.0)

- [x] ADD: [Support for style modifiers](https://github.com/pattern-lab/patternlab-node/issues/95)
- [x] ADD: [Support for styleGuideExcludes](https://github.com/pattern-lab/patternlab-node/issues/158)
- [X] FIX: [ListItems blocks are only parsed when they contain a partial themselves](https://github.com/pattern-lab/patternlab-node/issues/177)

<h2></h2>

###### [v0.13.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.13.1)
October 14th, 2015
- FIX: Allow verbose partials for list items

<h2></h2>

###### [v0.13.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.13.0)
October 6th, 2015
- [x] FIX: [Pattern directories with spaces do not display anything after first word](https://github.com/pattern-lab/patternlab-node/issues/138)
- [X] CHG: [Update property priority during of object merge function](https://github.com/pattern-lab/patternlab-node/issues/150)
- [X] ADD: [Support for recursive partial inclusion](https://github.com/pattern-lab/patternlab-node/issues/156)
- [X] FIX: [Improve capitalization across generated menu and styleguide](https://github.com/pattern-lab/patternlab-node/issues/160)

<h2></h2>

###### [v0.12.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.12.0)
September 20th, 2015
- [x] ADD: [Gulp support](https://github.com/pattern-lab/patternlab-node/issues/57)
- [x] ADD: [Reinvestigate page-follow](https://github.com/pattern-lab/patternlab-node/issues/103)
- [x] FIX: [Support the auto-reload and page follow options as part of BrowserSync support ](https://github.com/pattern-lab/patternlab-node/issues/102)
- [x] ADD: [Allow more flexible Mustache partial syntax](https://github.com/pattern-lab/patternlab-node/issues/146)

<h2></h2>

###### [v0.11.0](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.11.0)
August 25th, 2015
- [x] ADD: [Support List Item Data](https://github.com/pattern-lab/patternlab-node/issues/92)
- [x] ADD: [Support for ignoring _directories](https://github.com/pattern-lab/patternlab-node/issues/128)
- [x] ADD: [Support a fluid viewport](https://github.com/pattern-lab/patternlab-node/issues/122)
- [x] FIX: [Found pattern parameter data bleeding into global data object](https://github.com/pattern-lab/patternlab-node/issues/139)

<h2></h2>

###### [v0.10.1](https://github.com/pattern-lab/patternlab-node/releases/tag/v0.10.1)
August 9th, 2015
- [x] CHECK FOR ANY OTHER MAJOR GAPS TO [PL PHP V1](https://github.com/pattern-lab/patternlab-php)
- [x] BUG: [Lineage not working for patterns with pattern parameters](https://github.com/pattern-lab/patternlab-node/issues/135)
- [x] ADD: Unit test coverage of some of the newer features / newly modular code

<h2></h2>

[Prior to v0.10.1 releases](https://github.com/pattern-lab/patternlab-node/releases?after=v0.10.1)
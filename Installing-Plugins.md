> Deep dive into plugins at [the Creating plugins wiki page](https://github.com/pattern-lab/patternlab-node/wiki/Creating-Plugins)

Plugins are installed using two steps:

1. Install into `/node_modules` from npm

   ```
   npm install plugin-node-tab
   ```

   This will pull down the plugin from the npm registry and run it's own postinstall, if any.

2. Install into your Pattern Lab instance
   
   ```
   npm run postinstall
   ```

   This will run Pattern Lab Core postinstall to pick up the new plugin. 

   > Command line support is coming soon!
> Deep dive into plugins at [the Creating plugins wiki page](https://github.com/pattern-lab/patternlab-node/wiki/Creating-Plugins)

Plugins are installed using two steps (plugin-tab example():

1. Install via npm

   ```
   npm install @pattern-lab/plugin-tab
   ```

   This will pull down the plugin from the npm registry

2. Install the plugin within Pattern Lab (gulp example)

   ```
   gulp patternlab:installplugin --plugin=@pattern-lab/plugin-tab
   ```

Refer to the plugin's installation instructions for more options, if any.


   > Command line support is coming soon!
> **Plugin support is still in alpha.** Try it out and provide feedback!

##### Reference Implementation

You can find the first Node plugin at https://github.com/pattern-lab/plugin-node-tab which is well-commented and covers both frontend and backend needs.

### Backend Plugin Anatomy


#### Events


### Frontend Plugin Anatomy

Plugins need to output their configuration and files to the Pattern Lab frontend in order to be found and initialized. Study  [plugin-loader.js](https://github.com/pattern-lab/styleguidekit-assets-default/blob/master/src/js/plugin-loader.js) to better understand how to load templates, stylesheets, and javascript from your plugin.

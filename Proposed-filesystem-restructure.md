_The goal is to most closely align with the filesystem of PL PHP when it makes sense_, as part of [#133](https://github.com/pattern-lab/patternlab-node/issues/133)

```
./
├── core
|   ├── lib
|   |   └── <current builder code> #133
|   ├── source
|   |   ├── <most of current source dir> #133
|   |   └── _meta
|   |       └── _meta #169
|   ├── styleguide
|   |   └── <moved from public/styleguide> #229
|   └── templates
|       └── <moved from source/_patternlab-files> #133
├── source #TBD (gen into here upon first run, or let someone start hacking) #133
├── public
├── config.json, grunt|gulp files, package.json, etc
```

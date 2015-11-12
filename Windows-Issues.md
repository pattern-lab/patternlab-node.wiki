If you encounter issues installing patternlab node...

such as

```
npm ERR! Failed at the contextify@0.1.14 install script 'node-gyp rebuild'.
```

Please first  check your version of node and look into whether or not you can upgrade.

`node -v`

* I've confirmed `v0.14.0` and lower of patternlab node to work with Node 0.12.X and lower.
* I've confirmed `v0.15.0` and above of patternlab node to work with Node 4.X and 5.X

Check out this great [Windows troublshooting](https://github.com/nodejs/node-gyp/issues/629#issuecomment-153196245), you are not alone.


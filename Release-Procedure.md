# Release Procedure

* Make sure all tests pass at https://travis-ci.org/eider-rpc/eider-js
* Increment `"version"` in `package.json` and `VERSION` in `eider-rpc.js`
* `npm publish`
* Verify upload to https://www.npmjs.com/package/eider-rpc
* Commit locally
* Push to GitHub
* Create new release and tag at https://github.com/eider-rpc/eider-js/releases

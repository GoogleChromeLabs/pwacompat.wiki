Instructions on building `pwacompat.min.js`.

# Release

This process will be replaced with a proper NPM step, Real Soon Now(TM).

1. Merge with `browserify`

  ```bash
  $ browserify pwacompat.js > tmp.js
  ```

2. Compile intermediate code with [Closure Compiler](https://closure-compiler.appspot.com/home).

  ```
  // ==ClosureCompiler==
  // @compilation_level ADVANCED_OPTIMIZATIONS
  // @output_file_name pwacompat.min.js
  // ==/ClosureCompiler==

  // code here
  ```

3. Save and commit as `pwacompat.min.js`

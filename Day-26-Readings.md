## 22 Mon 19
* **webpack** is a static module bundler for modern JavaScript applications
    * Entry - which module webpack should use to begin building out its internal dependency graph
    * Output - property tells webpack where to emit the bundles it creates and how to name these files.
    * Loaders - allow webpack to process other types of files and convert them into valid modules that can be 
                consumed by your application and added to the dependency graph
    * Plugins - leveraged for bundle optimization, asset management and injection of environment variables
      * need to require() it and add it to the plugins array
    * Mode - set this to either development, production or none, you can enable webpack's built-in optimizations 
             that correspond to each environment
    * Browser Compatibility - ES5 compliant - needs Promise for import() and require.ensure()

* Configuration of Webpack
  * webpack will assume the entry point of your project is src/index and will output the result in dist/main.js
* React
  * Recommended to use JSX with React
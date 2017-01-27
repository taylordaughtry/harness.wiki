Harness relies on [Gulp.js](http://gulpjs.com/) for running its tasks. (Grunt vs Gulp was debated, and it was decided that Gulp is easier for newcomers to grasp quickly and begin working productively.) Harness uses many common gulp modules to accomplish the task of building your files.

Here's what happens when you run `npm run watch`:

First, NPM sees that `watch` is an NPM script, and executes that script. (`package.json` line 39). The gulp tasks you see are executed synchronously:

2. `gulp clean` removes any harness-compiled files from your `basePaths.dest` directory
3. `gulp scripts` Runs JSHint on your JS files in the `source/js` directory, compresses them, combines them into one file, and places it into your `basePaths.dest` directory.
4. `gulp styles` Combines your CSS files (in stylus format), compiles them into native CSS, and places them into your `basePaths.dest`
5. `gulp watch` runs the `watch` task, which monitors your files for changes, and recompiles them.
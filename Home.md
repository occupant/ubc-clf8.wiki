# Welcome to the ubc-clf8 wiki!

## Continuous integration and testing
* Travis CI for testing install and gulp tasks
* Snyk for node.js dependancy security tests (could be replaced with a service like David)

## npm modules
* gulp - task runner
* gulp-autoprefixer - adds vendor prefixes to into
* gulp-cssnano - minifies into
* gulp-rename - allows file renaming
* gulp-sass - compiles SASS and SCSS files into CSS files
* gulp-sourcemaps - adds sourcemaps to compiled css files (allowing compiled source to reference build files for bug tracing)

## gulp tasks
Running these commands from the command line will kick off the following tasks;
* `gulp` - compiles and autoprefixes `MAIN.scss`, begins `watch` task to compile CSS on SCSS file change. Final output is a minified and a non-minified CSS file with an attached sourcemap in the 'dist/css' directory.
* `gulp styles` - compiles and autoprefixes `MAIN.scss`. Output is a non-minified CSS file with an attached sourcemap in the 'dist/css' directory.
* `gulp minify` - minifies `ubcclf.css` in the 'dist/css' directory, saves result as `ubcclf.min.css`
* `gulp watch` - begins `watch` task to compile CSS on SCSS file change.
* `gulp lint` - checks the SCSS source formatting against predefined rules.
* `gulp sassdoc` - generates documentation from SCSS inline comments using [sassdoc](http://sassdoc.com)
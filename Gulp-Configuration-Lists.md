List of configuration for Gulp:

    var gulp = require('gulp');
    var sass = require('gulp-sass');


#Basic Usage

Gulp task executes when you type `gulp` in the terminal.

    gulp.task('default',function() {
        console.log("Hello World!");
    });


Gulp **namespaces** can be used in the terminal to execute a command. In this case, `gulp styles` is usable:

    gulp.task('styles',function() {
        console.log('Do something with stylesheets.');
    });


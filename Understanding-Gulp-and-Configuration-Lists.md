#Gulp Plugins and Initialization
    
To initialize the gulp plugins, do the following command:

    var gulp = require('gulp');
    var sass = require('gulp-sass');
    var autoprefixer = require('gulp-autoprefixer');

Here's a list of what it does:

||Name||Required||Description||
|gulp|Yes|Required to run gulp|

#Basic Usage

Gulp task executes when you type `gulp` in the terminal.

    gulp.task('default',function() {
        console.log("Hello World!");
    });


Gulp **namespaces** can be used in the terminal to execute a command. In this case, `gulp styles` is usable:

    gulp.task('styles',function() {
        console.log('Do something with stylesheets.');
    });


#Configuring Namespaces

Configuring namespaces will allow developers to create execution, depending where these gulp namespaces has been called. Here's a demo of how `default` will execute multiple tasks, according to the namespace given:

    gulp.task('default',['styles','scripts','plugins']);

###Configuring SASS files and reporting:

    gulp.task('sass',function() {
        gulp.src('sass/**/*.scss')
            .pipe(sass().on('error',sass.logError))
            .pipe(autoPrefixer())
            .pipe(gulp.dest('./css'))
    });

###Watching files:

    gulp.task('default',function() {
        gulp.watch(''sass/**/*.scss',['styles']);
    });


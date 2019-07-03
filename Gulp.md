The theme includes a `./gulpfile.js`, which contains [Gulp](http://gulpjs.com/) tasks for: 

- processing Sass files 
- generating the Pattern Lab style guide
- watching for changes made to Sass and Twig files and automatically running the above tasks
- running [Browsersync](https://www.browsersync.io/) to automatically update all connected browsers.


## Configuring the gulpfile to work with your project

The gulpfile reads a separate configuration file, `gulp-options.yml`, which can be used to configure project-specific options. The options are documented in that file.

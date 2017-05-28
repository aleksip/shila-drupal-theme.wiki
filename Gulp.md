The theme includes a `./gulpfile.js`, which contains [Gulp](http://gulpjs.com/) tasks for: 

- processing Sass files 
- generating the Pattern Lab style guide
- watching for changes made to Sass and Twig files and automatically running the above tasks
- running [Browsersync](https://www.browsersync.io/) to automatically update all connected browsers.


## Configuring the gulpfile to work with your project

### `config.browserSync.proxyTarget` 

Change this to point to your development web server.


### `config.browserSync.proxyReqHeaders.host`

Change this to the host name of the Drupal site the theme is used in.


### `config.drush.alias`

Change this to the Drush alias of the Drupal site the theme is used in.


## Gulp tasks

```bash
$ gulp watch
```

Sets up Browsersync and Sass/Twig file watchers. This is the default task, which is called if you run `gulp` without any parameters.

```bash
$ gulp sass
```

Processes all Sass files.

```bash
$ gulp pl:generate
```

Generates the Pattern Lab style guide. Pattern Lab must be installed and configured as instructed in the theme's README.

```bash
$ gulp drush:cr
```

Runs Drush to clear the caches of the configured Drupal site.

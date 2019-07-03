Simplified directory structure:

```
├── dist
│   ├── _patterns
│   │   ├── [patternType]
│   │   │   ├── [patternSubtype]
│   │   │   │   ├── [pattern]
│   │   │   │   └── ...
│   │   │   └── ...
│   │   └── ...
│   ├── css
│   ├── images
│   ├── js
│   └── sass
│       └── partials
└── templates
```


## `./dist/`

The `dist` directory contains the part of the theme that can be used in Pattern Lab, independently of Drupal.

The directory is called `dist` to make the Shila theme repository installable as a StarterKit.

When Pattern Lab is installed in the theme directory, the `dist` directory should be configured to be Pattern Lab's `source` folder.

Although the name of the directory and the structure below it are based on Pattern Lab's requirements, Pattern Lab integration is completely optional.


## `./dist/_patterns/`

The `_patterns` directory contains subdirectories for the different atomic design pattern types (components): atoms, molecules, organisms, templates and pages.

Each pattern type directory contains pattern subtype directories, which are used to group together related patterns. 

Finally, each pattern subtype directory contains pattern directories ([[component folders|Components#component-folders]]).


### Twig namespaces

Pattern type directories are registered as Twig namespaces (`@atoms`, `@molecules`, `@organisms` and `@templates`) in Drupal by the [Component Libraries](https://www.drupal.org/project/components) module, which is required for the theme to function properly. The mapping is configured in `./shila_theme.info.yml`.

Twig templates (both Drupal templates and component templates) can then refer to component files using the namespace instead of the full path. Pattern Lab supports these namespaces as well. This documentation also uses these namespaces when referring to component files.


## `./dist/css/`

The `css` directory contains all CSS files used by Drupal (and/or Pattern Lab, with some exceptions). This includes both files processed from Sass and standalone CSS files.


## `./dist/images/`, `./dist/js/`

These directories contain all globally available images and JavaScript.


## `./dist/sass/`

The `sass` directory contains the main Sass files which are processed into the final CSS files used by the theme. The main Sass files are used to pull together relevant Sass partials, and should normally contain only `@import` rules.


## `./dist/sass/partials/`

The `partials` directory contains Sass partial files, which can be made either globally available by `_imports.scss` or available only to specific types of components by the main Sass files.
 

### `./dist/sass/partials/_imports.scss`

The `_imports.scss` file imports all Sass files that should be globally available, such as frameworks like shila-css. `_imports.scss` itself is imported by all main Sass files as the first imported Sass partial. It must not generate any CSS.

`_imports.scss` can also contain globally available Sass variables, including default variable overrides. This means that it is the main file used to configure the theme's CSS output.


## `./dist/_[annotations|data|layouts|macros|meta]/`, `./dist/styleguide/`

These directories contain files used by Pattern Lab. For more details, please refer to the relevant Pattern Lab documentation.


## `./templates/`

The `templates` directory contains standard Drupal templates picked up by Drupal. The templates are grouped in subfolders in similar fashion to Drupal core themes.

Almost all of these Drupal template files are so called '[presenter templates](https://micahgodbolt.com/blog/a-new-design-system-architecture/)'. This means that they don't contain HTML, instead they use Twig's `embed` and `include` statements to pull in components from `./dist/_patterns`. They usually also pass variables to the components, and often first process these variables in some way.

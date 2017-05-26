Components (patterns) are UI elements that are used to construct full web pages. In this theme components are designed and built using [[atomic design methodology|Principles#atomic-design-methodology]]. This means (among other things) that every component is categorized as an atom, molecule, organism or template and placed in a [[specific location|Directory-Structure#dist_patterns]] in the theme's [[directory structure]].


## Components should not be Drupal specific

The HTML part of a component is rendered from a Twig template. Even though they are currently packaged in a Drupal theme, Shila component templates should **not** use any Drupal specific Twig [functions](https://www.drupal.org/docs/8/theming/twig/functions-in-twig-templates) or [filters](https://www.drupal.org/docs/8/theming/twig/filters-modifying-variables-in-twig-templates) provided by Drupal core, or the many available Twig extension contrib modules. This way it is possible to use the same components in any kind of Twig project (a Symfony application, for example).

The only exception is that the `Attribute` object can be used, as `Attribute` will hopefully be eventually released as an independent Drupal component.

The use of Drupal specific Twig is allowed in Drupal templates, which are located in the `./templates/` directory.


## Component folders

Each component has its own folder (directory). Atoms may make an exception, as they are basic HTML elements, and in most cases it is not practical to create separate folders and files for all of them.

A component folder contains all resources related to that particular component. In this theme this means at least the following types of files:

- Twig template file
- Sass partial files
- Pattern Lab data files
- [[UI Patterns]] definition file
- JavaScript files
- CSS files
- image files.


## Naming conventions

### Machine name

Components should have a reasonably short lower-case machine name. Dashes should be instead of underscores to separate different parts of the name.

Example:

```
card
```


### Folder and file names

The machine name should be used to name the component folder and should be used as a part of all appropriate component file names.

A `shila-` namespace prefix is added to the machine name when it is used in folder and file names. This prefix is used to distinguish base Shila components from site specific components, which should have their own prefix.

Example:

```
shila-card/_shila-card.scss
shila-card/shila-card.twig.html
shila-card/shila-card.ui_patterns.yml
```

Although Pattern Lab does not currently properly support the `.html.twig` extension for Twig files, the theme uses it because it is used by Drupal and is a convention recommended by the Symfony project.


### CSS selector names

The machine name should be used as the BEM block selector name of the component.

Example:

```css
.card {}
.card__image {}
.card__body {}
```


## Including and embedding component files

Both Drupal theme templates and component templates should `include`and `embed` component files using Twig namespaces:

```
@[patternType]/[patternSubtype]/[pattern]/[fileName]
```

Example:

```twig
{% include '@molecules/components/shila-card/shila-card.html.twig' %}
```

## Internal component layout

Components are responsible for their internal layout. Components might have several internal layouts, especially in responsive designs. As components can not know how they will be used as part of a larger context, these internal layouts are implemented as mixins in a separate Sass partial file. Layout files should contain only mixins and should not generate any CSS when added to another file using `@import`.


### Layout file names

Layout file names should add a `-layout` suffix to the component's machine name.

Example:

```
shila-card-layout.scss
```


### Layout mixin names

Layout mixin names should have the component's machine name as a prefix and `-layout` as a suffix. The simplest form contains just the prefix and the suffix.

Example:

```scss
@mixin card-layout() {}
@mixin card-breakpoint-layout() {}
```


### Layout classes

When possible, components should provide classes for applying layouts. These classes should `@include` the corresponding layout mixin. The BEM modifier name of the layout class should be prefixed with `layout-`.

Example:

```scss
.card--layout-horizontal {
  @include card-breakpoint-layout('horizontal');
}
```


### Using component layouts

Component layouts can be applied either by adding layout modifier classes to HTML, or by including the layout mixin from an external component's Sass file.

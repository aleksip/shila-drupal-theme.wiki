The theme defines four regions (areas where Drupal can place content) in `shila_theme.info.yml`: Header, Content, Footer and Off Canvas.

Simplified global page HTML structure:

```html
<html>
  <body>
    <div class="page">
      <header class="page-header">{{ header }}</header>
      <main class="page-content">{{ content }}</main>
      <footer class="page-footer">{{ footer }}</footer>
    </div>
    <div class="off-canvas">{{ off_canvas }}</div>
  </body>
</html>
```

The only region that is always rendered is the Content region. All other regions are optional, and will not be rendered in HTML if they are not used.

All regions have their respective component. The Header, Content and Footer regions are wrapped in a page component.

The Off Canvas region is meant mainly for navigation that can be displayed on demand, usually only on devices with small screens. The theme includes a basic configurable 'hamburger' menu implementation for displaying and hiding the Off Canvas region.


### Related files

Global page structure related Drupal templates can be found in `./templates/layout/` and components in `@organisms/global/`. Global page level layout rules are in `@templates/_global-layout.scss`.

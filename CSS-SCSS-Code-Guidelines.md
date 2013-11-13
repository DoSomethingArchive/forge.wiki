## Organization (Directory Structure)
We have strict rules on where code should be added to Neue to keep things organized. Here's a quick overview:

 - assets: This is where the finished product lives.
    - images: images should live in here. keep site-wide image resources in the root directory, and categorize other images either as a placeholder or by a section of the website.
    - coffee: all scripts should be placed in here. this folder will be compiled into neue.js. vendor scripts (such as jQuery plugins) should be placed in vendor and will be concatenated first.
 - scss: This is where we make things pretty. If adding SCSS partials, be sure to also reference them from neue.scss.
    - globals: Variables and mix-ins. no styles should be defined here.
    - vendor: Third-party code, such as Bourbon or the Meyer Reset
    - _main: Site-wide styles, such as page chrome and the grid.
    - _patterns: Reusable interface patterns
    - _pages: Page-specific styles.
    - neue.scss: The "Makefile" for our outputted CSS.
    - ie.scss: Any overrides for IE 9 or lower should be located here.

## Coding Style
 - We write our styles in [SCSS](http://sass-lang.com/) syntax.
 - Use soft-tabs with a two space indent.
 - Put spaces before `{` in rule declarations. Put spaces after `:` in property declarations.
 - Use hex color codes (for example, `#000` or `#18408b`) unless using `rgba`.
 - Use rems for sizing elements, unless a size should be proportional to the font-size of the element, in which case use ems. Avoid using absolute pixels for sizing.
 - Use `//` for comment blocks (instead of /* */).
 - Document styles with KSS.

Here's some nice CSS:
```css
// This is a good example!
.styleguide-format {
  border: 1px solid #0f0;
  color: #000;
  background: rgba(0,0,0,0.5);
}
```

## Code Structure
 - Any $variable or @mixin that is used in more than one file should be put in globals/variables.scss. Otherwise it should be placed at the top of the section where it is used.
 - Always use re-usable elements rather than building an interface from scratch. If building an override for a specific page, prefix the class with the page title. For example, `.campaign--header`.
 - Never style `js-` prefixed classes. Use `is-` prefixed styles when CSS and JS interact.
 - Classes should always be namespaced by a "module" to protect them from collisions.

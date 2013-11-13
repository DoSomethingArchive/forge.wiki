Organization (Directory Structure)
----------------------------------
We have strict rules on where code should be added to Neue to keep things organized. Here's a quick overview:

 - assets: This is where the finished product lives.
    - images: images should live in here. keep site-wide image resources in the root directory, and categorize other images either as a placeholder or by a section of the website.
    - coffee: all scripts should be placed in here. this folder will be compiled into neue.js. vendor scripts (such as jQuery plugins) should be placed in vendor and will be concatenated first.
 - scss: this is where we make things pretty. If adding SCSS files, be sure to also reference them from neue.scss.
    - globals: variables and mix-ins. no styles should be defined here.
    - vendor: third-party code, such as Bourbon or the Meyer Reset
    - _main: site-wide styles
    - _patterns: reusable interface patterns
    - _pages: override for page-specific styles. All page specific styles should be prefixed, for example: .pagename--classname.
    - _js: styles used for javascript modules
    - neue.scss: the "makefile" for our outputted CSS.
    - ie.scss: any overrides for IE 9 or lower should be located here.
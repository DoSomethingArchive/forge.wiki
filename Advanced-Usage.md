You can also integrate Neue into your own SCSS/JavaScript build process. For SCSS, include Neue's main SCSS file and set where your local copy of Neue is located:
```scss
$neue-path: "bower_components/neue"; // used by URL helper functions
@include "bower_components/neue/scss/neue";
```

You can also include _only_ Neue's helper mixins, variables, and functions by including only `helpers.scss`:
```scss
$neue-path: "bower_components/neue"; // used by URL helper functions
@include "bower_components/neue/scss/helpers";
```

For JavaScript, you can include Neue as an [AMD module](http://requirejs.org/docs/whyamd.html) using [RequireJS](http://requirejs.org). Add Neue to your path and include the `"main"` module (or selectively include specific modules that you need):
```js
require.config({
  paths: {
    "neue": "bower_components/neue/js"
  }
});

require("neue/main");
```
Be sure to include the bundled `js/vendor/modernizr.js` in your page's `<head>`.
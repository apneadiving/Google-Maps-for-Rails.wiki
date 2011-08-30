## CSS and JS Loading

You can prevent the `gmaps4rails.css` file from being included by passing `false` as a second argument.

You can prevent:

* www.google.com/jsapi

* gmaps4rails.js

* google-maps-utility-library-v3.googlecode.com/svn/tags/markerclusterer/1.0/src/markerclusterer.js

from being included if you set `enable_js` to `false` as a third argument.

     <%  enable_css = false
         enable_js  = false %>
     <%= gmaps( data_hash, enable_css, enable_js)          %>
     <%= gmaps4rails( markers_json, enable_css, enable_js) %>

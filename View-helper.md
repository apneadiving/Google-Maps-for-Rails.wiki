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

## Overriding CSS or JS

If you want to adjust the width or height then make sure you run the generator and then edit he css or js accordingly

     rails generate gmaps4rails:install

If you are running Rails 3.1 or above make sure you restart your rails server to pick up the new files.
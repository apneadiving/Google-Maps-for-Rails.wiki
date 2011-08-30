Before v1.0.0, adding multiple maps on a single page was a pain and adding maps from different providers was impossible.

This has now been fixed even though the initial API slightly changed.

There are few cases to distinguish, relative to the proper js files inclusion.

## Default implementation

### Same Map API
Displaying a second map on the same page involves natural constraints:

* passing a different `id` to the second map

* telling explicitly that the js files shouldn't be loaded twice

This results in:

    <%= gmaps(:markers     => {:data => @json1 },
              :map_options => { :auto_adjust => true }) %>
    <%= gmaps(:markers     => @json2 },
              :map_options => { :id => "second_map", :center_on_user => true, :zoom => 5 },
              :scripts     => :none ) %>

Keep in mind the gem's conventions:

* when you don't pass any `id` in the  `map_options`, the map's id will be `map`

* all javascript objects relative to maps are stored in the `Gmaps` object. To access these, simply type: `Gmaps.the_map_id`. So by default, it's `Gmaps.map`

This is especially helpful for callbacks or customization.

### Adding map from different map providers:

This involves two constraints:

* having a different `id` for the second map

* loading the necessary js

This results in:

    <%= gmaps(:markers     => {:data => @json1 },
              :map_options => { :auto_adjust => true }) %>
    <%= gmaps(:markers     => @json2 },
              :map_options => { :id => "second_map", :provider => "openlayers" },
              :scripts     => :api) %>
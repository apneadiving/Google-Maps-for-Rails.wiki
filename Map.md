## Default Configuration
Here are the defaults used for the map:

    container_id:        "map_container",
    id:               "gmaps4rails_map",
    type:             "ROADMAP",   // HYBRID, ROADMAP, SATELLITE, TERRAIN
    center_latitude : 0,
    center_longitude: 0,
    disableDefaultUI: false,
    disableDoubleClickZoom: false,    
    draggable: true,
    mapTypeControl:  null,        // display the map type dropdown, unless set to false it will be displayed
    detect_location: false,        // should the browser attempt to use geolocation detection features of HTML5?
    center_on_user: false,         // centers map on the location detected through the browser
    zoom :            1,           // initial zoom
    maxZoom:       null,           //max zoom level
    minZoom:       null,           //min zoom level   
    auto_adjust:   true,           //adjust the map to the markers if set to true
    auto_zoom:     true            //comes with auto_adjust. Choose whether or not you want to use an automatic zoom or the one you set in the 'zoom' option.
    bounds:  []                    //adjust map to these limits. Should be [{"lat": , "lng": }, {"lat": , "lng": } ...]

The Google map will be embedded in the following html:
   
    <div id="map_container"> 
      <div id="gmaps4rails_map"></div> 
    </div>

## Customize your map

Pass any option you want this way:

    <%= gmaps({
              "map_options" => {"container_id" => "connections_map_container", "auto_adjust" => "true", "bounds" => '[{"lat": 0, "lng": 0 }, {"lat": 80 , "lng": 100 }]'},
              ... #add here data you want to display
              })
     %> 

Note that `<%= gmaps4rails(@json) %>`
is a shortcut for:

    <%= gmaps("map_options" => { "detect_location" => true, "center_on_user" => true, "zoom" => 6},"markers" => { "data" => @json }) %>

Some of the [options provided by the Google Maps API ](http://code.google.com/apis/maps/documentation/javascript/reference.html#MapOptions)
 can't be set via the `gmaps()` helper. For these cases you can interact with the map in JavaScript via the `Gmaps4Rails.callback` function.

## Loading other Google APIs

The `gmaps` helpers load the google maps api:
    
    <script type="text/javascript" src="http://maps.google.com/maps/api/js?sensor=false&amp;libraries=geometry"></script>

If you want to load additional apis (such as `places`), simply pass them in the hash:

    <%= gmaps({
              "map_options" => {"libraries" => ["places"] },
              ... #add here data you want to display
              })
     %> 

## Some details about detect_location

If location of the user is detected, it will be stored in `Gmaps4Rails.userLocation`

If attempt to localize the user fails, you can set the behavior of your app by defining the following function 
Gmaps4Rails.geolocationFailure(bool).

Here is an example:

    Gmaps4rails.geolocationFailure= function(browser_support) {
      if (browser_support === true)
        { //User refused geolocation
        }
      else
        { //Geolocation not supported by the user's browser
        }
     }
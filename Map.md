## Default Configuration
Here are the defaults used for the map:

    container_id:        "map_container",
    id:               "gmaps4rails_map",
    type:             "ROADMAP",   // HYBRID, ROADMAP, SATELLITE, TERRAIN
    center_latitude : 0,
    center_longitude: 0,
    zoom :            1,           // initial zoom
    maxZoom:       null,           //max zoom level
    minZoom:       null,           //min zoom level   
    auto_adjust :  false,          //adjust the map to the markers if set to true
    auto_zoom:     false           //comes with auto_adjust. Choose whether or not you want to use an automatic zoom or the one you set in the 'zoom' option.
    bounds:  []                    //adjust map to these limits. Should be [{"lat": , "lng": }, {"lat": , "lng": } ...]

The Google map will be embedded in the following html:
   
    <div id="map_container"> 
      <div id="gmaps4rails_map"></div> 
    </div>

## Customize your map

Pass any option you want this way:

    <%= gmaps({
              "map_options" => {"map_container_id" => "connections_map_container", "auto_adjust" => "true", "bounds" => '[{"lat": 0, "lng": 0 }, {"lat": 80 , "lng": 100 }]'},
              ... #add here data you want to display
              })
     %> 
## Default Configuration
Here are the defaults used for the map:

   map_container_id:        "map_container",
    map_id:               "gmaps4rails_map",
    map_type:             "ROADMAP",   // HYBRID, ROADMAP, SATELLITE, TERRAIN
    map_center_latitude : 0,
    map_center_longitude: 0,
    map_zoom :            1,           // initial zoom
    auto_adjust :         false,       // adjust the map to the markers if set to true

The Google map will be embedded in he following html:
   
    <div id="map_container"> 
      <div id="gmaps4rails_map"></div> 
    </div>

## Customize your map

Pass any option you want this way:

    <%= gmaps({
              "map_options" => {"map_container_id" => "connections_map_container", "auto_adjust" => "true"},
              ... #add here data you want to display
              })
     %> 
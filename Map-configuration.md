Discussed here:

1. Map configuration

2. Infowindow

## List of Options
You can customize the look and feel of your map, here are the current options:

`processing: 'rails_model', //or 'json'`

`model_scope : null,`

`marker_picture : "",`

`marker_width : 22,          //won't have any effect unless you use your own picture`

`marker_length : 32,         //won't have any effect unless you use your own picture`

`map_center_latitude : 0,`

`map_center_longitude : 0,`

`map_zoom : 1,`

`do_clustering: true,`

`clusterer_gridSize: 50,`

`clusterer_maxZoom: 10`


How to set your own options

Change the call in your view this way and add an additional hash containing the options you want:

        <%= gmaps4rails_map("User", {"map_center_longitude" => "90", "do_clustering" => false}) %>



## Add an info window

To add an info window (visible when you click a marker), add this method in your model:

        def gmaps4rails_infowindow
          # add here whatever html content you desire, it will be displayed when users clicks on the marker
        end

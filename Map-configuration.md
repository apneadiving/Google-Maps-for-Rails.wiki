Discussed here:

1. Map configuration

2. Infowindow

3. Marker title

4. Customizing the container or map id:

## List of Options
You can customize the look and feel of your map, here are the current options:

        processing: 'rails_model',  //or 'json'
        model_scope : null,         //when choosing rails_model, you can call scopes
        marker_picture : "",        //the picture you desire
        marker_width : 22,          //won't have any effect unless you use your own picture
        marker_length : 32,         //won't have any effect unless you use your own picture
        map_center_latitude : 0,   
        map_center_longitude : 0,
        map_zoom : 1,
        do_clustering: true,        // clustering on/off
        clusterer_gridSize: 50,     // the larger the quicker
        clusterer_maxZoom: 10,
        auto_adjust: false          //if true, will automatically adjust zoom and center of the map to your markers


## How to set your own options

In your view, change the call to the helper:

        <%= gmaps4rails_map("User", {"map_center_longitude" => 90, "do_clustering" => false}) %>

You can pass all the args you desire in the hash.

# Add an info window

To add an info window (visible when you click a marker), add this method in your model:

        def gmaps4rails_infowindow
          # add here whatever html content you desire, it will be displayed when users clicks on the marker
        end

The infowindow can contain whatever you want. Example:
 
        def gmaps4rails_infowindow
          "<img src=\"#{self.picture}\"> #{self.name}"
        end

# Add a title to your marker

To add a title (visible when you are over a marker), add this method in your model:

        def gmaps4rails_title
          # add here whatever text you desire
        end

# Customizing the container or map id:

By default, your Google map will be in the following html:
   
        <div id="map_container"> 
          <div id="gmaps4rails_map"></div> 
        </div>

You can customize one or the two ids this way:

        <%= gmaps4rails_map(@json, { "processing" => 'json', "map_container_id" => "connections_map_container", "map_id" => "connections_map"}) %> 
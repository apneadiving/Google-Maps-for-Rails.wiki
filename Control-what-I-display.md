## Customize each marker

Include this method in your model to customize markers:

    def gmaps4rails_marker_picture
     {
      "picture" => "",
      "width" => "",
      "height" => ""
     }
    end

Note: the picture should be properly resized.

Example:

    def gmaps4rails_marker_picture
      {
      "picture" => "http://www.blankdots.com/img/github-32x32.png",
      "width" => "32",
      "height" => "32"
      }
    end        

## Scopes

### Using model directly
You can pass a model_scope in the options to filter the data you want to be displayed. To achieve this, two steps are required:

1. change the call in your view:

        <%= gmaps4rails_map("User", {"model_scope" => "find(1)"}) %>

2. Add the scopes you trust in your model (give the name without args):

        def self.gmaps4rails_trusted_scopes
          ["find", "another_trusted_scope"]
        end

Why? because you shall never trust the params, so it’s a way to keep control.

## Deliver your own json

### Format
If you want to use your own json to initialize the map, create your json with the following attributes

        @json = '[
                 {"description": "", "longitude": "", "latitude": "", "picture": "", "width": "", "height": ""},
                 {"longitude": "", "latitude": "" }
                ]'
Only `latitude` and `longitude` are mandatory. 

You can customize any single marker with the other attributes: 

* `picture`, `width` and `height` are related to the marker

* `description` could contain whatever html you want to be displayed in the infowindow.

### Usage
In your view:

        <%= gmaps4rails_map(@json, { "processing" => 'json' }) %>

Or with options as well:

        <%= gmaps4rails_map(@json, {"processing" => 'json', "map_center_longitude" => 90}) %>
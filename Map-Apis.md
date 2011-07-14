Since 0.10.0, you can switch map API as follows:

    <%= gmaps("markers" => {"data" => @json},
         "map_options" =>  { "provider" => "openlayers"}) %> 

For bing and mapquest, you need to provide an API key. Simply pass it as an argument:

    <%= gmaps("markers" => {"data" => @json},
         "map_options" => { "provider" => "mapquest", "provider_key" => MAPQUEST_KEY, "auto_adjust" => true,"center_on_user" => true }) %>

Or:

    <%= gmaps("markers" => {"data" => @json},
         "map_options" => { "zoom" => 5, "provider" => "bing", "provider_key" => BING_KEY, "auto_adjust" => true,"center_on_user" => true }) %> 

## Current State

Every methods I created for google maps are not implemented in the other APIs.
[See current state of other APIs implementation](https://spreadsheets.google.com/spreadsheet/ccc?key=0AvG8BjhQ7xttdEFKR0JwT1BkbGxFbVQtcFExUGQtbGc&hl=fr)
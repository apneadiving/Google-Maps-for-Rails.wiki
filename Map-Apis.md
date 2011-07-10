I now want to give the choice of API to the users of the gem.

I've begun the work on the `playground` branch. Any help is welcome. 

If you want to test using this branch, simply define the Map provider you want with: 

    <%= gmaps("markers" => {"data" => @json},
         "map_options" =>  { "provider" => "openlayers"}) %> 

[Current state of other APIs implementation](https://spreadsheets.google.com/spreadsheet/ccc?key=0AvG8BjhQ7xttdEFKR0JwT1BkbGxFbVQtcFExUGQtbGc&hl=fr)
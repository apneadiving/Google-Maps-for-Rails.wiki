## Destination function

I follow instructions from here: [[http://code.google.com/apis/maps/documentation/directions/#RequestParameters]]

    Gmaps4rails.destination(start_end, options={}, output="pretty")

* start_end is a Hash: `{ "from" => "", "to" => "" }`
 
* options can contain the following data:

    - mode: "DRIVING", "WALKING" or "BICYCLING", default is "DRIVING"

    - waypoints: Array of strings containing your waypoints ["here", "there"], default is empty

    - avoid: Array which could contain at most ["tolls", "highways"], default is empty

    - units: String "METRIC" or "IMPERIAL", default is "METRIC"

    - region: String

    - language: String, default is "en"

* output determines the way you want the result:

    - pretty: renders the result from Google with the polylines separated in a ready for use variable

    - clean: renders the result from Google without the encoded polylines

    - raw: renders the raw result from Google
 

## Destination results

Result is an Array of legs (according to Google: "Each element in the legs array specifies a single leg of the journey from the origin to the destination in the calculated route.").

One leg contains several steps: "A step is the most atomic unit of a direction's route, containing a single step describing a specific, single instruction on the journey."

     [
      #leg1
      {
       "duration"  => { "text" => string, "value" => float },
       "distance"  => { "text" => string, "value" => float },
       "steps"     => Array of Hashes,
       "polylines" => json_containing_encoded_polylines        #depending on the value of 'output' you set
      },
      #leg2
      {
       "duration"  => { "text" => string, "value" => float },
       "distance"  => { "text" => string, "value" => float },
       "steps"     => Array of Hashes,
       "polylines" => json_containing_encoded_polylines
      }
      ...
     ]

Example:

    Gmaps4rails.destination(
      {"from" => "Toulon, france", "to" => "marseille, france"}, 
      {
        "language"  => "fr", 
        "waypoints" => ["Cassis,france"],
        "mode"      => "DRIVING",
        "avoid"     => ["tolls", "highways"],
        "language"  => "fr"
      }, 
      "pretty"
      )
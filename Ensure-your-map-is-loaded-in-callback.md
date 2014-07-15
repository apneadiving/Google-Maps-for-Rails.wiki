```javascript

Gmaps.map.callback = function() {
   google.maps.event.addListenerOnce(Gmaps.map.map.serviceObject, 'idle', function(){
     //Map fully loaded here
   }
)};

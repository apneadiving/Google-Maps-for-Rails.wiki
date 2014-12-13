To add an [events handler](https://developers.google.com/maps/documentation/javascript/events) you can use `google.maps.event.addDomListener handler.getMap(), f`.

Example: 

```
handler = Gmaps.build("Google")
handler.buildMap provider: {}, internal: { id: "map" }, ->
  google.maps.event.addDomListener handler.getMap(), 'bounds_changed', ->
     console.log(handler.getMap().getBounds().getNorthEast().toString())
```
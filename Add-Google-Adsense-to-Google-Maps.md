## 1. Load Adsense Library
````erb
<%= gmaps({
          ...
          "map_options" => {"libraries" => ["adsense"] },
          ...
          })
 %>
````
## 2. Call Adsense with Javascript
````javascript
Gmaps.map.callback = function() {
      var adUnitDiv, adUnitOptions;
      adUnitDiv = document.createElement("div");
      adUnitOptions = {
        format: google.maps.adsense.AdFormat.HALF_BANNER,
        position: google.maps.ControlPosition.RIGHT_BOTTOM,
        map: Gmaps.map.serviceObject,
        visible: true,
        publisherId: "ca-pub-3964215240206120"
      };
      new google.maps.adsense.AdUnit(adUnitDiv, adUnitOptions);
    };
````
**Documentation:** [http://code.google.com/intl/en/apis/maps/documentation/javascript/advertising.html](http://code.google.com/intl/en/apis/maps/documentation/javascript/advertising.html)
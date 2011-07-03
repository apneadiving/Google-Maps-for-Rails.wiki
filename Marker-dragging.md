Marker dragging is a recurrent question.

I can't see now how to code a clever and generic solution.

For now I suggest the following: adding this behavior thanks to the `Gmaps4Rails.callback` function.

I'd do as follows:

        <%= gmaps("markers" => {"data" => @json, "options" => { "draggable" => true  } } ) %> 
        <% content_for :scripts do %>
	<script type="text/javascript" charset="utf-8">

	Gmaps4Rails.HandleDragend = function(pos) {
	  var geocoder = new google.maps.Geocoder();
	  geocoder.geocode({
	    latLng: pos
	  }, function(responses) {
	    if (responses && responses.length > 0) {
	      alert(responses[0].formatted_address);
	    } else {
	    alert('Cannot determine address at this location.');
	    }
	  });
	};

	Gmaps4Rails.callback = function() {
	  for (var i = 0; i <  this.markers.length; ++i) {
	     var currentMarker = Gmaps4Rails.markers[i].serviceObject;
	     google.maps.event.addListener(currentMarker, 'dragend', function() { Gmaps4Rails.HandleDragend(currentMarker.getPosition()) });
	  }
	};        
	</script>
        <% end %>
Any remark is welcome.
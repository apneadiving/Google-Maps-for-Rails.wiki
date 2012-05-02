Few things changed:

* less magic is happening: you now have to run the generator command to get the js and css files in your app. From there, for Rails > 3.1: include the coffee and css files to your pipeline. For Rails 3.0.x: js is automatically added in your view, you just have to add the css yourself

* The horrible `Gmaps.map.map` is deprecated in favor of `Gmaps.map.serviceObject`
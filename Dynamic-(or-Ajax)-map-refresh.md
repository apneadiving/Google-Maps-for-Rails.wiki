Gmaps4rails allows you to update your map on the fly.

Check here the valid json format you should provide: [[https://github.com/apneadiving/Google-Maps-for-Rails/wiki/Control-what-I-display]]

If you want to replace the current markers with your new ones:
 
     Gmaps4Rails.replace_markers(your_markers_json_string); //this is a JS function

If you want to add markers to those already displayed (it doesn't check duplicates):

     Gmaps4Rails.add_markers(your_markers_json_string);     //this is a JS function

Notice that you can update all options described here: [[https://github.com/apneadiving/Google-Maps-for-Rails/wiki/Map-configuration]]
Just type:

     Gmaps4rails.do_clustering = false; // to cancel clustering, JS function
     Gmaps4rails.auto_adjust   = true;  // to enable auto-adjust in map
     
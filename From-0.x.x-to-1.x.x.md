##My previous code is broken! What changed?

First of all, sorry for the (necessary) changes.

Though, the migration should only have slight impacts:

* `CSS`: the CSS of the map container and the map itself has been moved from `id` to `class`

* Since I'm now using objects and no more namespaces, `Gmaps4Rails.whatever` is now `Gmaps.your_map_id`, by default `Gmaps.map`. So if you want to get the Api map object, you end up doing: `Gmaps.your_map_id.map` (default `Gmaps.map.map`). And calls to functions are: `Gmaps.your_map_id.function_name`

This changes have been implied by the new ability of the gem to display multiple maps on the same page. It lead to OOP instead of mere namespacing and the use of CSS classes instead of Ids.
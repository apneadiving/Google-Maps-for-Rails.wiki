## VOTE HERE :)

http://feedback.railscasts.com/forums/77-episode-suggestions/suggestions/1618829-cover-gmaps4rails

## You tube

These screencasts are a little outdated. Since `v1.0.0` type `Gmaps.map` instead of `Gmaps4Rails` when you need to deal with js functions.

Note also, that `replace_markers` call was substituted with `replaceMarkers` call, so instead of `Gmaps4Rails.replace_markers` you should use `Gmaps.map.replaceMarkers`

###Basics

[[http://www.youtube.com/watch?v=Yg5-33zedqM]]

###Advanced

[[http://www.youtube.com/watch?v=heJiQQswcDY]]

In the second screencast you can use this coffeescript code:

```
$ ->
  $('#replace_markers').click ->
    $.getJSON(
      "/characters.json",
      (data) ->
        Gmaps.map.replaceMarkers(data)
    )
```

It can be put into `app/assets/javascripts/characters.js.coffee`
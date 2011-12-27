A great blog post has been written about this subject. [Check this link](http://waltermcginnis.com/en/site/topics/show/18-using-gmaps4rails-with-a-rails-23-application)

To add `acts_as_gmappable` in your models, [check this gist] (https://gist.github.com/1521322)

***

WARNING: You will probably need to update gmaps4rails partial to the last version in the gem, and fix rails 3 sintax, like 

`<% case options[:map_options].try(:[], :provider)`

`  when "openlayers" %>`

instead

`<% case options[:map_options].try(:[], :provider) %>`

`  <% when "openlayers" %>`

***

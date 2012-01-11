##From 1.4.1 
you'll just need to add `acts_as_gmappable`.

##For prior versions of the gem
Here is a snippet from [@jmcopeland](https://github.com/jmcopeland), `gmaps4rails` is just an include away:

     class Venue
      include Gmaps4rails::ActsAsGmappable
      include Mongoid::Document
      include Mongoid::Geo

      field :location, :type => Array, :geo => true, :lat => :latitude, :lng => :longitude

      geo_index :location
      ...
    end
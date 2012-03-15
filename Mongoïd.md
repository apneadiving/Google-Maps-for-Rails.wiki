Here is a snippet from [@jmcopeland](https://github.com/jmcopeland), `gmaps4rails` is just an include away:

     class Venue
      include Gmaps4rails::ActsAsGmappable
      include Mongoid::Document
      include Mongoid::Geo

      field :location, :type => Array, :geo => true, :lat => :latitude, :lng => :longitude

      geo_index :location
      ...
    end
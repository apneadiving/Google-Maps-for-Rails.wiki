## Declaration in model

### Basic
The easiest way to declare gmaps4rails in your model is:

    acts_as_gmappable

The following default config will be assumed:

* `:process_geocoding => true` : the geocode will be performed each time the model through a validate method

* `:validation => true` : if the position of the address provided isn't found by google, an error will be displayed

* `:lat => "latitude"`, `:lng => "longitude"` :  latitude and longitude will be saved in the tables `latitude` and `longitude`

* `:check_process => true`, `:checker => "gmaps"` : the status of the geocode, will be checked in a method or in db column boolean called `gmaps`

* `:address =>"gmaps4rails_address"`: will look for the default `gmaps4rails_address`

### Custom

All or part of these default behaviours can be customized with the following arguments:

* `:lat` : string

* `:lng` : string

* `:process_geocoding` : true/false 

These are only used if `process_geocoding` is true:

* `:check_process` : true/false (if set to false, geocoding will be made at every save/update)

* `:checker` : string (only if check_process is true), could be a method or a db column boolean

* `:validation` : true/false

* `:msg` : string, to customize the error message in validation (if activated)

* `:address` : string it could be a method or even a db column name.

* `normalized_address` : string, you can retrieve directly the address matched by google. Set here in which db column you want it to be saved.

### Example

You could do the following:

    acts_as_gmappable :process_geocoding => false

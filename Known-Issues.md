## From Rails 3.1.x

The gem's css files live in `public/stylesheets` but it's not included in assets when `config.assets.initialize_on_precompile` is set to `false` (for instance, because of Heroku deployment).

One workaround is to add the path in `config/environments/production.rb` just before targeting the stylesheet for precompilation:

    config.assets.paths << "#{Gmaps4rails::Engine.config.root}/public/stylesheets"
    config.assets.precompile << "gmaps4rails.css"
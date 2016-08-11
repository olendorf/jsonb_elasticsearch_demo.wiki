If you have done the previous steps, you've done a lot, with precious little testing. Just to make sure the entire thing is working, and to provide an example for further tests lets make a simple test model. We'll be using the Faker gem's ChuckNorris class, just because its fun. First we'll generate a model. Rails is a little too clever here. It will attempt to singularize ChuckNorris to ChuckNorri. We need to change the inflector. Edit `config/initializers/inflections.rb` to look like this.

```ruby
    # Be sure to restart your server when you modify this file.
    
    # Add new inflection rules using the following format. Inflections
    # are locale specific, and you may define rules for as many different
    # locales as you wish. All of these examples are active by default:
    ActiveSupport::Inflector.inflections(:en) do |inflect|
    #   inflect.plural /^(ox)$/i, '\1en'
    #   inflect.singular /^(ox)en/i, '\1'
    #   inflect.irregular 'person', 'people'
    #   inflect.uncountable %w( fish sheep )
        inflect.irregular 'norris', 'norrises'
    end
```

Then use the Rails model generator.

```bash
    $ rails g model ChuckNorris fact:text knockouts:integer
    # -> Running via Spring preloader in process 5793
    #    invoke  active_record
    #    create    db/migrate/20160811171846_create_chuck_norrises.rb
    #    create    app/models/chuck_norris.rb
    #    invoke    rspec
    #    create      spec/models/chuck_norris_spec.rb
    #    invoke      factory_girl
    #    create        spec/factories/chuck_norrises.rb

    # We'll trust the migration is correct for now and take baby steps.
    $ rake db:migrate
    # -> rake db:migrate
    # == 20160811171846 CreateChuckNorrises: migrating ==============================
    # -- create_table(:chuck_norrises)
    #    -> 0.0144s
    # == 20160811171846 CreateChuckNorrises: migrated (0.0145s) =====================
```

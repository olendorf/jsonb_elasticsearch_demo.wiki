If you have done the previous steps, you've done a lot, with precious little testing. Just to make sure the entire thing is working, and to provide an example for further tests lets make a simple test model. We'll be using the Faker gem's ChuckNorris class, just because its fun. 

We'll set up a new branch for this. 

```bash
    $ git checkout -b chuck-norris-#3
    $ git push origin chuck-norris-#3    # If you are using waffle and their automated tracking.
```


First we'll generate a model but Rails is a little too clever here. It will attempt to singularize ChuckNorris to ChuckNorri. We need to change the inflector. Edit `config/initializers/inflections.rb` to look like this.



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

I hate how the factory gets named. Whenever I have both the model and the factory open, I get them confused so I rename the factory. If you want, in the terminal `mv spec/factories/chuck_norrises.rb spec/factories/chuck_norrises_factory.rb`.  I like to use [FactoryGirl](http://www.rubydoc.info/gems/factory_girl/file/GETTING_STARTED.md) to instantiate models for testing and I like to generate fake data using [Faker](https://github.com/stympy/faker). Using random data can sometimes lead to difficult to find bugs, but on the other hand, they are usually bugs I wouldn't have found until production.

Open up `spec/factories/chuck_norrises_factory.rb` and make it look like this.

```ruby
    FactoryGirl.define do
      factory :chuck_norris do
        fact { Faker::ChuckNorris.fact }
        knockouts { rand(0..20) }
      end
    end
```

Open up the rails console `bundle exec rails c` and create an instance. You should get something like this.

```ruby
    2.3.0 :001 > c = FactoryGirl.build :chuck_norris
     => #<ChuckNorris id: nil, fact: "Chuck Norris' keyboard doesn't have a F1 key, the ...", knockouts: 0, created_at: nil, updated_at: nil> 
    2.3.0 :002 > c.valid?
     => true 
    2.3.0 :003 > c.save
       (0.2ms)  BEGIN
      SQL (0.6ms)  INSERT INTO "chuck_norrises" ("fact", "knockouts", "created_at", "updated_at") VALUES ($1, $2, $3, $4) RETURNING "id"  [["fact", "Chuck Norris' keyboard doesn't have a F1 key, the computer asks him for help."], ["knockouts", 0], ["created_at", "2016-08-11 17:38:32.925078"], ["updated_at", "2016-08-11 17:38:32.925078"]]
       (3.5ms)  COMMIT
     => true 
```

If you got something like this, so far so good, we know our basic Postgresql is working. Now lets test our RSpec further. Open `spec/models/chuck_norris_spec.rb` and make it look like this. We'll create one passing test and one failing test.

```ruby
    require 'rails_helper'                            

    RSpec.describe ChuckNorris, type: :model do
        it { should respond_to :fact }                # Passing test
        it { should_not respond_to :knockouts }       # Failing test
    end
```

In your terminal do the following

```bash
        $ spring rspec
        # -> Running via Spring preloader in process 6217
        # -> Running via Spring preloader in process 6225
        # -> ChuckNorris
        #       should respond to #fact
        #       should not respond to #knockouts (FAILED - 1)
        
        # -> Failures:
        
        # ->  1) ChuckNorris should not respond to #knockouts
        # ->      Failure/Error: it { should_not respond_to :knockouts }
        # ->        expected #<ChuckNorris id: nil, fact: nil, knockouts: nil, created_at: nil, updated_at: nil> not to respond to :knockouts
        # ->      # ./spec/models/chuck_norris_spec.rb:5:in `block (2 levels) in <top (required)>'
        # ->      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
        # ->      # -e:1:in `<main>'
        
        # -> Finished in 0.06281 seconds (files took 4.07 seconds to load)
        # -> 2 examples, 1 failure
        
        # -> Failed examples:
        
        # -> rspec ./spec/models/chuck_norris_spec.rb:5 # ChuckNorris should not respond to #knockouts
```

Well add HSTORe on a separate branch. Commit, push, merge and pull.

```bash
    $ git add -A
    $ git commit -m "added kickass ChuckNorris test model"
    $ git push origin chuck-norris-#3

    # Create pull request and merge on Github

    $ git checkout develop
    $ git pull origin develop
    $ git branch -D chuck-norris-#3     # If you dare
```
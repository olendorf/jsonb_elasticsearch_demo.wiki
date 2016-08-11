We already have the attributes we want in our *ChuckNorris* model. We'll remove the columns we have and add a **_hstore_** column to the database that duplicates those two fields. Much of this work is borrowed from [this tutorial](http://nandovieira.com/using-postgresql-and-hstore-with-rails). Starting with a new branch

```bash
    $ git checkout -b hstore_kungfu-#4
    $ git push origin hstore_kungfu-#4
```

First, lets start doing this the BDD way and add some tests. Edit `spec/models/chuck_norris_spec.rb` to look like this.

```ruby
    require 'rails_helper'

    RSpec.describe ChuckNorris, type: :model do
        it { should_not respond_to :fact }
        it { should_not respond_to :knockouts }
        it { should respond_to :kungfu }
    end
```

Run the test

```bash
        spring rspec   # Failing tests
```

According to the documentation we first need to add a line to `config/application.rb`.

```ruby
    module Workspace
      class Application < Rails::Application
        ...
        ...
        
        config.active_record.schema_format = :sql
      end
    end
```

First create a migration. You should get something like this.

```bash
    $ rails g migration AddHstoreToChuckNorris
        # -> Running via Spring preloader in process 6426
        # ->      invoke  active_record
        # ->      create    db/migrate/20160811181747_add_hstore_to_chuck_norris.rb
```

Open the migration file `db/migrate/xxxxxxxxxxx_add_hstore_to_chuck_norris.rb` and edit it as follows.

```ruby
        class AddHstoreToChuckNorris < ActiveRecord::Migration
          def change
            enable_extension 'hstore'
            remove_column :chuck_norrises, :fact, :text
            remove_column :chuck_norrises, :knockouts, :integer
            add_column :chuck_norrises, :kungfu, :hstore
            add_index :chuck_norrises, :kungfu, using: :gin      # Index is required for hstore
          end
        end
```

Save, then in the terminal run the migration and test.

```bash
    $ rake db:migrate        # boring output omitted
    $ spring rspec           # all green
```

If we play with it a little, it all seems to be working, but there is a little gotcha. Open up your rails console and follow along.

```ruby
    2.3.0 :001 > c = ChuckNorris.new
     => #<ChuckNorris id: nil, created_at: nil, updated_at: nil, kungfu: nil> 

    2.3.0 :002 > c.kungfu = { fact: Faker::ChuckNorris.fact, knockouts: rand(1..20)}
     => {:fact=>"Chuck Norris rewrote the Google search engine from scratch.", :knockouts=>2} 

    2.3.0 :003 > c.save
       (0.3ms)  BEGIN
      SQL (1.7ms)  INSERT INTO "chuck_norrises" ("kungfu", "created_at", "updated_at") VALUES ($1, $2, $3) RETURNING "id"  [["kungfu", "\"fact\"=>\"Chuck Norris rewrote the Google search engine from scratch.\", \"knockouts\"=>\"2\""], ["created_at", "2016-08-11 19:02:22.051247"], ["updated_at", "2016-08-11 19:02:22.051247"]]
       (3.4ms)  COMMIT
     => true 

    2.3.0 :005 > c.kungfu
     => {"fact"=>"Chuck Norris rewrote the Google search engine from scratch.", "knockouts"=>"2"} 

    2.3.0 :006 > c.kungfu['fact']
     => "Chuck Norris rewrote the Google search engine from scratch." 

    # Our integer is a STRING!
    2.3.0 :007 > c.kungfu['knockouts'].class.name
     => "String"   

```

Our integer, was converted to a string. Also, Elasticsearch, because it is dynamically typed can make errors. Although one of the advantages of Elasticsearch is that it doesn't require a schema like Solr, it really needs some sort of schema. The [**_Virtus_** gem](https://github.com/solnic/virtus) can help.

Add `gem 'virtus'` to your Gemfile and `$ bundle install`. This add some overhead in that we need to define another class for attribute coercion. Just to keep things organized, create a new _schemas_ directory under model.

```bash
    $ mkdir app/models/schemas
```

Edit the file too look like this.

```ruby
    class Schemas::ChuckNorrisKungfu
      include Virtus.model
    
      # Define the attribute types
      attribute :fact, String
      attribute :knockouts, Integer
    
      # Converts the data to a hash, preparing it to be peristed in Postgresql
      def self.dump(kungfu)
        kungfu.to_hash
      end
    
      # Recieves the hstore hash and coerces the values as defined
      def self.load(kungfu)
        new(kungfu)
      end
    end
```
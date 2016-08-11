We already have the attributes we want in our *ChuckNorris* model. Typically we wouldn't do this, but we'll just add a **_hstore_** column to the database that duplicates those two fields. Much of this work is borrowed from [this tutorial](http://nandovieira.com/using-postgresql-and-hstore-with-rails). Starting with a new branch

```bash
    $ git checkout -b hstore_kungfu-#4
    $ git push origin hstore_kungfu-#4
```

First, lets start doing this the BDD way and add some tests. Edit `spec/models/chuck_norris_spec.rb` to look like this.

```ruby
    require 'rails_helper'

    RSpec.describe ChuckNorris, type: :model do
        it { should respond_to :fact }
        it { should respond_to :knockouts }
        it { should respond_to :kungfu }
    end
```

Run the test

```bash
        spring rspec
        # -> Running via Spring preloader in process 6703
        
        # -> ChuckNorris
        # ->   should respond to #fact
        # ->   should respond to #knockouts
        # ->   should respond to #kungfu (FAILED - 1)
        
        # -> Failures:
        
        # ->   1) ChuckNorris should respond to #kungfu
        # ->      Failure/Error: it { should respond_to :kungfu }
        # ->        expected #<ChuckNorris id: nil, fact: nil, knockouts: nil, created_at: nil, updated_at: nil> to respond to :kungfu
        # ->      # ./spec/models/chuck_norris_spec.rb:6:in `block (2 levels) in <top (required)>'
        # ->      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
        # ->      # -e:1:in `<main>'
        
        # -> Finished in 0.0581 seconds (files took 0.96196 seconds to load)
        # -> 3 examples, 1 failure
        
        # -> Failed examples:
        
        # -> rspec ./spec/models/chuck_norris_spec.rb:6 # ChuckNorris should respond to #kungfu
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
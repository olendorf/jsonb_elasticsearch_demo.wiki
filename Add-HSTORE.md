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


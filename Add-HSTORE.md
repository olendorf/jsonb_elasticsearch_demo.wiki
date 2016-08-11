We already have the attributes we want in our *ChuckNorris* model. Typically we wouldn't do this, but we'll just add a **_hstore_** column to the database that duplicates those two fields. Much of this work is borrowed from [this tutorial](http://nandovieira.com/using-postgresql-and-hstore-with-rails). 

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
        ## Standard syntax 
        # add_column :table_name, :column_name, :type
        add_column :chuck_norrises, :kungfu, :hstore
        add_index :chuck_norrises, :kungfu, using: :gin    # This is our indexer
      end
    end
```
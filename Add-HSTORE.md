We already have the attributes we want in our *ChuckNorris* model. Typically we wouldn't do this, but we'll just add a **_hstore_** column to the database that duplicates those two fields. Much of this work is borrowed from [this tutorial](http://nandovieira.com/using-postgresql-and-hstore-with-rails). 

First create a migration.

```bash
    $ rails g migration AddHstoreToChuckNorris
        # -> Running via Spring preloader in process 6426
        # ->      invoke  active_record
        # ->      create    db/migrate/20160811181747_add_hstore_to_chuck_norris.rb
```
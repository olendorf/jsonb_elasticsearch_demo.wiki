To do this, we'll get rid of the two columns we defined earlier and use a single JSONB field to hold all the data. First create a migration.

```bash
    $ rails g migration ChangeChuckNorrisToJsonB
```

Open up the migration it produces and edit it to look like this.

```ruby
    class ChangeChuckNorrisToJsonB < ActiveRecord::Migration[5.0]
      def change
        remove_column :chuck_norrises, :fact, :text
        remove_column :chuck_norrises, :knockouts, :integer
        add_column :chuck_norrises, :kungfu, :jsonb, null: false, default: '{}'
        add_index :chuck_norrises, :kungfu, using: :gin
      end
    end
```
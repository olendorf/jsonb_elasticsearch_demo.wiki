```bash
    $ git checkout -b jsonb-#4
    $ git push origin jsonb-#4
````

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
        add_column :chuck_norrises, :kungfu, :jsonb, default: {}
        add_index :chuck_norrises, :kungfu, using: :gin
      end
    end
```

Run your migration 

```bash
    $ rake db:migrate
```

If you open your rails console and play with it, you can see something like this.

```ruby
    > c = ChuckNorris.new
    => #<ChuckNorris id: nil, created_at: nil, updated_at: nil, kungfu: "{}"> 

    > c.kungfu = {fact: Faker::ChuckNorris.fact, knockouts: 10 }
    => {:fact=>"Chuck Norris doesn't need the cloud to scale his applications, he uses his laptop.", :knockouts=>10} 
    # Your fact will vary

    > c.save
    # (2.9ms)  BEGIN
    #   SQL (0.9ms)  INSERT INTO "chuck_norrises" ("created_at", "updated_at", "kungfu") VALUES ($1, $2, $3) RETURNING     "id"  [["created_at", 2016-08-25 17:45:41 UTC], ["updated_at", 2016-08-25 17:45:41 UTC], ["kungfu", "{\"fact\":\"Chuck Norris doesn't need the cloud to scale his applications, he uses his laptop.\",\"knockouts\":10}"]]
    # (3.4ms)  COMMIT
    => true 

    > c.kungfu
    => {"fact"=>"Chuck Norris doesn't need the cloud to scale his applications, he uses his laptop.", "knockouts"=>10} 

```

Notice the keys are string. To make it a little easier to work with we can write a custom serializer. First, we write some tests.

`spec/models/chuck_norris_spec.rb`
```ruby
require 'rails_helper'

RSpec.describe ChuckNorris, type: :model do
  it { should respond_to :kungfu }
  
  let(:charles) { create :chuck_norris }
  
  describe 'accessing the data with indifferent access' do
    it 'should index with a string as the key' do
      expect(charles.kungfu['fact']).to be_a_kind_of String
    end
    it 'should index with a symbol as the key' do
      expect(charles.kungfu[:fact]).to be_a_kind_of String
    end
  end
end
```

We also need to update our factory.

`spec/factories/chuck_norrises_factory.rb`
```ruby
FactoryGirl.define do
  factory :chuck_norris do
    kungfu { {fact: Faker::ChuckNorris.fact, knockouts: rand(1..100)} }
  end
end
```

And run our tests 

```bash
    $ spring rspec
    # Running via Spring preloader in process 10770
    # 
    # ChuckNorris
    #   should respond to #kungfu
    #   accessing the data with indifferent access
    #     should index with a string as the key
    #     should index with a symbol as the key (FAILED - 1)
    # 
    # Failures:
    # 
    #   1) ChuckNorris accessing the data with indifferent access should index with a symbol as the key
    #      Failure/Error: expect(charles.kungfu[:fact]).to be_a_kind_of String
    #        expected nil to be a kind of String
    #      # ./spec/models/chuck_norris_spec.rb:13:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # -e:1:in `<main>'
    # 
    # Finished in 0.85774 seconds (files took 1.64 seconds to load)
    # 3 examples, 1 failure
    # 
    # Failed examples:
    # 
    # rspec ./spec/models/chuck_norris_spec.rb:12 # ChuckNorris accessing the data with indifferent access should index with a symbol as the key
```

It fails as expected, so now lets write a custom serializer.

```ruby
    # app/models/chuck_norris.rb
    class ChuckNorris < ApplicationRecord
      serialize :kungfu, HashSerializer
    end

    # app/serializers/hash_serializer.rb
    ##
    # Simple serializer for hashes so they are always given with indifferent access.
    class HashSerializer
  
      # Does nothing, but needed for completeness of the serializer.
      def self.dump(hash)
        hash
      end

      def self.load(hash)
        (hash || {}).with_indifferent_access
      end
    end
```

Our JSONB is working as expected. Commit changes, push etc.
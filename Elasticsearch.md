## Elasticsearch Installation

Elasticsearch is an Apache Lucene based tool for indexed search. We will be combining it with our ChuckNorris model to facilitate full text search. Our first step is to install Elasticsearch on our Cloud 9 VM, but first, we create a new branch.

```bash
    $ git checkout -b elasticsearch-#5
    $ git push origin elasticsearch-#5
```

This installation works on Debian Linux. To install Elasticsearch, first get the most recent version by going to the [download page](https://www.elastic.co/downloads/elasticsearch) and copying the link address for DEB distribution. In your terminal do the following.

```bash
    # Using the link for the most recent release.
    $  wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.3.5/elasticsearch-2.3.5.deb
    # -> Lots of feedback

    $ sudo dpkg -i elasticsearch-2.3.5.deb   # Installs it to /usr/share/elasticsearch

    $ sudo update-rc.d elasticsearch defaults 95 10  # Ensure the service starts on bootup

    $ sudo service elasticsearch start   # start the service

    $ curl http://localhost:9200  #test its running
    # Response looks something like this.
    # {
    #   "name" : "Runner",
    #   "cluster_name" : "elasticsearch",
    #   "version" : {
    #     "number" : "2.3.5",
    #     "build_hash" : "90f439ff60a3c0f497f91663701e64ccd01edbb4",
    #     "build_timestamp" : "2016-07-27T10:36:52Z",
    #     "build_snapshot" : false,
    #     "lucene_version" : "5.5.0"
    #   },
    #   "tagline" : "You Know, for Search"
    # }

    $ sudo service elasticsearch stop # stops service
```

You may also need to copy config files and a script directory. If you get errors about `elasticsearch.yml` or `logging.yml` or errors about a `script` directory look for them in `/etc/elasticsearch` and copy them over to `/usr/share/elasticsearch/config` or wherever your installation is. You may also need to tweak the permissions. So that your daemon can run it. I cheated and just gave those two files full perms.


## Rails Integration

To integrate Elasticsearch with rails we'll be using the [elasticsearch-rails gem](https://github.com/elastic/elasticsearch-rails), which is really three gems. We'll mostly be dealing with elasticsearch-model and to a lesser extend elasticsearch-rails. Also, to facilitate RSpec integration, and keep our tests nice and isolated, we want to be able to set up a test cluster just like we set up a test SQL database. After quite a bit of googling and finding a lot of unsatisfactory answers, I came across this [post](https://medium.com/@rowanoulton/testing-elasticsearch-in-rails-22a3296d989#.vw6gsruel) that almost worked (we'll get to the almost part later). Edit your `Gemfile` as shown.

```ruby
    # Gemfile
    ...
    ...
    # Elasticsearch
    gem 'elasticsearch-model'
    gem 'elasticsearch-rails'
    ...
    ...
    group :test do
      gem "selenium-webdriver"  # Web page interaction
      gem "capybara"  # For integration testing.
      gem "webmock"   # Allows mocking of web apis for instance
      gem 'elasticsearch-extensions'  # test cluster functionality
    end
    ...
    ...
```

Run `bundle install`. 

You need to tell Rails where to find your Elasticsearch. This is documented in the [elasticsearch-extensions README](https://github.com/elastic/elasticsearch-ruby/tree/master/elasticsearch-extensions), but doesn't really scream out at you. You need to set an environmental variable.

```bash
    $ echo "export TEST_CLUSTER_COMMAND=/usr/share/elasticsearch/bin/elasticsearch" >> ~/.profile 
    $ source ~/.profile
```

There were a lot of details to work out, so I'll use TDD and work through the process RSpec failure by RSpec failure. First lets update `spec/models/chuck_norris_spec.rb` to include this chunk of code.

```ruby 
    # Make sure and add elasticsearch: true
    RSpec.describe ChuckNorris, elasticsearch: true, type: :model do
      ...
      # Other tests
      ...

      describe 'elasticsearch indexing' do
        it 'should index the model into elasticsearch' do
          record = create :chuck_norris   # create a record
          ChuckNorris.import  # import the record
        
         ChuckNorris.__elasticsearch__.refresh_index!  # make sure the index is up to date
       
          terms = record.kungfu[:fact].split(' ')  # so we can search on a single term.
          expect(ChuckNorris.search(terms.sample).records.length).to eq 1
        end
        
      end
    end
```
    
To get a test cluster spun create a new file `spec/support/elasticsearch.rb`. You could put this in `spec/rails_helper.rb` but I like keeping them separated. Also note the comments about performance. 

```ruby
    require 'rake'
    require 'elasticsearch/extensions/test/cluster/tasks'
    require 'elasticsearch/transport'   # This may not be needed, but I think if you get an error, it helps messaging.
    
    RSpec.configure do |config|
      
      ## 
      # Elasticsearch is slow to start up test clusters so only do it when elasticsearch: true
      # 
      # Example rspec implementation.
      # RSpec.describe Model, elasticsearch: true, type: :model do
      #   testing code
      # end
      config.before :all, elasticsearch: true do
        Elasticsearch::Extensions::Test::Cluster.start unless Elasticsearch::Extensions::Test::Cluster.running?
      end
    
      ##
      # Keep the clusters running until the entire test suite is done.
      config.after :suite do
        Elasticsearch::Extensions::Test::Cluster.stop if Elasticsearch::Extensions::Test::Cluster.running?
      end
      
      
      # Create indexes for all elastic searchable models on an as need basis
      config.before :each, elasticsearch: true do
        ActiveRecord::Base.descendants.each do |model|
          if model.respond_to?(:__elasticsearch__)
            begin
              # Create a new client for the model, otherwise it continues to try and use port :9200
              model.__elasticsearch__.client =  Elasticsearch::Client.new url: 'http://localhost:9250'
              model.__elasticsearch__.create_index!
              model.__elasticsearch__.refresh_index!
            rescue => Elasticsearch::Transport::Transport::Errors::NotFound
              # This kills "Index does not exist" errors being written to console
              # by this: https://github.com/elastic/elasticsearch-rails/blob/738c63efacc167b6e8faae3b01a1a0135cfc8bbb/elasticsearch-model/lib/elasticsearch/model/indexing.rb#L268
            rescue => e
              STDERR.puts "There was an error creating the elasticsearch index for #{model.name}: #{e.inspect}"
            end
          end
        end
      end
    
      # Delete indexes for all elastic searchable models to ensure clean state between tests
      config.after :each, elasticsearch: true do
        ActiveRecord::Base.descendants.each do |model|
          if model.respond_to?(:__elasticsearch__)
            begin
              model.__elasticsearch__.delete_index!
            rescue => Elasticsearch::Transport::Transport::Errors::NotFound
              # This kills "Index does not exist" errors being written to console
              # by this: https://github.com/elastic/elasticsearch-rails/blob/738c63efacc167b6e8faae3b01a1a0135cfc8bbb/elasticsearch-model/lib/elasticsearch/model/indexing.rb#L268
            rescue => e
              STDERR.puts "There was an error removing the elasticsearch index for #{model.name}: #{e.inspect}"
            end
          end
        end
      end
    end
```

Running the tests should yield the following 

```bash
    $ spring rspec
    # Running via Spring preloader in process 5670
    # Loaded database_cleaner support
    # 
    # ChuckNorris
    # Starting 2 Elasticsearch nodes...................
    # --------------------------------------------------------------------------------
    # Cluster:            elasticsearch-test-rob_0-data_entry_eutype-3628516
    # Status:             green
    # Nodes:              2
    #                     * node-2 | version: 2.3.5, pid: 5686, address: ["[::]:9251"]
    #                     + node-1 | version: 2.3.5, pid: 5684, address: ["[::]:9250"]
    #   should not respond to #fact
    #   should not respond to #knockouts
    #   should respond to #kungfu
    #   kungfu schema
    #     should coerce knockouts to an integer
    #     should coerce facts into a string
    #     should retrievable kungu as a hash
    #   elasticsearch indexing
    #     should index the model into elasticsearch (FAILED - 1)
    # 
    # Stopping Elasticsearch nodes... Stopped PID 5686. Stopped PID 5684. 
    # Stopped clusters
    # 
    # Failures:
    # 
    #   1) ChuckNorris elasticsearch indexing should index the model into elasticsearch
    #      Failure/Error: ChuckNorris.import  # import the record
    #      
    #      NoMethodError:
    #        undefined method `import' for #<Class:0x00000002ffcbc8>
    #      # ./spec/models/chuck_norris_spec.rb:29:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/command_wrapper.rb:38:in `call'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:191:in `block in serve'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:161:in `fork'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:161:in `serve'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:131:in `block in run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:125:in `loop'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application.rb:125:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-1.7.1/lib/spring/application/boot.rb:19:in `<top (required)>'
    #      # -e:1:in `<main>'
    # 
    # Finished in 35.35 seconds (files took 1.37 seconds to load)
    # 7 examples, 1 failure
    # 
    # Failed examples:
    # 
    # rspec ./spec/models/chuck_norris_spec.rb:27 # ChuckNorris elasticsearch indexing should index the model into elasticsearch
```

Our test clusters started, but we need to fix our model as described in the documentation for elasticsearch-model.

```ruby
    # app/models/chuck_norris.rb
    class ChuckNorris < ApplicationRecord
  
      include Elasticsearch::Model
      include Elasticsearch::Model::Callbacks   # Automatically indexes objects
  
      serialize :kungfu, HashSerializer
    end
```

Another run of your tests may or maynot get a failing test, depending if you have started your development cluster on port 9200 your tests may pass. I also had my test fail saying it wasn't indexed. If you haven't started your development cluster, you will get a lot of noise and an error saying

```bash
    # Failures:
    # 
    #   1) ChuckNorris elasticsearch indexing should index the model into elasticsearch
    #      Failure/Error: ChuckNorris.import  # import the record
    #      
    #      ArgumentError:
    #        chuck_norrises does not exist to be imported into. Use create_index! or the :force option to create it.
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-model-0.1.9/lib/elasticsearch/model/importing.rb:118:in `import'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-model-0.1.9/lib/elasticsearch/model.rb:116:in `import'
    #      # ./spec/models/chuck_norris_spec.rb:29:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # -e:1:in `<main>'
```

This was a red flag. As I probed around I got failures and couldn't find anything. I finally just put `puts ChuckNorris.__elasticsearch__.client.inspect` in my spec and saw that my test ChuckNorris was still expecting port 9200, not 9250. Based on this bit of information, eventually I figured out to add another line of code to `spec/support/elasticsearch.rb`

```ruby
     # Create indexes for all elastic searchable models
     config.before :each, elasticsearch: true do
      ActiveRecord::Base.descendants.each do |model|
        if model.respond_to?(:__elasticsearch__)
          begin
        
            ##
            # This took a long time to figure out. Create a new client for the test object and 
            # set the port to the test port, 9250. Inserting 
            #   puts ModelName.__elasticsearch__.client.inspect
            # should verify that the port is correct.
            model.__elasticsearch__.client = Elasticsearch::Client.new host: 'localhost:9250'
          
            model.__elasticsearch__.create_index!
            model.__elasticsearch__.refresh_index!

           ...
           # rest of code
           ...
```

Elasticsearch should be functional now. Of course there is much more work to be done creating indexing and search strategies. Visit the [elasticsearch-rails](https://github.com/elastic/elasticsearch-rails) for more information. At this point you can commit, push as needed. Merge or submit a pull request as your workflow expects.

You may have noticed the elasticsearch tests are really slow. We can tweak it to make it possible to only run those tests when needed. Edit these files as shown.

```ruby
    # spec/spec_helper.rb
    RSpec.configure do |config|
      config.order = :random
      config.filter_run fast: true   # only run the fast tests by default.
    end


    # spec/models/chuck_norris_spec.rb
    require 'rails_helper'
    
    # The fast: true tag allows us to set it up to run only these
    # tests by default.
    RSpec.describe ChuckNorris, fast: true, type: :model do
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
    
    
    # Make sure and add elasticsearch: true. The slow tag allows us to run these only when needed.
    RSpec.describe ChuckNorris, slow: true, elasticsearch: true, type: :model do
    
    
      describe 'elasticsearch indexing' do
        it 'should index the model into elasticsearch' do
          record = create :chuck_norris   # create a record
          ChuckNorris.import  # import the record
    
          ChuckNorris.__elasticsearch__.refresh_index!  # make sure the index is up to date
    
          terms = record.kungfu[:fact].split(' ')  # so we can search on a single term.
          expect(ChuckNorris.search(terms.sample).records.length).to eq 1
        end
    
      end
    end
```

Now we can control what tests are run as follows. Note. You will need to add `fast: true` to all your default tests now otherwise they won't run. 

```bash
    $ spring rspec #runs only tests tagged as fast.
    $ spring rspec --tag slow # runs slow and fast tests
```

```bash
    $ git add -A
    $ git push origin elasticsearch-#5
 
    # Got to Github and submit a pull request and merge. Delete the branch if desired.

    $ git checkout develop
    $ git pull origin develop
    $ git branch -D elasticsearch-#5
```
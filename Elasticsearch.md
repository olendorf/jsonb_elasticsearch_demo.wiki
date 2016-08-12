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
    $ sudo /etc/init.d/elasticsearch start   # start the service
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
```

## Rails Integration

To integrate Elasticsearch with rails we'll be using the [Chewy gem](https://github.com/toptal/chewy). As usual, add the gem to your Gemfile and bundle install then install Chewy.

```ruby
    gem 'chewy'
```

```bash
    $ bundle install
    $ rails g chewy:install
```

The last command creates a file `config/chewy.yml` which looks like this.

```ruby
    # config/chewy.yml
    # separate environment configs
    test:
      host: 'localhost:9250'
      prefix: 'test'
    development:
      host: 'localhost:9200'
```

These defaults are fine. Chewy also provides some RSpec matchers. You can see them in this [example spec](https://github.com/toptal/chewy/blob/master/lib/chewy/rspec/update_index.rb)So taking a BDD approach lets go ahead and create some tests for our ChuckNorris model. Add the following code to `spec/models/chuck_norris_spec.rb`.

```ruby  
    describe 'elastic search indexing' do
        let(:chuck) { FactoryGirl.build :chuck_norris }
        it 'should index a record on save' do
            expect { chuck.save! }.to update_index(ChuckNorrisIndex::ChuckNorris) 
        end
    end
```

When you run your tests you get an error as expected. 

```bash
    $ spring rspec
    # Failures:

    # 1) ChuckNorris elastic search indexing should index a record on save
    #  Failure/Error: expect { chuck.save! }.to update_index(ChuckNorrisesIndex::ChuckNorris)
     
     # NameError:
     #   uninitialized constant ChuckNorrisIndex
     # # ./spec/models/chuck_norris_spec.rb:30:in `block (3 levels) in <top (required)>'
     # # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
     # # -e:1:in `<main>'
```

Chewy requires we create a new Indexing class for the ChuckNorris class so lets do that.

`app/chewy/chuck_norrises_index.rb`
```ruby
    class ChuckNorrisesIndex < Chewy::Index

    end
```

Stop spring, then rerun the test and you should see progress, or at least a different error. At the risk of being pedantic, we'll go through the errors one by one. I found that they were a bit cryptic sometimes so maybe it will help.

```ruby
    $ spring rspec
    ##
        # Failures:
    # 
    #   1) ChuckNorris elastic search indexing should index a record on save
    #      Failure/Error: expect { chuck.save! }.to update_index(ChuckNorrisesIndex::ChuckNorris)
    #      
    #      NoMethodError:
    #        undefined method `update_index' for #<RSpec::ExampleGroups::ChuckNorris::ElasticSearchIndexing:0x00000006a1a2b0>
    #      # ./spec/models/chuck_norris_spec.rb:30:in `block (3 levels) in <top (required)>'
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
    # Finished in 0.45365 seconds (files took 0.75498 seconds to load)
    # 7 examples, 1 failure
    # 
    # Failed examples:
    # 
    # rspec ./spec/models/chuck_norris_spec.rb:29 # ChuckNorris elastic search indexing should index a record on save


This one looks like we need an update methods of some sort. Going through the Chewy documentation, I made the following change to `app/model/chuck_norris.rb`

```ruby
    class ChuckNorris < ActiveRecord::Base
      serialize :kungfu, Schemas::ChuckNorrisKungfu
      update_index('chuck_norrises#chuck_norris') { self }   # should provide the missing method.
    end
end
```

Run the specs.

```bash
    $ spring rspec
  
    #  ...
    #  ...

    # Failures:
    # 
    #   1) ChuckNorris kungfu schema should coerce knockouts to an integer
    #      Failure/Error: let(:chuck) {  FactoryGirl.create :chuck_norris  }
    #      
    #      Chewy::UnderivableType:
    #        Index `ChuckNorrisesIndex` doesn`t have type named `chuck_norris`
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy.rb:100:in `derive_type'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/observe.rb:28:in `block in update_proc'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/configuration.rb:18:in `block in initialize'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/evaluation.rb:15:in `create'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:12:in `block in result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `tap'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory.rb:42:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:29:in `block in run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:28:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy_syntax_method_registrar.rb:20:in `block in define_singular_strategy_method'
    #      # ./spec/models/chuck_norris_spec.rb:12:in `block (3 levels) in <top (required)>'
    #      # ./spec/models/chuck_norris_spec.rb:15:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # -e:1:in `<main>'
```


Progress of sorts?  If you have exactly what I have, you'll have four errors, three are from the same source (shown above), and seemed most instructive to me. Again following the documentation, I modify `app/chewy/chuck_norrises_index.rb` as shown.

```ruby
    class ChuckNorrisesIndex < Chewy::Index
        define_type ChuckNorris do
            field :fact
        field :knockouts, type: 'integer'
    end
end
```

Running our specs...

```bash
    $ spring rspec

    #  1) ChuckNorris kungfu schema should coerce knockouts to an integer
    #      Failure/Error: let(:chuck) {  FactoryGirl.create :chuck_norris  }
    #      
    #      Chewy::UndefinedUpdateStrategy:
    #        Index update strategy is undefined in current context.
    #        Please wrap your code with `Chewy.strategy(:strategy_name) block.`
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/strategy/base.rb:17:in `update'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/observe.rb:70:in `update_index'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/observe.rb:28:in `block in update_proc'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/configuration.rb:18:in `block in initialize'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/evaluation.rb:15:in `create'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:12:in `block in result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `tap'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory.rb:42:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:29:in `block in run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:28:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy_syntax_method_registrar.rb:20:in `block in define_singular_strategy_method'
    #      # ./spec/models/chuck_norris_spec.rb:12:in `block (3 levels) in <top (required)>'
    #      # ./spec/models/chuck_norris_spec.rb:15:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # -e:1:in `<main>'
```

More progress, we have four errors as shown above, all pretty much the same. Digging around a little led me to [this section of the documentation](https://github.com/toptal/chewy#index-update-strategies). I opted for the `:urgent` strategy update the my rspec as shown.

```ruby
    require 'rails_helper'
    
    RSpec.describe ChuckNorris, type: :model do
        it { should_not respond_to :fact }
        it { should_not respond_to :knockouts }
        it { should respond_to :kungfu }
        
        
        
        describe 'kungfu schema' do
            # let(:chuck) { Chewy.strategy(:urgent) {FactoryGirl.create :chuck_norris} }
            let(:chuck) {  Chewy.strategy(:urgent) { FactoryGirl.create :chuck_norris }  }
            
            it 'should coerce knockouts to an integer' do
                expect(chuck.kungfu.knockouts).to be_a_kind_of Integer
            end
            
            it 'should coerce facts into a string' do
                expect(chuck.kungfu.fact).to be_a_kind_of String
            end
            
            it 'should retrieve knungu as a Schemas module that can yield a hash' do
                expect(chuck.kungfu).to be_a_kind_of Schemas::ChuckNorrisKungfu
                expect(chuck.kungfu.to_hash).to be_a_kind_of Hash
            end
        end
        
        describe 'elastic search indexing' do
            let(:chuck) { Chewy.strategy(:urgent) { FactoryGirl.build :chuck_norris } }
            it 'should index a record on save' do
                expect { chuck.save! }.to update_index(ChuckNorrisesIndex::ChuckNorris) 
            end
        end
    end
```

Rerun our tests...

```bash
    $ spring rspec

    # Just copying the first error.
    # Failures:
    # 
    #   1) ChuckNorris kungfu schema should coerce knockouts to an integer
    #      Failure/Error: let(:chuck) {  Chewy.strategy(:urgent) { FactoryGirl.create :chuck_norris }  }
    #      
    #      Faraday::ConnectionFailed:
    #        Failed to open TCP connection to localhost:9250 (Connection refused - connect(2) for "localhost" port 9250)
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/adapter/net_http.rb:82:in `perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/adapter/net_http.rb:40:in `block in call'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/adapter/net_http.rb:87:in `with_net_http_connection'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/adapter/net_http.rb:32:in `call'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/rack_builder.rb:139:in `build_response'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/connection.rb:377:in `run_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-transport-2.0.0/lib/elasticsearch/transport/transport/http/faraday.rb:21:in `block in perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-transport-2.0.0/lib/elasticsearch/transport/transport/base.rb:257:in `perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-transport-2.0.0/lib/elasticsearch/transport/transport/http/faraday.rb:20:in `perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-transport-2.0.0/lib/elasticsearch/transport/client.rb:128:in `perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-api-2.0.0/lib/elasticsearch/api/namespace/common.rb:21:in `perform_request'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-api-2.0.0/lib/elasticsearch/api/actions/indices/exists.rb:46:in `block in exists'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-api-2.0.0/lib/elasticsearch/api/utils.rb:197:in `__rescue_from_not_found'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-api-2.0.0/lib/elasticsearch/api/actions/indices/exists.rb:45:in `exists'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/index/actions.rb:15:in `exists?'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/import.rb:30:in `import'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/import.rb:56:in `import!'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/strategy/urgent.rb:13:in `update'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/observe.rb:70:in `update_index'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/type/observe.rb:28:in `block in update_proc'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/configuration.rb:18:in `block in initialize'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/evaluation.rb:15:in `create'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:12:in `block in result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `tap'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy/create.rb:9:in `result'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory.rb:42:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:29:in `block in run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/factory_runner.rb:28:in `run'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/factory_girl-4.7.0/lib/factory_girl/strategy_syntax_method_registrar.rb:20:in `block in define_singular_strategy_method'
    #      # ./spec/models/chuck_norris_spec.rb:12:in `block (4 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy/strategy.rb:60:in `wrap'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/chewy-0.8.4/lib/chewy.rb:179:in `strategy'
    #      # ./spec/models/chuck_norris_spec.rb:12:in `block (3 levels) in <top (required)>'
    #      # ./spec/models/chuck_norris_spec.rb:15:in `block (3 levels) in <top (required)>'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/spring-commands-rspec-1.0.4/lib/spring/commands/rspec.rb:18:in `call'
    #      # -e:1:in `<main>'
    #      # ------------------
    #      # --- Caused by: ---
    #      # Errno::ECONNREFUSED:
    #      #   Connection refused - connect(2) for "localhost" port 9250
    #      #   /usr/local/rvm/gems/ruby-2.3.0/gems/faraday-0.9.2/lib/faraday/adapter/net_http.rb:82:in `perform_request'
    # 
```

If we look at our `config/chewy.yml` this makes sense since our tests should be using port 9250. However, if you try `curl http://localhost:9250` you get connection refused, while curl `http://localhost:9200` works. Ideally we do want a nice test cluster that runs separate from our development cluster. Fortunately [Eeasticsearch-extensions](https://github.com/elastic/elasticsearch-ruby/tree/master/elasticsearch-extensions) provides that functionality. I found this step a bit cryptic, so I'll walk through all the errors I got. First, we modify our Gemfile to add the gem, and `bundle install`.

```ruby
   group :test do
    gem "selenium-webdriver"  # Web page interaction
    gem "capybara"  # For integration testing.
    gem "webmock"   # Allows mocking of web apis for instance
    gem 'elasticsearch-extensions'
  end
```
   
Then we want to only start the clusters when we need to. Following this [tutorial](https://medium.com/@rowanoulton/testing-elasticsearch-in-rails-22a3296d989#.nmool1awh) added the following code.

`spec/support/elasticsearch.rb`
```ruby
    require 'elasticsearch/extensions/test/cluster'

    RSpec.configure do |config|
      # Start an in-memory cluster for Elasticsearch as needed
      config.before :all, elasticsearch: true do
        Elasticsearch::Extensions::Test::Cluster.start(port: 9250, nodes: 1, timeout: 120) unless Elasticsearch::Extensions::Test::Cluster.running?(on: 9250)
      end

      # Stop elasticsearch cluster after test run
      config.after :suite do
        Elasticsearch::Extensions::Test::Cluster.stop(port: 9250, nodes: 1) if Elasticsearch::Extensions::Test::Cluster.running?(on: 9250)
      end
    end
```

When I run my tests I get a very perplexing error.


```bash
    $ spring rspec
        # Failures:
    # 
    #   1) ChuckNorris 
    #      Failure/Error: Elasticsearch::Extensions::Test::Cluster.start(port: 9250, nodes: 1, timeout: 120) unless Elasticsearch::Extensions::Test::Cluster.running?(on: 9250)
    #      
    #      NoMethodError:
    #        undefined method `empty?' for nil:NilClass
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:437:in `__determine_version'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:353:in `version'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:364:in `__default_network_host'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:204:in `initialize'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:56:in `new'
    #      # /usr/local/rvm/gems/ruby-2.3.0/gems/elasticsearch-extensions-0.0.22/lib/elasticsearch/extensions/test/cluster.rb:56:in `running?'
    #      # ./spec/support/elasticsearch.rb:6:in `block (2 levels) in <top (required)>'
    #  
    #      ---Further output truncated---  
```

I dug into the source code for the elasticsearch-extensions gem and decided, and also perusing the documentation, I decided that I probably needed to set the path to elasticsearch in an environmental variable.  FYI: I tried doing it in the Rspec script, but it didn't seem to use it.

```bash
    $ echo 'export TEST_CLUSTER_COMMAND=/usr/share/elasticsearch/bin/elasticsearch' >> ~/.profile
    $ source ~/.profile
```

RSpec is a widely used, and well documented automated testing framework. The latest versions also have Cucumber like feature testing as well. I install here with Guard as well, although I admittedly find Guard a bit finicky and use it less and less these days. I also use FactoryGirl and Faker extensively so we'll install those. 

First, do our due versioning diligence.

```bash
    # The '#2' references an issue number. Optional, but should match your 
    # actual issue numbers. 
    $ git checkout -b testing-framework-#2         
```

Add the following to your Gemfile.

```ruby
    group :test do
      gem "selenium-webdriver"  # Web page interaction
      gem "capybara"  # For integration testing.
      gem "webmock"   # Allows mocking of web apis for instance
    end

    group :test, :development do
      gem "rspec-rails"                       # Rspec
      gem "guard-rspec"                       # Integrate Guard with Rspec
      gem "guard-spring"                      # Integrate Guard with Spring
      gem "shoulda-matchers", '2.8.0'         # Really handy RSpec matchers not included with RSpec
      gem "database_cleaner"                  # Allows isolated testing of DB interactions.
      gem 'spring-commands-rspec', group: :development
    end

    # Installed outside of environments to allow access in production. If you don't want this just put it
    # in group :development, :test
    gem "factory_girl_rails"                  # Creates factories for models
    gem 'faker'                               # Handy for creating fake data

    group :development do
      # Access an IRB console on exception pages or by using <%= console %> in views
      gem 'web-console', '~> 2.0'

      # Spring speeds up development by keeping your application running in the background. Read     more:         https://github.com/rails/spring
      gem 'spring'
    end
```

In your terminal run the following.

```bash
    $ bundle install
    # -> Lots'o output

    $ rails g rspec:install
    # Spring is already installed
    # -> Running via Spring preloader in process 5574
    #  create  .rspec
    #  create  spec
    #  create  spec/spec_helper.rb
    #  create  spec/rails_helper.rb

    # If you are using guard
    $ bundle exec guard init spring rspec
    # The following warning can easily be fixed by updating your Ruby
    # -> 16:52:12 - INFO - Writing new Guardfile to /home/ubuntu/workspace/Guardfile
    #    16:52:12 - INFO - spring guard added to Guardfile, feel free to edit it
    #    16:52:12 - INFO - rspec guard added to Guardfile, feel free to edit it
```

Now you should have a new `rspec` directory and `rspec\rails_helper.rb` and `rspec\spec_helper.rb`. Also if you Guardfile if you installed that. Open up `rspec\rails_helper.rb` and uncomment the line that autoloads files in `rspec\support`. As the warning text reads, this could slow things down. Seems to me the best thing to do is put things you always need here, and create another directory for resources, such as shared examples, that should not be required for every test. 

```ruby
    # The following line is provided for convenience purposes. It has the downside
    # of increasing the boot-up time by auto-requiring all files in the support
    # directory. Alternatively, in the individual `*_spec.rb` files, manually
    # require only the support files necessary.
    #
    Dir[Rails.root.join('spec/support/**/*.rb')].each { |f| require f }  # Uncomment this line

    # Checks for pending migration and applies them before tests are run.
    # If you are not using ActiveRecord, you can remove this line.
    ActiveRecord::Migration.maintain_test_schema!

    RSpec.configure do |config|
    ...
    ...
```

I usually delete the `test` directory, but that isn't really necessary. Next we'll include some helpers. 

Create a new file `rspec/support/factory_girl.rb` and add the following code. This is optional. It allows you to use
`create :model_name` instead of `FactoryGirl.create :model_name` in your tests. Some folks prefer to avoid the *magic* and don't use these helper methods.

```ruby
    RSpec.configure do |config|
      config.include FactoryGirl::Syntax::Methods
    end
```

Create a new file `rspec/support/database_cleaner.rb` and add the following code. Borrowed from this [helpful page](https://github.com/eliotsykes/rspec-rails-examples/blob/master/spec/support/database_cleaner.rb).

```ruby
    # Installing database_cleaner:
    
    # 0. Check spec/support dir is auto-required in spec/rails_helper.rb.
    #
    # 1. Add database_cleaner to Gemfile:
    #
    # group :test do
    #   gem 'database_cleaner'
    # end
    
    # 2. IMPORTANT! Comment out the "config.use_transactional_fixtures = ..." line 
    #    in spec/rails_helper.rb (we're going to configure it in this file you're
    #    reading instead).
    
    # 3. Create a file like this one you're reading in spec/support/database_cleaner.rb:
    RSpec.configure do |config|
    
      config.use_transactional_fixtures = false
      
      config.before(:suite) do
        if config.use_transactional_fixtures?
          
          raise(<<-MSG)
    
            Delete line `config.use_transactional_fixtures = true` from rails_helper.rb
            (or set it to false) to prevent uncommitted transactions being used in
            JavaScript-dependent specs.
    
            During testing, the Ruby app server that the JavaScript browser driver
            connects to uses a different database connection to the database connection
            used by the spec.
            
            This Ruby app server database connection would not be able to see data that
            has been setup by the spec's database connection inside an uncommitted
            transaction.
    
            Disabling the use_transactional_fixtures setting helps avoid uncommitted
            transactions in JavaScript-dependent specs, meaning that the Ruby app server
            database connection can see any data set up by the specs.
    
          MSG
    
        end
      end
      
      config.before(:suite) do
        DatabaseCleaner.clean_with(:truncation)
      end
    
      config.before(:each) do
        DatabaseCleaner.strategy = :transaction
      end
    
      config.before(:each, type: :feature) do
        # :rack_test driver's Rack app under test shares database connection
        # with the specs, so we can use transaction strategy for speed.
        driver_shares_db_connection_with_specs = Capybara.current_driver == :rack_test
    
        if driver_shares_db_connection_with_specs
          DatabaseCleaner.strategy = :transaction
        else
          # Non-:rack_test driver is probably a driver for a JavaScript browser
          # with a Rack app under test that does *not* share a database 
          # connection with the specs, so we must use truncation strategy.
          DatabaseCleaner.strategy = :truncation
        end
      end
    
      config.before(:each) do
        DatabaseCleaner.start
      end
    
      config.after(:each) do
        DatabaseCleaner.clean
      end
    
    end
```

As instructed in the comments, open `rspec\rails_helper.rb` and comment out the line shown below

```ruby
      # If you're not using ActiveRecord, or you'd prefer not to run each of your
      # examples within a transaction, remove the following line or assign false
      # instead of true.
      # config.use_transactional_fixtures = true
```

You can change your output a variety of ways. The default is a bunch of green dots for passing tests and red Fs for failing tests. I prefer my tests printed out in documentation format. To do this open `.rspec` and make it look
like this.

```bash
    --color
    --format documentation
    --require spec_helper
```

A simple sanity test. In the terminal do the following.

```bash
    spring rspec
    # -> Running via Spring preloader in process 5662
    #    No examples found.


    #  Finished in 0.00095 seconds (files took 0.15476 seconds to load)
    # 0 examples, 0 failures
```

Do our proper versioning.

```bash
    $ git add -A
    $ git commit -m "testing framework added"
    $ git push origin testing-framework-#2 
```

Then go to github and submit your pull request. As an admin, do the merge and go ahead and delete that branch. All your changes are on develop, so pull those back into your local repo.

```bash
    $ git checkout develop
    $ git pull origin develop
    $ git branch -D testing-framework-#2 
```
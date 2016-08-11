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

Now you should have a new `rspec` directory and `rspec\rails_helper.rb` and `rspec\rspec_helper.rb`. Also if you Guardfile if you installed that. Open up `rspec\rails_helper.rb` and uncomment the line that autoloads files in `rspec\support`. As the warning text reads, this could slow things down. Seems to me the best thing to do is put things you always need here, and create another directory for resources, such as shared examples, that should not be required for every test. 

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

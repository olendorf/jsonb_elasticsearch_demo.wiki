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

Coveralls is a great service that does does test coverage for you. Once you have everything else done it is pretty easy to set up. Got to the [Coveralls page](https://coveralls.io), and add the repository. If you don't see it on your list, try syncing the repos. It works almost the same as travis.ci. First set up a new branch and push it up to Github.

```bash
    $ git checkout -b coveralls-#8
    $ git push origin coveralls-#8
```

Add this line to your Gemfile

```ruby
    # Gemfile

    gem 'coveralls', require: false
```

And `bundle install`

According to the documentation this step is optional but recommended. Create a file called `.coveralls.yml` and add this line

```yml
    # .coveralls.yml

    service_name: travis-ci
```

In your `spec/rails_helper.rb` or `spec/spec_helper.rb` add these two lines. 

```ruby
    # spec_helper.rb
    require 'coveralls'
    Coveralls.wear!
```

Thats it! If you run your tests, you'll get some messaging that Coveralls is active, but not sending data because its not in a CI environment. If you push your code up to Github, it should start tracking statistics. I switched my Travis CI to run on pushes and checked that it was all working.
    

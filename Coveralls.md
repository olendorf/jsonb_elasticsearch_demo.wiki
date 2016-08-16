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

You probably didn't get 100% coverage. In my case it is pulling files from `spec/support` and also `spec/factories` that probably shouldn't be included. Coveralls works with SimpleCov to filter these out. Require simplecov above your coveralls require.

```ruby
    # spec_helper.rb
    require 'simplecov'
    require 'coveralls'
    
    SimpleCov.formatter = Coveralls::SimpleCov::Formatter
    SimpleCov.start do
      add_filter 'spec/support'
      add_filter 'spec/factories'
    end  
```

Your code coverage should be 100%, and the world should know! Lets put a badge on our README. While were at it, we can add one for Travis CI as well. The process is about the same for both. Go to the service and repository you want. You should see a badge there. Click at and copy the code for Markdown (assuming that is what you are using) and paste the code into your README. One thing to note, is you have to pick the branch you want to track on this badge. I am choosing the **_develop_** branch.

```markdown
   [![Build Status](https://travis-ci.org/olendorf/hstore_elasticsearch_demo.svg?branch=develop)](https://travis-ci.org/olendorf/hstore_elasticsearch_demo)
    [![Coverage Status](https://coveralls.io/repos/github/olendorf/hstore_elasticsearch_demo/badge.svg?branch=develop)](https://coveralls.io/github/olendorf/hstore_elasticsearch_demo?branch=develop)
 
```
    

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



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

These defaults are fine.

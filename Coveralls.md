Coveralls is a great service that does does test coverage for you. Once you have everything else done it is pretty easy to set up. Got to the [Coveralls page](https://coveralls.io), and add the repository. If you don't see it on your list, try syncing the repos. It works almost the same as travis.ci. First set up a new branch and push it up to Github.

```bash
    $ git checkout -b coveralls-#8
    $ git push origin coveralls-#8
```

Add this line to your Gemfile

```ruby
    gem 'coveralls', require: false
```

And `bundle install`


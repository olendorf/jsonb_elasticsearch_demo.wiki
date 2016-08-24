Cloud 9 sets you up with Sqlite by default and it takes a little work to get Postgresql up and running there. I found [this tutorial](https://github.com/Aerogami/guides/wiki/Cloud9-workspace-setup-with-Rails-and-Postgresql) and modify it only slightly here. Pretty sure this could and should be scripted?

Create a new branch (the issue reference is optional).
```bash
    $ git checkout -b postgresql-#1
```

Edit your Gemfile, removing `sqlite3` and adding `pg`.
```ruby
    source 'https://rubygems.org'

    # Bundle edge Rails instead: gem 'rails', github: 'rails/rails'
    gem 'rails', '4.2.5'
    # Use postgresql as the database for Active Record
    gem 'pg'
    # Use SCSS for stylesheets
    gem 'sass-rails', '~> 5.0'
    ...
    ...
```

In your terminal `$ bundle install`

Edit your database.yml. This assumes you will be using environmental variables for your credentials, which is more secure.
```yml
    ##
    # Allow more secure way of handling credentials as environmental variables
    #
    # $ echo "export USERNAME=username" >> ~/.profile
    #
    # $ echo "export PASSWORD=password" >> ~/.profile
    default: &default
          adapter: postgresql
          encoding: unicode
          pool: 5
          username: <%= ENV['USERNAME'] %>
          password: <%= ENV['PASSWORD'] %>
          host:     <%= ENV['IP'] %>

    development:
      <<: *default
      database: app_development

    test:
      <<: *default
      database: app_test

    production:
      <<: *default
      database: app_production
```

Edit your `~/.profile` by typing this in your terminal. Also add aliases for stopping and starting the database.
```bash
   # User appropriate username and password.
   $ echo "export USERNAME=username" >> ~/.profile
   $ echo "export USERNAME=password" >> ~/.profile
   $ source ~/.profile

   # Cloud 9 free version stops your db after you are off for a bit. This is very handy.
   $ echo 'alias pgstart="sudo service postgresql start"' >> ~/.bashrc
   $ echo 'alias pgstop="sudo service postgresql stop"' >> ~/.bashrc
   $ source ~/.bashrc
```

To use JSONB you need at least postgresql 9.4. At the time of writing Cloud 9 comes with 9.3. To update it run the following commands

```bash
    $ sudo apt-get --purge remove postgresql\*  # Don't do this if you have existing data without backing everything up.
    $ sudo apt-get update
    $ pgstart`
    # Starting PostgreSQL 9.4 database server
     # ...done.
```

Create a database user with these credentials.

```bash
    $ sudo sudo -u postgres psql      # You need the two sudos
```

In Postgresql...

```pgsql
    postgres=# CREATE USER username SUPERUSER PASSWORD 'password';
    # -> CREATE ROLE
    postgres=# \q
```

The default encoding is not UNICODE, so change the template to add that.

```pgsql
    postgres=# UPDATE pg_database SET datistemplate = FALSE WHERE datname = 'template1';
    # -> UPDATE 1

    postgres=# DROP DATABASE template1;
    # -> DROP DATABASE

    postgres=# CREATE DATABASE template1 WITH TEMPLATE = template0 ENCODING = 'UNICODE';
    # -> CREATE DATABASE

    postgres=# UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template1';
    # -> UPDATE 1

    postgres=# \c template1
    # -> You are now connected to database "template1" as user "postgres".

    template1=#  VACUUM FREEZE;               # NOTE THE PROMPT CHANGE
    # -> VACUUM

    template1=# \q
```

We finally get to HSTORE. If you don't know what that is, it allows you to use Postgresql like a documents store such as MongoDB. If you are already using Postgresql, it means one less piece of technology to manage, and according to [this review](http://www.enterprisedb.com/postgres-plus-edb-blog/marc-linster/postgres-outperforms-mongodb-and-ushers-new-developer-reality), out performs MondoDB.

HSTORE requires adding an extension. I had to first update my apt-get repositories, then install the extension. Finally I added HSTORE to my template, so that all databases get the extension. Thanks to these two sites for helping.

- [Enabling hstore for new postgresql](https://gist.github.com/terryjray/3296171)
- [PostgreSQL error: type 'hstore' does not exist](http://clarkdave.net/2012/09/postgresql-error-type-hstore-does-not-exist/)

In your terminal (no need to connect to Postgresql)

```bash
    $ sudo apt-get update                               # may not be necessary, but can't hurt
    # -> lots of stuff

    $ sudo apt-get install postgresql-contrib           # Has HSTORE extension
    $ -> lots of stuff. Say yes when it asks to continue.

    $ psql template1 -c 'create extension hstore;'
    # -> CREATE EXTENSION
```

That should be it. I install Rspec first, but you could create a test model now to test it. But you should at least commit and push your changes.

```bash
    # Assumes you are on the postgresql-#1 branch
    $ git add -A
    $ git commit -m "postgresql and hstore added"
    $ git push origin postgresql-#1 
```

This will create the ability to submit a merge request on Github. Go there and create a **pull request**. Then merge it as allowed by your team. The merge will put all your changes into the **_develop_** branch. Don't forget to do the following.

```bash
    $ git checkout develop  
    $ git pull origin develop
    $ git branch -D postgresql-#1      # its not needed anymore
```

Finally make sure everything is working, and also create your database(s) type the following in your terminal `$ rake db:create`. You should get the next prompt with no errors.
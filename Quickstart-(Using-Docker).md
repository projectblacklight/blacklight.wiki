Blacklight is a Ruby-based [Rails engine](https://guides.rubyonrails.org/engines.html), meaning it provides a small application that runs inside an existing Ruby on Rails project.

This quickstart will walk you through installing Blacklight and Solr, and indexing a sample set of records. If you want information about configuring Blacklight to use an existing Solr index with your data in it, see the [Developing Your Application](https://github.com/projectblacklight/blacklight/wiki#wiki-blacklight-configuration) section of the wiki.

## Dependencies
To get started with Blacklight, first [install Ruby](https://www.ruby-lang.org/en/documentation/installation/) and [install Rails](https://guides.rubyonrails.org/getting_started.html#installing-rails), if you don't have it installed already. You'll need Ruby 2.2.2 or higher, and Rails 5.1 or higher.

To run Solr, you'll also need [Docker](https://docs.docker.com/install/) and [Docker Compose](https://docs.docker.com/compose/install/) installed.

If you are installing/developing on Linux, you will also need a JavaScript runtime installed, e.g. `nodejs`.

### Got Ruby?

You should have Ruby 2.2.2 or greater installed.

```console
$ ruby --version
ruby 2.6.4p104 (2019-08-28 revision 67798) [x86_64-darwin18]
```

### Got Rails?

Blacklight works with Rails 5.1+

```console
$ rails --version
  Rails 5.2.3
```

### Got Docker?

```console
$ docker --version

Docker version 19.03.8, build afacb8b7f0
```

If the `docker` command is not found, download and install the latest version of Docker at https://docs.docker.com/install/.

### Got Docker Compose?

```console
$ docker-compose --version

docker-compose version 1.24.0, build 0aa59064
```

If the `docker-compose` command is not found, download and install the latest version of Docker Compose at https://docs.docker.com/compose/install/.

## Creating a new application the easy way

Run the quickstart install template:

```console
$ mkdir projects
$ cd projects
$ rails new search_app -m https://raw.github.com/projectblacklight/blacklight/master/template.demo.rb
      create  
      create  README.rdoc
      create  Rakefile
      create  config.ru
      create  .gitignore
      create  Gemfile
      create  app
      create  app/assets/javascripts/application.js
      create  app/assets/stylesheets/application.css
      create  app/controllers/application_controller.rb
      create  app/helpers/application_helper.rb
      create  app/views/layouts/application.html.erb
      create  app/assets/images/.keep
      create  app/mailers/.keep
      create  app/models/.keep
      create  app/controllers/concerns/.keep
  
.
.
.
Your bundle is complete! Use `bundle show [gemname]` to see where a bundled
gem is installed.
$ cd search_app
```
### What Does the Easy Way Generator Do?
When you run the Rails generator for a new application, you can pass in the name of a file of template commands to be run after the base generator runs. The template file above runs through steps 1-4 of the 'Hard Way' below.

## Creating a new application the hard way

1. Create a new, blank Rails application

   ```console
   $ rails new my_new_blacklightapp
   $ cd my_new_blacklightapp
    ...
   ```

2. Append these lines to your application's `Gemfile`

    ```ruby
    gem 'blacklight', ">= 7.0"
    ```

    Especially if you are running on Linux (and don't have a working NodeJS runtime at the ready), you may have to add `gem 'therubyracer'` to your gemfile, to get a Javascript runtime needed by the asset pipeline. 

    then, update the bundle

    ```bash
    $ bundle install
    ```

3. Install blacklight using Devise for user authentication:

    If you want to use devise you need to install the appropriate dependencies

    ```bash
    $ gem install devise devise-guests
    ```

    ```bash
    $ rails generate blacklight:install --devise --marc --solr_version=latest
    ```
    Including `--devise` will also generate devise-based Users into your application. If you would prefer to integrate with an alternative user authentication provider, see the [[User Authentication]] documentation.

    Including `--marc` will also generate `blacklight-marc` into your application, which adds library-specific functionality out-of-the-box. 

4. Run your database migrations to create Blacklight's database tables:

    ```console
    $ rake db:migrate
    ```

## Easy or Hard: After creating your new application
1.  Make sure your Solr server is running.

    ```console
    $ bundle exec solr_wrapper
    ```
   You should be able to navigate to Solr at http://localhost:8983/solr/#/blacklight-core/query

2. Index some data. You can index test the MARC records provided with Blacklight by running:

    ```console
    $ rake solr:marc:index_test_data
    ```
   Depending on the version of Solr you're using, you may see a warning that can be safely ignored:

   ```console
   Warning: Specifying binary request handling from a Solr Server that doesn't support it. Enable it in the solrconfig file for that server.
   ```
3. Start up your application

    ```console
    $ rails server
    ```

Visit the catalog at [[http://localhost:3000/catalog]]. 

![Blacklight Home Page](https://f.cloud.github.com/assets/111218/2059077/5f10e090-8b95-11e3-9cac-72d8e0e5968e.png)

You should see the Blacklight interface with 30 MARC records for testing. Additional MARC records are available from the [[blacklight-data|https://github.com/projectblacklight/blacklight-data]] repository. These can be ingested into Solr using SolrMarc, 

```console
$ rake solr:marc:index MARC_FILE=(path to file)
```

Note: To view your newly indexed data in Solr, you must check the "edismax" option at the bottom of the query interface in the Solr Admin, or add the following to the query URL: &defType=edismax

See [[Configuring and Customizing Blacklight]] for information about how to customize the Blacklight user interface, search experience, and more.
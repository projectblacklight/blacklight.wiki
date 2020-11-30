Blacklight is a Ruby on Rails Engine plugin, meaning it provides a small application that runs inside an existing Ruby on Rails project.

This Quickstart will walk you through installing Blacklight and Solr, and indexing a sample set of records. If you want information about configuring Blacklight to use an existing Solr index with your data in it, see the [Developing Your Application](https://github.com/projectblacklight/blacklight/wiki#wiki-blacklight-configuration) section of the wiki.

## Dependencies
To get started with Blacklight, first [install Ruby](https://gorails.com/setup/#ruby) and [install Rails](https://gorails.com/setup/#rails), if you don't have it installed already. You'll need Ruby 2.5 or higher (with 2.7 you can avoid mysterious thor bugs regarding _superclass mismatch for class Command_), and Rails 5.1 or higher.

To run Solr, you'll also need Java installed.

If you are installing/developing on Linux, you will also need a JavaScript runtime installed, e.g. nodejs.

### Got Ruby?

You should have Ruby 2.5 or greater installed.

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

### Got Java?

```console
$ java -version

java version "1.8.0_77"
Java(TM) SE Runtime Environment (build 1.8.0_77-b03)
Java HotSpot(TM) 64-Bit Server VM (build 25.77-b03, mixed mode)
```

The output will vary, but you need to make sure you have version 1.8 or higher. If you don't have the required version, or if the java command is not found, download and install the latest version of the JDK from Oracle at http://www.oracle.com/technetwork/java/javase/downloads/index.html.

Blacklight is built on top of Rails, which is undergoing a transition in how it handles assets. That means there is more than one "right way". If you are not familiarized with different javascript runtimes or don't have an opinion about the different Rails asset pipelines options, installing nodejs and yarn, as shown below, will make your Blacklight installation easier. However, Blacklight allows other choices, like using sprockets and nodejs.

### Got nodejs?

```console
$ node --version
v10.21.0
$ nodejs --version
v10.21.0
```

You may install node, a Javascript runtime library,  from your OS packaging system, if available, or following the https://nodejs.org/  instructions. Node and Nodejs are synonyms and often one symlinks the other.

### Got yarn?

```console
$ yarn --version
1.22.5
```

Yarn is needed to install Javascript packages and its dependencies, as part of the Rails Webpacker gem.  Please follow the https://yarnpkg.com/en/docs/install instructions.  Yarn is very sensible to being up to date, so unless your OS package is the same than upstream, you'll get errors.  To avoid them, better use upstream version.
## Creating a new application the easy way

Install the solr_wrapper gem, a dependency of the quickstart template. (Note: if you use `rbenv`, you may need to run `rbenv rehash` afterwards for the Ruby environment to find the `solr_wrapper` executable.)

```console
$ gem install solr_wrapper
```

After you've installed `solr_wrapper`, run the quickstart install template:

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
    gem 'blacklight', ">= 6.1"
    gem 'solr_wrapper'
    ```

    Especially if you are running on Linux, you may have to add `gem 'therubyracer'` to your gemfile, to get a Javascript runtime needed by the asset pipeline. 

    then, update the bundle

    ```bash
    $ bundle install
    ```

    In case you get an error (Your ExecJS runtime therubyracer (V8) isn't supported by autoprefixer-rails), change `therubyracer` for `mini_racer`.


3. Install Blacklight using Devise for user authentication:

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
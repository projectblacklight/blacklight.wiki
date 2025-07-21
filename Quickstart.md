Blacklight is a [Ruby on Rails Engine](https://guides.rubyonrails.org/engines.html), meaning it provides a small application that runs inside an existing Ruby on Rails project.

This Quickstart will walk you through installing Blacklight and Solr, and indexing a sample set of records. If you want information about configuring Blacklight to use an existing Solr index with your data in it, see the [Developing Your Application](https://github.com/projectblacklight/blacklight/wiki#wiki-blacklight-configuration) section of the wiki.

## Dependencies
To get started with Blacklight, first [install Ruby](https://gorails.com/setup/#ruby) and [install Rails](https://gorails.com/setup/#rails), if you don't have it installed already. You'll need Ruby 3.0 or higher, and Rails 6.1 or higher.

To run Solr, you'll also need Java installed. If you have Solr running already or your system or in a Docker container, you can skip the Java setup. 

If you are installing/developing on Linux, you will also need a JavaScript runtime installed, e.g. nodejs.

### Got Ruby?

You should have Ruby 3.2 or greater installed.

```console
$ ruby --version
ruby 3.3.6 (2024-11-05 revision 75015d4c1f) [arm64-darwin24]
```

### Got Rails?

Blacklight works with Rails 7.1+

```console
$ rails --version
Rails 8.0.1
```

### Got Java?

```console
$ java -version

openjdk version "21.0.5" 2024-10-15
OpenJDK Runtime Environment Homebrew (build 21.0.5)
OpenJDK 64-Bit Server VM Homebrew (build 21.0.5, mixed mode, sharing)
```

The output will vary, but you need to make sure you have version 17 or higher. If you don't have the required version, or if the java command is not found, download and install the latest version of the JDK from Oracle at http://www.oracle.com/technetwork/java/javase/downloads/index.html.

### Assets (Stylesheets and Javascript)

Blacklight is built on top of Rails, which is undergoing a transition in how it handles assets. That means there is more than one "right way". If you are not familiarized with different javascript runtimes or don't have an opinion about the different Rails asset pipelines options, installing nodejs and yarn, as shown below, will make your Blacklight installation easier. However, Blacklight allows other choices, like using sprockets and nodejs.

### Got nodejs?

```console
$ node --version
v23.6.0
```

You may install node, a Javascript runtime library, from your OS packaging system if available, or following the https://nodejs.org/  instructions.

### Got yarn?

```console
$ yarn --version
1.22.22
```

Yarn is needed to install Javascript packages and its dependencies.  Please follow the https://yarnpkg.com/en/docs/install instructions.  Yarn is very sensible to being up to date, so unless your OS package is the same than upstream, you'll get errors.  To avoid them, better use upstream version.

#### Importmaps

Rails 7 & 8 ships with support for importmaps. If this seems like a good fit for your needs, you can avoid installation of `yarn`. For more, see the documentation on [`importmap-rails`](https://github.com/rails/importmap-rails). You'll sill need `node` as a JS runtime for use with `sprockets`, part of Rails' asset management system.

## Creating a new application the easy way

Install the solr_wrapper gem, a dependency of the quickstart template. (Note: if you use `rbenv`, you may need to run `rbenv rehash` afterwards for the Ruby environment to find the `solr_wrapper` executable.)

```console
$ gem install solr_wrapper
```

After you've installed `solr_wrapper`, run the quickstart install template:

```console
$ mkdir projects
$ cd projects
$ rails new search_app --css bootstrap -m https://raw.github.com/projectblacklight/blacklight/main/template.demo.rb
      create
      create  README.md
      create  Rakefile
      create  .node-version
      create  .ruby-version
      create  config.ru
      create  .gitignore
      create  .gitattributes
      create  Gemfile
         run  git init from "."
Initialized empty Git repository in /Users/jcoyne85/workspace/sul-dlss/search_app/.git/
      create  app
      create  app/assets/stylesheets/application.css
      create  app/controllers/application_controller.rb
      create  app/helpers/application_helper.rb
      create  app/jobs/application_job.rb
      create  app/mailers/application_mailer.rb
      create  app/models/application_record.rb
      create  app/views/layouts/application.html.erb
      create  app/views/layouts/mailer.html.erb
      create  app/views/layouts/mailer.text.erb
      create  app/views/pwa/manifest.json.erb
      create  app/views/pwa/service-worker.js
      create  app/assets/images
      create  app/assets/images/.keep
      create  app/controllers/concerns/.keep
      create  app/models/concerns/.keep
  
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
   $ rails new my_new_blacklightapp --css bootstrap
   $ cd my_new_blacklightapp
    ...
   ```

2. Append this line to your application's `Gemfile`

    ```ruby
    gem 'blacklight', ">= 7.1"
    ```

    then, update the bundle

    ```bash
    $ bundle install
    ```

3. Install Blacklight using Devise for user authentication:

    If you want to use devise you need to install the appropriate dependencies

    ```bash
    $ gem install devise devise-guests
    ```

    ```bash
    $ rails generate blacklight:install --devise --marc --solr_version=latest
    ```
#### Options during Blacklight installation
- Including `--devise` will also generate devise-based Users into your application. If you would prefer to integrate with an alternative user authentication provider, see the [[User Authentication]] documentation.
- Including `--marc` will also generate `blacklight-marc` into your application, which adds library-specific functionality out-of-the-box. 
- Including `--solr_version=x.x.x` will tell `solr_wrapper` to use a specific [Solr version](https://solr.apache.org/downloads.html).
- Including `--bootstrap-version=(4 or 5)` will tell Blacklight to use a specific version of Bootstrap (version 4 or 5 are supported as of Blacklight 8)
- Including `--skip-assets` can be used to skip installation of Style and Javascript assets. This is desirable if you are intending to use Blacklight solely as an API.
- Including `--skip-solr` to skip installation of `solr-wrapper` and Solr. Use this if you're using the included Dockerfile or already have a Solr index.

See the [install generator file](https://github.com/projectblacklight/blacklight/blob/main/lib/generators/blacklight/install_generator.rb) to deduce any additional available parameters.

4. Run your database migrations to create Blacklight's database tables:

    ```console
    $ ./bin/rails db:migrate
    ```

## Easy or Hard: After creating your new application
1.  Make sure your Solr server is running.

    ```console
    $ bundle exec solr_wrapper
    ```
   You should be able to navigate to Solr at http://localhost:8983/solr/#/blacklight-core/query

2. Index some data. You can index test the MARC records provided with Blacklight by running:

    ```console
    $ bundle exec rake solr:marc:index_test_data
    ```
   Depending on the version of Solr you're using, you may see a warning that can be safely ignored:

   ```console
   Warning: Specifying binary request handling from a Solr Server that doesn't support it. Enable it in the solrconfig file for that server.
   ```
3. Start up your application

    Since we are using `-css bootstrap` which uses `cssbundling-rails`, we need to start in a way that will start all processes in your `Procfile.dev`, including a CSS compiler. 

    ```console
    $ ./bin/dev
    ```

Visit the catalog at [[http://localhost:3000/catalog]]. 

![Blacklight Home Page](https://f.cloud.github.com/assets/111218/2059077/5f10e090-8b95-11e3-9cac-72d8e0e5968e.png)

You should see the Blacklight interface with 30 MARC records for testing. Additional MARC records are available from the [[blacklight-data|https://github.com/projectblacklight/blacklight-data]] repository. These can be ingested into Solr using SolrMarc, 

```console
$ bundle exec rake solr:marc:index MARC_FILE=(path to file)
```

Note: To view your newly indexed data in Solr, you must check the "edismax" option at the bottom of the query interface in the Solr Admin, or add the following to the query URL: &defType=edismax

See [[Configuring and Customizing Blacklight]] for information about how to customize the Blacklight user interface, search experience, and more.
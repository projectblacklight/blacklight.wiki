Warning: only for new sites currently. Currently for an unpulled branch. Use at own risk.

## Pre-requisites
 * ruby v 1.8.7 or higher
 * git
 * java 1.5 or higher
 * access to a command prompt on the machine to install
    (preferably unix based)

In addition, you must have the Bundler and Rails ruby gems installed:

```bash
$ gem install bundler
$ gem install rails
```

## Install and Use

1. Create a new rails 3 application

    ```bash
    $ rails new my_app      
    #      create  
    #      create  README
    #      create  Rakefile
    #      create  config.ru
    #      create  .gitignore
    #      create  Gemfile
    #      [...]

    $ cd my_app
    ```

    Rails automatically created an `index.html` file; Blacklight will provide a default `root` route, so you probably want to remove it:

    ```bash
    $ rm public/index.html
    ```

2. Add blacklight to your gem file:

    Appending this line to your application's `Gemfile`

    ```ruby
    gem 'blacklight', :git => "git://github.com/cul/blacklight.git", :branch => "rails31"
    ```


    And then append inside the "group :assets do" block 

    ```ruby
    gem 'compass', '0.12.alpha.0'
    ```

    and update the bundle

    ```bash
    $ bundle install
    ```

3. Install blacklight using Devise for user authentication: 

    ```bash
    $ gem install devise
    $ rails generate blacklight --devise
    ```
    If you would like to integrate with an existing user authentication provider, see [[User Authentication]].

4. Run your database migrations

    ```bash
    $ rake db:migrate
    ```

5. You will need a Solr setup, referred to in your config/solr.yml. You can install
an example jetty container with Solr, that has Solr configured to work with
Blacklight's defaults, like:

    ```bash
    $ rails generate blacklight:jetty
    ```

    You can also install your own Solr or use an existing install. But Blacklight
configuration needs to match your Solr setup, and there are certain things
in a Solr setup that Blacklight requires. To generate some Solr config files
that match what default Blacklight expects:

    ```bash
    $ rails generate blacklight:solr_conf path/to/output/directory/
    ```
  
    Start the Jetty/Solr server

    ```bash
    $ java -jar ./jetty/start.jar &
    ```

    or

    ```bash
    $ cd jetty && java -jar start.jar &
    ```

6. Index some data. The easiest way is to index the test MARC data:

    ```bash
    $ rake solr:marc:index_test_data
    ```

7. Start up your application

    ```bash
    $ rails server
    ```

Visit the catalog at [[http://localhost:3000/catalog]]

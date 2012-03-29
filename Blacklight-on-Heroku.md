Blacklight can be deployed on [Heroku](http://heroku.com/), a Platform-as-a-Service (PaaS) provider that supports Ruby. This walkthrough assumes some familiarity with Heroku and that you already have a Heroku account. For more information on working with Heroku, please see [Getting Started with Heroku](https://devcenter.heroku.com/articles/quickstart).

## Create a new Blacklight app
* Use the Blacklight [[Quickstart]] to create a new Rails application:

    ```bash
    $ rails new blheroku      
    #      create  
    #      create  README
    #      create  Rakefile
    #      create  config.ru
    #      create  .gitignore
    #      create  Gemfile
    #      [...]
    
    $ cd blheroku
    $ rm public/index.html

* Append this line to your application's `Gemfile`:

    ```ruby
    gem 'blacklight'
    ```

* Change the database-related gems in your `Gemfile` from:

    ```ruby
    gem 'sqlite3'
    ```

    * to the following:

    ```ruby
gem 'sqlite3', :groups => [:development, :test]
gem 'pg', :group => :production
    ```

* Change your asset-related gems in your `Gemfile` from:

   ```ruby
# Gems used only for assets and not required
# in production environments by default.
group :assets do
gem 'sass-rails',   '~> 3.2.3'
gem 'coffee-rails', '~> 3.2.1'

# See https://github.com/sstephenson/execjs#readme for more supported runtimes
# gem 'therubyracer'

gem 'uglifier', '>= 1.0.3'
end

# ... probably at the bottom from here on out

gem "compass-rails", "~> 1.0.0", :group => :assets
gem "compass-susy-plugin", "~> 0.9.0", :group => :assets
    ```

* to the following: 

    ```ruby
# Gems used only for assets and not required
# in production environments by default.
gem 'sass-rails',   '~> 3.2.3'
gem 'coffee-rails', '~> 3.2.1'

# See https://github.com/sstephenson/execjs#readme for more supported runtimes
# gem 'therubyracer'

gem 'uglifier', '>= 1.0.3'

# ... probably at the bottom from here on out

gem "compass-rails", "~> 1.0.0"
gem "compass-susy-plugin", "~> 0.9.0"
```

5. Install the gems using Bundler:

   ```bash
   $ bundle install
   ```

5. Make sure you have the Heroku gem:

    ```bash
    $ gem install heroku
    ```
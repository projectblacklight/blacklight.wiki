## Using Blacklight source checkout as gem for development

The ordinary install instructions install the BL gem (which is not
full source code) in wherever your system installs gems. 

Sometimes, especially for development, it's useful to check out
a complete copy of the blacklight source code, and link your app
to that as a 'gem' instead. 

Checkout the code:
```bash
  $ git clone git@github.com:projectblacklight/blacklight.git  
```

(While the rails3 branch is still a seperate branch called 'rails3', 
if you'd like to checkout the rails3 branch, or any other particular
branch/tag using ordinary git commands:
```bash
  $ cd blacklight
  $ git checkout -t origin/rails3
```
)
  
Now, in your local app's Gemfile, simply specify that it should find
the Blacklight gem at this source checkout location:
```bash
   gem 'blacklight', :path=>"./relative/path/to/blacklight_checkout"
```
   
You can have the blacklight source checkout anywhere you want, referred
to by absolute or relative path. You can have it inside your local app's
directory if you want, or you can have it outside using a relative path
beginning with "../".  If you have it inside your app's root, you can
even use 'git submodule' techniques to link your app to a particular
git commit, like some of us did in Rails2 Blacklight. (But you probably
don't want it in your local apps ./vendor/plugins, that'll likely
confuse Rails, since it's already being referred to in your Gemfile). 

## Running Blacklight's own tests

Any application that refers to a Blacklight gem using a source checkout
(see above) can run the automated tests (cucumber and rspec) that
come with Blacklight source. 

Of course, if you've customized the app quite a bit, the tests may not
pass, as they test expected default behavior in some cases. So ordinarily
tests are run against a pretty basic stub app. The tests also
test authentication features, so expect the app to have auth features
installed, for instance with a Devise install.

To run the tests:

* Create a stub app with BL with devise, following the ordinary instructions for
  installing blacklight, but linking to a source checkout of Blacklight
  following the instructions above in "Using Blacklight source checkout
  as gem for development"
* You also need to include some gems in your test app's Gemfile needed for
  running our tests:
```ruby
       group :development, :test do 
          gem "rspec"
          gem "rspec-rails", "~>2.5.0"       
          gem "cucumber-rails"
          gem "database_cleaner"  
          gem "capybara"
          gem "webrat"
          gem "aruba"
       end
```

* run `bundle install` in the test app, and don't forget `rake db:migrate`
* complete the install of cucumber:  'rails g cucumber:install'
* remove /public/index.html (blacklight tests expect / to map to catalog)
* You need to install a jetty/solr with test data for testing. You can do that
  like this (from your stub app home directory):
```bash
$  rails generate blacklight:jetty test_jetty -e test
$  rake solr:marc:index_test_data RAILS_ENV=test
```
* Now use some rake tasks that come with Blacklight to actually run the tests. 
  Run these from your stub app:
  * `rake blacklight:cucumber:with_solr` -- run tests in BL, start and stop the test jetty/solr around tests
  * `rake blacklight:cucumber` -- run tests in BL, no jetty/solr. (Tests will fail unless you start it yourself)
  * `rake blacklight:spec:with_solr`
  * `rake blacklight:spec`
  * the standard rails tasks for cucumber/rspec are all included with 
    blacklight: prefix, and should work as expected, but using
    specs/features defined in BL plugin instead of in your local
    app. (Not every variant has a :with_solr yet). 



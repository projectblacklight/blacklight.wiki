# Install and Use

1. Create a new rails 3 application
```bash
$ rails new my_app
```

2. Add blacklight to your gem file,  by editing the `Gemfile`
```ruby.
# Append this line to the end of the file:
gem 'blackight'
```

3. Install blacklight using Devise for user authentication: 
```ruby
$ rails generate blacklight --devise
```
If you would like to integrate with an existing user authentication provider, see [[Blacklight 3.x User Authentication]].

4. Run your database migrations
```ruby
$ rake db:migrate
```

5. You will need a Solr setup, referred to in your config/solr.yml. You can install
an example jetty container with Solr, that has Solr configured to work with
Blacklight's defaults, like:
```ruby
$ rails generate blacklight:jetty
```
You can also install your own Solr or use an existing install. But Blacklight
configuration needs to match your Solr setup, and there are certain things
in a Solr setup that Blacklight requires. To generate some Solr config files
that match what default Blacklight expects:
```ruby
$ rails generate blacklight:solr_conf path/to/output/directory/
```  

6. Start up your application
```ruby
$ rails server
```

Visit the catalog at [[http://localhost:3000/catalog]]



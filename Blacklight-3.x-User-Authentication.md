## [[Installing with Devise|Blacklight 3.x Quickstart]]

## Install and Use (with a custom user authentication system)

Blacklight 3 requires Rails 3.0 or greater.

Add the blacklight gem to your ./Gemfile

```ruby
  gem 'blacklight'
```

```bash
$ bundle install
```

If you have a user model already, the Blacklight generator will connect to it automatically during installation.  However, you will need to make sure the following named routes are included in your /config/routes.rb file:

```ruby
  match 'new_user_session',          :to => 'Your User Session Controller # Log in action'
  match 'destroy_user_session',      :to => 'Your User Session Controller # Log Out action'
  match 'edit_user_registration',    :to => 'Your User Session Controller # Account edit action'
```

One blacklight view uses #to_s on your user model to get a user-displayable account name/identifier for the currently logged in account, you probably want to have such a method. 

And you will need to make sure the following methods are available both on controllers and as helpers:

* `current_user`   - Which should return a user object that include Blacklight::User
* `user_session`   - Which are included in your /config/routes.rb file:


Once these are in place, you can run the Blacklight Installation Generator:
```bash
$  rails generate blacklight [MODEL NAME]
```
Where model name is the name of your user model.

Execute your migrations, and you should be good to go.
```bash
$ rake db:migrate
```

Start up your application
```bash
$ rails server
```

Visit the catalog at [[http://localhost:3000/catalog]]

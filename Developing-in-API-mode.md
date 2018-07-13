If you want to just make an API with Blacklight 7 (avoiding the UI components), do the following:

1. `rails new my_api --api`
1. Add `gem 'blacklight'` to the `Gemfile` and `bundle install`
1. `rails generate blacklight:install`
1. Add `include ActionController::MimeResponds` to `ApplicationController` in order to provide `respond_to`
1. Add a `app/views/catalog/index.html.erb` to prevent blacklight from rendering the welcome message.  
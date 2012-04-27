# Blacklight 3.5 Release Notes And Upgrade Guide

## Release Notes

## Upgrade Guide

## i18n
 (todo)

## RecordMailer default email

In config/environments/development.rb:
```ruby
ActionMailer::Base.default :from => 'default@development-server.com'
```

In config/environments/production.rb:
```ruby
ActionMailer::Base.default :from => 'default@production-server.com'
```

You can also target the RecordMailer directly:

```ruby
RecordMailer.default :from => 'no-reply@projectblacklight.org'
```
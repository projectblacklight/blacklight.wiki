## Using Blacklight source checkout as gem for development

The ordinary install instructions install the BL gem (which is not
full source code) in wherever your system installs gems. 

Sometimes, especially for development, it's useful to check out
a complete copy of the blacklight source code, and link your app
to that as a 'gem' instead. 

Checkout the code:

    $ git clone git@github.com:projectblacklight/blacklight.git  


## Automatically generate a test application (and run the tests)
Blacklight comes with a rake task you can use to create a complete test application.  It supports Ruby 2.0.0, Ruby 1.9.3+ and JRuby 1.7.1+.

Requirements:

  * Java (1.6 or above)

From the root directory of your git checkout:

```
rake ci  
```

This loads the fixtures and then runs specs and cucumber tests.

If you just want to run specs you can do:

```
rake spec
rake spec SPEC=just/one_spec.rb
```

Simlarly to run just the cucumber features do:
```
rake blacklight:cucumber
```
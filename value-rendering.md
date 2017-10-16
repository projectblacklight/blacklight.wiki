Blacklight provides a pipeline of operations that are performed on each field value.  This is defined in the [Blacklight::Rendering::Pipeline](https://github.com/projectblacklight/blacklight/blob/master/app/presenters/blacklight/rendering/pipeline.rb) class. 

By default this class defines a list of operations to perform on each field (each possibly with multiple values):
```ruby
self.operations = [HelperMethod, LinkToFacet, Microdata, Join]
```

The [HelperMethod](https://github.com/projectblacklight/blacklight/blob/master/app/presenters/blacklight/rendering/helper_method.rb) executes the helper method (if it is defined in the field configuration) and then terminates the pipeline.

The [LinkToFacet](https://github.com/projectblacklight/blacklight/blob/master/app/presenters/blacklight/rendering/link_to_facet.rb) turns the value into a link to the facet with that value.

The [Microdata](https://github.com/projectblacklight/blacklight/blob/master/app/presenters/blacklight/rendering/microdata.rb) decorates the value with (Schema.org)[http://schema.org] microdata.

The [Join](https://github.com/projectblacklight/blacklight/blob/master/app/presenters/blacklight/rendering/join.rb) takes the list of values and concatenates them with [to_sentence](http://api.rubyonrails.org/classes/Array.html#method-i-to_sentence)


https://github.com/sul-dlss/dlme/blob/master/config/initializers/blacklight.rb
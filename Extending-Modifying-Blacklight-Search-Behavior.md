# Overview
The most confusing part of the Blacklight search behavior is the three levels on which search parameters may be set:

* Solr
*  RSolr
*  Blacklight

The Solr [[Request Handlers|http://wiki.apache.org/solr/SolrRequestHandler]] may be configured in the [[solrconfig.xml|http://wiki.apache.org/solr/SolrConfigXml]] and are baked into the request handler itself.

```xml
  <requestHandler name="standard" class="solr.SearchHandler" >
     <lst name="defaults">
       <str name="echoParams">explicit</str>
       <str name="rows">10</str> 
       <str name="fl">*</str>   
       <str name="facet">true</str>
       <str name="facet.mincount">1</str>
       <str name="facet.limit">30</str> 
       <str name="facet.field">access_facet</str>
       <str name="facet.field">author_person_facet</str>
       <str name="facet.field">author_other_facet</str>
       <str name="facet.field">building_facet</str>
       <str name="facet.field">callnum_1_facet</str>
       <str name="facet.field">era_facet</str>
       <str name="facet.field">format</str>
       <str name="facet.field">geographic_facet</str>
       <str name="facet.field">language</str>
       <str name="facet.field">pub_date_group_facet</str>
       <str name="facet.field">topic_facet</str>
     </lst>
  </requestHandler>
```

[[RSolr|https://github.com/mwmitchell/rsolr/]] and [[RSolr-ext|https://github.com/mwmitchell/rsolr-ext]] is the Ruby library Blacklight uses to communicate with the Solr server. These handle the mapping of Ruby structures into URL parameters for Solr, including [[mapping common English terms to Solr parameter names|https://github.com/mwmitchell/rsolr-ext/blob/master/lib/rsolr-ext/request.rb#L5]]. 

Finally, within Blacklight itself, the [[Blacklight::SolrHelper|https://github.com/projectblacklight/blacklight/blob/master/lib/blacklight/solr_helper.rb#L59]] module handles the application logic for combining application-wide configuration, controller-provided defaults, and user-supplied parameters.

# Extending Blacklight::SolrHelper#solr_search_params

To add new search behaviors (e.g. authorization controls, pre-parsing query strings, etc), the easiest route is to provide an alternative #solr_search_params function to handle the parameter mapping. 

The first step is to extend the Blacklight CatalogController within the application by adding *./app/controllers/catalog_controller.rb*, which may look something like this:

```ruby
require_dependency 'vendor/plugins/blacklight/app/controllers/catalog_controller.rb'
class CatalogController < ApplicationController 
end
```

## The basic approach

Within the controller itself, you can provide an alternative #solr_search_params method:

```ruby
require_dependency 'vendor/plugins/blacklight/app/controllers/catalog_controller.rb'
class CatalogController < ApplicationController 
  def solr_search_params(extra_controller_params={})
    solr_parameters = super extra_controller_params
    # add custom logic here
    return solr_parameters
  end
end
```

## The better approach

In a larger application, it may be a good idea to move the custom search logic into a module that can be shared among multiple controllers. Here is a simple authorization filter:

*./app/controllers/catalog_controller.rb*
```ruby
require_dependency 'vendor/plugins/blacklight/app/controllers/catalog_controller.rb'
class CatalogController < ApplicationController 
  include MyApplication::SolrHelper::Authz
end
```

*./lib/my_application/solr_helper/authz.rb*
```ruby
module MyApplication::SolrHelper::Authz
  def solr_search_params(extra_controller_params)
    solr_params = super(extra_controller_params)
    solr_params.merge(authorization_params)
  end

  def authorization_params  
    if current_user
      return {:phrase_filters => {:user_id_i => current_user.id } } 
    else
      return {:phrase_filters => {:public_b => 1 } }
    end
  end
end
```

## Other examples

In addition to providing this behavior locally, some Blacklight plugins also extend the #solr_search_params:

* [[Blacklight Range Limit|https://github.com/projectblacklight/blacklight_range_limit/blob/master/lib/blacklight_range_limit/controller_override.rb]]


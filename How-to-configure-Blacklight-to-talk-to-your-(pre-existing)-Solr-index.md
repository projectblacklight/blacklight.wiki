This guide assumes you have an existing solr index, want to use Blacklight to create a user interface on top of it, and have installed Blacklight (see Quickstart?)

## solr.yml

Update `./config/solr.yml` in your local application to point at your solr server instance. 

```yaml
development:
  url: http://127.0.0.1:8983/solr
```

This URL should point to the base path to solr (leaving out request handlers, but including core names.)
(How to test?)

## SolrDocument changes

By default, Blacklight assumes the unique key field (in your solr index) is called `id`. You can change this by editing `app/models/solr_document.rb`:

```ruby
class SolrDocument
  include Blacklight::Solr::Document

  # self.unique_key = 'id'
  ...
end
```

If, for instance, your unique key field was 'uuid_s', this would read:

```ruby
class SolrDocument
  include Blacklight::Solr::Document

  # self.unique_key = 'uuid_s'
  ...
end
```

Also in SolrDocument is a set of "field semantics", which may be used in some basic metadata mapping:

```ruby
class SolrDocument
  ...

 field_semantics.merge!(    
                         :title => "title_display",
                         :author => "author_display",
                         :language => "language_facet",
                         :format => "format"
                         )
end
```

The values of the field semantics should point at your solr field that provides that information.

## CatalogController changes

`CatalogController` is where you make most of the necessary changes to configure the search experience, including setting facet, search, sort and display fields.

### Defaults

```ruby
require 'blacklight/catalog'

class CatalogController < ApplicationController  

  include Blacklight::Catalog

  configure_blacklight do |config|
    # See SolrHelper#solr_search_params
    config.default_solr_params = { 
      :qt => 'search',
      :rows => 10 
    }
  ...
end
```

`config.default_solr_params` creates a base set of query parameters to pass through to Solr on search-like views (that retrieve multiple records). These will be extended and possible overriden by the SolrHelper#solr_search_params filters.

In Blacklight `master`, `config.default_document_solr_params` is a set of query parameters for retrieving a single document. In the Blacklight example solrconfig.xml, there is a `document` requestHandler to retrieve a single document at a time, but with an existing Solr installation, adding a single document requestHandler may not be an option. Instead, you can modify the `config.default_document_solr_params` hash to configure the appropriate defaults:

```ruby
    # See SolrHelper#solr_doc_params
    config.default_document_solr_params = {
      :qt => 'document',
      ## These are hard-coded in the blacklight 'document' requestHandler
      # :fl => '*',
      # :rows => 1
      # :q => '{!raw f=id v=$id}' 
    }
```

Blacklight will add a query parameter called `id` (using the content from your document's `unique_key` field (configured above)). It can be referenced as a Solr local parameter (as above) in your queries.

### View configuration

The next set of fields are used by Blacklight to generate common UI elements or behaviors:

```ruby
    # solr field configuration for search results/index views
    config.index.show_link = 'title_display'
    config.index.record_display_type = 'format'

    # solr field configuration for document/show views
    config.show.html_title = 'title_display'
    config.show.heading = 'title_display'
    config.show.display_type = 'format'
```

In this case, when a title element is called for, Blacklight will pull content from the `title_display` solr field and will use the `format` field to render format-specific partials (covered elsewhere..)

### Field configuration

#### Facet, index and show views
Map solr fields into facets, index and show views:

```ruby
    config.add_facet_field 'format', :label => 'Format' 
    config.add_index_field 'author_display', :label => 'Author:' 
    config.add_show_field 'subtitle_vern_display', :label => 'Subtitle:' 
```

#### Search fields
You can configure the 'search' fields that are available to end users:

```ruby
    config.add_search_field('title') do |field|
      # solr_parameters hash are sent to Solr as ordinary url query params. 
      field.solr_parameters = { :'spellcheck.dictionary' => 'title' }

      # :solr_local_parameters will be sent using Solr LocalParams
      # syntax, as eg {! qf=$title_qf }. This is neccesary to use
      # Solr parameter de-referencing like $title_qf.
      # See: http://wiki.apache.org/solr/LocalParams
      field.solr_local_parameters = { 
        :qf => '$title_qf',
        :pf => '$title_pf'
      }
    end
```

The `field.solr_parameters` adds additional default field information for requests using the search field, and `field.solr_local_parameters` are passed as part of the query string.

#### Sort Fields
Finally, sort fields can also be configured and displayed to the end user:

```ruby
    config.add_sort_field 'author_sort asc, title_sort asc', :label => 'author'
```

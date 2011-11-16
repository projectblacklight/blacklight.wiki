## Discovery
### Search Features
Blacklight uses Solr as its "search engine". More information about Solr is available at the [[Solr web site|http://lucene.apache.org/solr/]]. The Blacklight configuration is mostly done in your local application's `CatalogController`, which Blacklight generates into your application for you.

* Search queries can be targeted at configurable fields (or sets of fields) to return precise search results. Advanced search capabilities are provided through the [[Advanced Search Add-On|https://github.com/projectblacklight/blacklight_advanced_search]] 
[[https://github.com/projectblacklight/projectblacklight.github.com/raw/master/images/search_fields.png|frame|alt=Search fields in action]]

```ruby
  config.add_search_field('author') do |field|
      field.solr_parameters = { :'spellcheck.dictionary' => 'author' }
      field.solr_local_parameters = { 
        :qf => '$author_qf',
        :pf => '$author_pf'
      }
    end
```


- Faceted search allows users to constrain searches by controlled vocabulary items
[[https://github.com/projectblacklight/projectblacklight.github.com/raw/master/images/search_facets.png|frame|alt=Search facets in action]]

```ruby
    config.add_facet_field 'pub_date', :label => 'Publication Year' 
    config.add_facet_field 'subject_topic_facet', :label => 'Topic', :limit => 20 
    config.add_facet_field 'language_facet', :label => 'Language', :limit => true  
```

* Blacklight provides basic spellcheck suggestions for poor search queries
[[https://github.com/projectblacklight/projectblacklight.github.com/raw/master/images/search_spellcheck.png|frame|alt=Spellchecking user queries]]

* Blacklight provides flexible mapping from user queries to solr parameters, which are easily overridable in local applications (see [[Extending or Modifying Blacklight Search Behavior]]).

```ruby
    # Each symbol identifies a _method_ that must be in
    # this class, taking two parameters (solr_parameters, user_parameters)
    # Can be changed in local apps or by plugins, eg:
    # CatalogController.include ModuleDefiningNewMethod
    # CatalogController.solr_search_params_logic << :new_method
    # CatalogController.solr_search_params_logic.delete(:we_dont_want)
    self.solr_search_params_logic = [:default_solr_parameters , :add_query_to_solr, :add_facet_fq_to_solr, :add_facetting_to_solr, :add_sorting_paging_to_solr ]
```

> Source: [[./lib/blacklight/solr_helper.rb|https://github.com/projectblacklight/blacklight/blob/master/lib/blacklight/solr_helper.rb#L70]]


### Other
- Stable URLs allow users to bookmark, share, and save search queries for later access
- Recent searches are saved in the Search History for quick access to previous queries
- Folder + Bookmarks allow users to collect and keep track of items as they browse
- Every Blacklight search provides RSS and [[Atom Responses]] of search results 
- Blacklight supports [[OpenSearch|http://www.opensearch.org/Home]], a collection of simple formats for the sharing of search results. The OpenSearch description document format can be used to describe a search engine so that it can be used by search client applications. The OpenSearch response elements can be used to extend existing syndication formats, such as RSS and Atom, with the extra metadata needed to return search results. (From OpenSearch Introduction)

## Access
### Export
- Cite
- Refworks
- Endnote
- Email
- SMS
- Librarian View

For compatible records, an [[OpenURL/Z39.88 COinS|http://www.zotero.org/support/dev/making_coins]] object is embedded in each document, which allows plugins like Zotero to easily extract data from the page. 

### Semantic Fields

### Document Extension Framework

The main use case for extensions is for transforming a Document to another
format. Either to another type of Ruby object, or to an exportable string in
a certain format. 

An Blacklight::Solr::Document extension is simply a ruby module which is mixed
in to individual Document instances.  The intended use case is for documents
containing some particular format of source material, such as Marc. An
extension can be registered with your document class, along with a block
containing custom logic for which documents to apply the extension to.

```ruby
    SolrDocument.use_extension(MyExtension) {|document| my_logic_on_document(document}
```

MyExtension will be mixed-in (using ruby 'extend') only to those documents
where the block results in true.

Underlying metadata formats, or other alternative document views, are linked to from the HTML page <head>. 

### Data Formats
MaRC

## Testing


Additional features are available through [[Blacklight Add-ons]].

## Discovery
### Search Features
Blacklight uses Solr as its "search engine". More information about Solr is available at the [[Solr web site|http://lucene.apache.org/solr/]]

- Search queries can be targeted at configurable fields (or sets of fields) to return precise search results. Advanced search capabilities are provided through the [[Advanced Search Add-On|https://github.com/projectblacklight/blacklight_advanced_search]] 
- Faceted search allows users to constrain searches by controlled vocabulary items
- Blacklight provides basic spellcheck suggestions for poor search queries

### Other
- Stable URLs allow users to bookmark, share, and save search queries for later access
- Recent searches are saved in the Search History for quick access to previous queries
- Folder + Bookmarks allow users to collect and keep track of items as they browse
- Every Blacklight search provides RSS and [[Atom Responses]] of search results 
- Blacklight supports [[OpenSearch|http://www.opensearch.org/Home]], a collection of simple formats for the sharing of search results. The OpenSearch description document format can be used to describe a search engine so that it can be used by search client applications. The OpenSearch response elements can be used to extend existing syndication formats, such as RSS and Atom, with the extra metadata needed to return search results. (From OpenSearch Introduction)

## Access
### Export
- Cite
- Refwords
- Endnote
- Email
- SMS
- Librarian View

For compatible records, an [[OpenURL/Z39.88 COinS|http://www.zotero.org/support/dev/making_coins]] object is embedded in each document, which allows plugins like Zotero to easily extract data from the page. 

### Semantic Fields

### Document Extension Framework


Underlying metadata formats, or other alternative document views, are linked to from the HTML page <head>. In addition, Blacklight provides an [[unAPI|http://unapi.info]] endpoint, a tiny HTTP API for the few basic operations necessary to copy discrete, identified content from any kind of web application.


### Data Formats
MaRC

## Testing


Additional features are available through [[Blacklight Add-ons]].
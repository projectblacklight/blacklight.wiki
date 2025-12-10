## Stable Add-ons

A few add-ons are are more or less 'officially supported', and all Blacklight developers have commit rights on them. (although some may not have received attention in a while if developers have been busy. Feel free to ask on the list for current status):

* [Advanced search](https://github.com/projectblacklight/blacklight_advanced_search) (similar functionality is available in core Blacklight since version 8.x)
* [Range limit](https://github.com/projectblacklight/blacklight_range_limit) (can work with years as integers)
* [Blacklight Gallery](https://github.com/projectblacklight/blacklight-gallery)
* [Spotlight](https://github.com/sul-dlss/spotlight) Curated digital collections
* [GeoBlacklight](https://github.com/geoblacklight/geoblacklight) Discovery and access for geospatial data
* [ArcLight](https://github.com/projectblacklight/arclight/) Discovery for archival materials
* [Blacklight Maps](https://github.com/projectblacklight/blacklight-maps) (currently working in Blacklight 7.x, plans to upgrade in 2026)
* [Blacklight Heatmaps](https://github.com/sul-dlss/blacklight_heatmaps)
* [blacklight-oembed](https://github.com/sul-dlss/blacklight-oembed) Embedding oEmbed resources in search results
* [Blacklight Hierarchy](https://github.com/sul-dlss/blacklight-hierarchy) Hierarchical facets for Blacklight
* [blacklight-dynamic-sitemap](https://github.com/sul-dlss/blacklight_dynamic_sitemap) Fast, automatic generation of sitemaps for your Blacklight application
* [blacklight-iiif-search](https://github.com/boston-library/blacklight_iiif_search) provides IIIF Content Search functionality for [Blacklight](https://github.com/projectblacklight/blacklight)-based applications

## In development
* [blacklight rtl](https://github.com/mottiok/blacklight_rtl)

## Unstable, Experimental, or Unsupported

* [[Blacklight Sitemap Generator|https://github.com/jronallo/blacklight-sitemap]]: Rake task for generating sitemaps.
* [[Blacklight OAI provider|https://github.com/cbeer/blacklight_oai_provider]]: Adds an [[OAI-PMH|http://www.openarchives.org/pmh/]] provider using the [[oai|http://rubygems.org/gems/oai]] gem for harvesting records within Blacklight.
* [[Blacklight unAPI|https://github.com/cbeer/blacklight_unapi]]: Adds an [[unAPI|http://unapi.info]] endpoint for records within Blacklight.
* [[Blacklight User Generated Content|https://github.com/cbeer/blacklight_user_generated_content]]: Adds user generated content to SolrDocument objects using acts_as_commentable, acts_as_taggable and acts_as_rateable directly against a SolrDocument object. 
* [[Blacklight oEmbed|https://github.com/cbeer/blacklight_oembed]]: [[oEmbed|http://oembed.com]] endpoint that provides framework for allowing third-party sites (Wordpress, Facebook, etc) to embed content given a URL. 
* [[Blacklight Google Analytics|https://github.com/jronallo/blacklight_google_analytics]]: Quick start for setting up Google Analytics for a Blacklight site, including Event Tracking of Blacklight-specific page elements like facets.
* [Blacklight Vue](https://github.com/projectblacklight/blacklight-vue)
* [CQL search](https://github.com/projectblacklight/blacklight_cql)

## Custom functionality in Blacklight applications

- Autocomplete/Suggester functionality (in [Earthworks](https://earthworks.stanford.edu): [commit](https://github.com/sul-dlss/earthworks/pull/241)) **Note:** _This functionality is being merged into blacklight core.  It was merged in projectblacklight/blacklight#1288 and will be available in blacklight 6._

![autocomplete](https://cloud.githubusercontent.com/assets/111218/10949829/e8a8492c-8302-11e5-91ac-b91924be8e8c.png)

- Bookplates (in [Searchworks](https://searchworks.stanford.edu): [commits](https://github.com/sul-dlss/SearchWorks/pull/1074))

![bookplate-search](https://cloud.githubusercontent.com/assets/96776/10806400/3783a9cc-7d92-11e5-9212-6386520e7814.png)

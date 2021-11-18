# Upgrade Notes for Blacklight 7 to 8

Blacklight 8 includes some backwards-incompatible changes. Follow this guide to upgrade a Blacklight 7 application to Blacklight 8.

1. Ensure your local application has a passing test suite. If needed, add automated tests for any important functionality, to make it obvious when something is broken.

2. Upgrade to the latest 7.x release so you can see any recent deprecation warnings.

2. Take note of any deprecation warnings originating from Blacklight in the logs and make the suggested changes.


## Plugins tested against Blacklight 8

### Tested and known to work
1. [blacklight-hierarchy](https://github.com/sul-dlss/blacklight-hierarchy)
1. [blacklight_oai_provider](https://github.com/projectblacklight/blacklight_oai_provider)

### Tested and in need of upgrade

### Not yet tested

-----------

## NOTES

1. `@document_list` is no longer provided by Blacklight, because `Blacklight::SearchService#search_results` now returns a single value rather than a tuple: https://github.com/projectblacklight/blacklight/blob/2430033de0f8c54ef7407e28228b3702f1fd3e0a/app/services/blacklight/search_service.rb#L24 This instance variable was previously a `ActiveSupport::Deprecation::DeprecatedObjectProxy`
1. `Blacklight::SearchService#fetch` now returns a single value rather than two values.
1. Remove `component: true` configuration from `add_facet_field` in `CatalogController`
1. If you previously used a partials configuration in `CatalogController` like this: ```config.show.partials = %w[show_header full_view_links show_thumbnail show datastreams events cocina history contents techmd]``` and some of the partials were provided by Blacklight, this may no longer work as the partials have been replaced by the `DocumentComponent` (https://github.com/projectblacklight/blacklight/blob/main/app/components/blacklight/document_component.rb)  You can replace the `DocumentComponent` by setting `config.show.document_component = MyDocumentComponent`
1. `app/views/catalog/_constraints_element.html.erb` is no longer present. Overriding it has no effect.
1. Explicitly pass the documents to the render_document_index method: 
  * Deprecation warning: https://github.com/projectblacklight/blacklight/pull/2530/files

**Accumulate backwards breaking changes here so they can be turned into upgrade path steps in the document above**

By default, Blacklight will handle creating the Solr requests to handle the different configuration options below. For performance or other reasons, this behavior can be disabled by removing or commenting out: 

```ruby
config.add_facet_fields_to_solr_request!
```

Note: When disabled, you are responsible for ensuring Solr returns the necessary values to drive the Blacklight interface.

## Basic Configuration

* partial

* label

* collapse

* show

* helper_metod

## Single-value facets

* single

## Tag/Ex Facets

More advanced uses of tag/ex can be done using the `tag` and `ex` configuration.

* tag
* ex

## Query Facets

* query

## Pivot Facets

* pivot

## Date Facets

* date

## Range Facets

blacklight_range_limit
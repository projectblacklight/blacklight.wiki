Blacklight comes out-of the box with an "[Advanced Search](https://demo.projectblacklight.org/catalog/advanced)" form. 

![image](https://user-images.githubusercontent.com/4390340/233168739-5b49d696-30d3-4c9b-a393-c33171a2c23c.png)

This feature allows you to construct more complex queries by combining conditions in multiple fields, and also to apply multiple facet values (that OR rather than AND).

## Configuration

### Linking to the form

By default, Blacklight does not show a link to the advanced search form.  If you'd like to display it, add the following to your catalog controller:

```
config.advanced_search.enabled = true
```

### Clause params

The advanced search form relies on [Solr's JSON Query DSL](https://solr.apache.org/guide/8_4/json-query-dsl.html).  In order to use these types of queries, you have to configure the relevant fields to include a `clause_params` in your catalog controller.  For example:

```
config.add_search_field('title') do |field|
      field.solr_parameters = {
        'spellcheck.dictionary': 'title',
        qf: '${title_qf}',
        pf: '${title_pf}'
      }
      field.clause_params = {
        edismax: field.solr_parameters.dup # use the same title fields for advanced title search as for regular title search
      }
end
```

Note: Solr's JSON Query DSL, which advanced search uses, didn't work when the request handler's `defType` was `edismax` (or anything other than `lucene`). This was fixed in Solr 9.4 ([SOLR-16916](https://issues.apache.org/jira/browse/SOLR-16916)), with a follow-up fix in Solr 9.4.1 ([SOLR-17057](https://issues.apache.org/jira/browse/SOLR-17057)), so no workaround is needed on Solr 9.4.1 or later. On older versions (see the solr-user discussions from [June 2023](https://lists.apache.org/thread/9j9k0lxk819tf0wh4g629mt13vhq9fsq) and [July 2023](https://lists.apache.org/thread/3t25858oh6wcf74j868nk8l9801v21q4)):

* Solr 7 and 8: set your `luceneMatchVersion` to 7.1.0 or lower.
* Solr 9.0 to 9.4.0: upgrade Solr, or send advanced search requests to a separate request handler that leaves `defType` at its default (`lucene`).

## Comparison to blacklight_advanced_search

The [blacklight_advanced_search plugin](https://github.com/projectblacklight/blacklight_advanced_search) provides even more capability for composing complex queries.
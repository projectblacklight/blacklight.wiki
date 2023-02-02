
Blacklight 8 includes some backwards-incompatible changes. Follow this guide to upgrade a Blacklight 7 application to Blacklight 8.

1. Ensure your local application has a passing test suite. If needed, add automated tests for any important functionality, to make it obvious when something is broken.

2. Upgrade to the latest 7.x release so you can see any recent deprecation warnings.

2. Take note of any deprecation warnings originating from Blacklight in the logs and make the suggested changes.

1. Upgrade to Blacklight 8 and follow the Upgrade Notes below.

## Plugin status against Blacklight 8

**To test a plugin and validate it** Run the plugin with the latest version of blacklight/main.

### Tested and known to work
TODO: Add to this list the release of gem compatible with BL8
1. [blacklight-hierarchy](https://github.com/sul-dlss/blacklight-hierarchy)
1. [blacklight_oai_provider](https://github.com/projectblacklight/blacklight_oai_provider)
1. [arclight](https://github.com/projectblacklight/arclight/) - but still needs a release

### Tested and in need of upgrade
1. [blacklight_range_limit](https://github.com/projectblacklight/blacklight_range_limit) - the javascript for the histogram does not work, needs attention. Note that Bootstrap slider claims to only work with bootstrap 4, although it seems to work with Bootstrap 5.
1. [blacklight-gallery](https://github.com/projectblacklight/blacklight-gallery) - needs a release, otherwise functions pretty well but currently only serves javascript via sprockets.

### Testing in progress
1. [blacklight_advanced_search](https://github.com/projectblacklight/blacklight_advanced_search) - no big errors are filling the screen
1. [spotlight](https://github.com/projectblacklight/spotlight) - there's an open PR
1. [blacklight_marc](https://github.com/projectblacklight/blacklight_marc) - there's an open PR

### Not yet tested
1. [geoblacklight](https://github.com/geoblacklight/geoblacklight)

-----------

## Upgrade Notes

1. `@document_list` is no longer provided by Blacklight, because `Blacklight::SearchService#search_results` now returns a single value rather than a tuple: https://github.com/projectblacklight/blacklight/blob/2430033de0f8c54ef7407e28228b3702f1fd3e0a/app/services/blacklight/search_service.rb#L24 This instance variable was previously a `ActiveSupport::Deprecation::DeprecatedObjectProxy`. For the documents use `response.documents`.
1. `Blacklight::SearchService#fetch` now returns just the document/s, rather than the solr response and the document/s.
1. Remove `component: true` configuration from `add_facet_field` in `CatalogController`
1. Remove `//= require blacklight/blacklight` from your sprockets javascript manifest (`app/assets/javascripts/application.js`). It is now included by the [base layout](https://github.com/projectblacklight/blacklight/blob/b6f0024fce804f34f00082e86353b12b9eaa16f3/app/views/layouts/blacklight/base.html.erb#L24).
1. If you previously used a partials configuration in `CatalogController` like this: ```config.show.partials = [:index_header, :thumbnail, :index]``` and some of the partials were provided by Blacklight, this may no longer work as the partials have been replaced by the `DocumentComponent` (https://github.com/projectblacklight/blacklight/blob/main/app/components/blacklight/document_component.rb)  You can replace the `DocumentComponent` by setting `config.show.document_component = MyDocumentComponent`. You could also copy the partials from the release-7.x branch into your local application.
1. If you override `app/views/catalog/_show_main_content.html.erb`, please note that it has changed significantly.  Notably, it now renders the `DocumentComponent` and no longer calls `render_document_partials`
1. If you override `app/views/catalog/facet.html.erb`, please note that it has changed significantly.  Notably, it now renders the `Blacklight::FacetComponent` and no longer calls `render_facet_limit`
1. `app/views/catalog/_constraints_element.html.erb` is no longer present. Overriding it has no effect.
1. Explicitly pass the documents to the render_document_index method. See https://github.com/projectblacklight/blacklight/pull/2530/files for an example.
1. Add `config.bootstrap_version = 4` to `app/controllers/catalog_controller.rb` in the `configure_blacklight do |config|` block to ensure the close button works for flash messages with Bootstrap 4

**Accumulate backwards breaking changes here so they can be turned into upgrade path steps in the document above**


## Scenarios

### Adding elements to "constraints" 
* "constraints" is what Blacklight calls the area above search results that tells you all the queries/limits/filters at play in your search, and lets you remove them individually. Sometimes called a kind of "breadcrumbs". 
* Plugins often want to add elements to this "constraints" area. 
  * They have traditionally done this by over-riding helper methods either `render_constraints` or `render_constraints_filters` to call `super` and concatenate their own additional content. 
  * Multiple different plugins can and have done this simultaneously without stepping on each others toes, each adding something to `super`. 
  * **This will no longer work in Blacklight 8**, those methods are not available for over-riding. 
  * Additionally, when a plugin wants to supply it's own "constraint", it has often traditionaly called the `render_constraint_element` helper method, to say "render this constraint in whatever the application style is, even if it's been customized". That method is also no longer available. 
* Examples:
  * [blacklight_range_limit](https://github.com/projectblacklight/blacklight_range_limit/blob/8738c83edda0e339ea1e69ec8df69396e85ee041/lib/blacklight_range_limit/view_helper_override.rb#L31-L41)
  * [geoblacklight](https://github.com/geoblacklight/geoblacklight/blob/3e56551bfa7c98efd70ff62d5ba0f8aa729b1cec/lib/geoblacklight/view_helper_override.rb#L28-L39)
  * [blacklight_maps](https://github.com/projectblacklight/blacklight-maps/blob/f72df933b623f6b887616c5571308e82fb1dc053/lib/blacklight/maps/render_constraints_override.rb#L26-L33)
* Upgrade Path:
  * In BL 8 all the constraints are rendered by app/view/catalog/_constraints.html.erb That renders the following components:
    * `Blacklight::ConstraintsComponent` this used to be `render_constraints`
    * `Blacklight::ConstraintLayoutComponent` this used to be `render_constraints_element`
    * We could override the view partial to render a new subclass of `Blacklight::ConstraintsComponent`
      * **Q:** How? I think it requires overriding a chain "up to the top" at present
  * Another possibility is to move the `ConstraintsComponent` class to a configuration variable and have the partial use that variable.
     * I am intrigued by this. But there's still a challenge when multiple different plug-ins all want to add elements to constraints -- which is our actually existing use-case. How do they avoid fighting for control over this component, stepping on each other's toes?  `blacklight_range_limit`, `geoblacklight`, and `blacklight_maps` _all_ want to add an element to constraints. 

### Change the way the "query" constraint is rendered
* Unlike "adding element to constraints" above, only one thing at a time can do this, there's only one "query" constraint. But plugins have 
sometimes done this, and so have local apps. 
* By over-riding the `render_constraints_query` helper method -- this is no longer available. 
* Examples:
  * [blacklight_advanced_search](https://github.com/projectblacklight/blacklight_advanced_search/blob/master/lib/blacklight_advanced_search/render_constraints_override.rb#L15-L38)
* Upgrade Path:
  * In BL 8 the constraints query is rendered by the query_constraint_component argument (default `Blacklight::ConstraintLayoutComponent`), which is passed into the Blacklight::Constrains component: https://github.com/projectblacklight/blacklight/blob/fd33c74a378d164a571174fa0054c25b70ef09d1/app/components/blacklight/constraints_component.rb#L11 ; To customize, provide a different component.
     * **Q**: The challenge for me is "how". I think it may require over-riding a chain of parent components which we aren't actually interested in customizing, to get to the point where a different component can be provided here. 


### Render Constraints in a new page in plugin or app
* A plugin or app may want to render search constraints on it's _own new_ page. 
* Previously, it could _call_ the helper method `render_constraints` to render the constraints _including_ any customizations added by plugins or local app, as above. 
* This is no longer available as a method. 
* Examples:
  * [spotlight](https://github.com/projectblacklight/spotlight/blob/7debb58fbb2f6db91bceb8f403a784eacef10c53/app/views/spotlight/searches/_form.html.erb#L51)
* Upgrade Path:
  * In BL 8. Render `Blacklight::ConstraintsComponent`.  
    * **Q**: The challenge for me is how this interacts with above scenarios -- right now, a plugin wants to render search constraints 'however it may have been customized by the app and it's plugins', and can do so by calling the helper method (which may have been customized with overrides).  But in the new scenario, if a plugin renders `Blacklight::ConstraintsComponent` -- this does not get customizations made by above suggestions to "provide a different component" for `Blacklight::ConstraintsComponent`

### Proposal for above scenarios

After trying to wrap my head around the scenarios for a while, and let it role around in there... what if we provide some additional configuration variables, specifically targeted at these constraints-customizing use-cases?  [I think this essentially a means of what they call "dependency inversion", via the blacklight configuration object]. 

There is a little step into the precedent of providing component classes in Blacklight configuration already exists in the BL 8 codebase. 

For instance, a `document_component` configuration value (with default) is set [here](https://github.com/projectblacklight/blacklight/blob/main/lib/blacklight/configuration.rb#L75) and [here](https://github.com/projectblacklight/blacklight/blob/main/lib/blacklight/configuration.rb#L93), and then referenced [here](https://github.com/projectblacklight/blacklight/blob/main/app/views/catalog/_document.html.erb#L3) and [here](https://github.com/projectblacklight/blacklight/blob/main/app/views/catalog/_show_main_content.html.erb#L6). 

This way, an application (or possibly plugin) can set a `document_component` to a new component,  via configuration, and have this new component be used by Blacklight... without the need to try to customize every single place that renders a "document_component" (which may require customizing the things that render the things that render a "document_component", etc).  

If we keep going with the idea of components in configuration to allow the specific use cases identified to be achieved in a precisely targetted way, we might have:

* config.query_constraint_component = `Blacklight::ConstraintLayoutComponent`: Can be set to customize the query constraint as blacklight_advanced_search and some local applications do

* config.additional_constraints_components = `[]`: A default empty array, that you can add 0 or more component classes to, to add _additional_ constraints. This way multiple different plugins can add something to this array, and have their thing rendered on the end of constraints area, without having to fight for control of the `ConstraintsComponent` or interfere with each other. 

* Now a plugin that wants to render constraints *can* just render `Blacklight::ConstraintsComponents`, and still get all the customizations

* But how do all these things actually render the little boxes? Before they could call the `render_constraint_element` helper, to render a constraint element in a standard way -- that if a local app wanted to change that standard way by overriding that helper, the plugins would use the new changed standard way. Now... they can render the new `Blacklight::ConstraintLayoutComponent`, but there's no way for an app to change what that does.  Do we need a `config.constraint_element_component` too, or is that getting too crazy?

This plan does have some complexity downsides. And I guess the exact initialization arguments of each of these configurable components would have to become part of Blacklight API. As I guess is already the case for the `document_component` configuration. 

But this is the only reasonable way I've been able to come up with to support these use cases no worse than previous Blacklight.  It is eg a very popular use case for plugins to want to add an element to the "constraints" area, and you might have multiple plugins all wanting to add their own element. 



Blacklight 9 includes some backwards-incompatible changes. Follow this guide to upgrade a Blacklight 8 application to Blacklight 9.

1. Ensure your local application has a passing test suite. If needed, add automated tests for any important functionality, to make it obvious when something is broken.

2. Upgrade to the latest 8.x release so you can see any recent deprecation warnings.

2. Take note of any deprecation warnings originating from Blacklight in the logs and make the suggested changes.

1. Upgrade to Blacklight 9 and follow the Upgrade Notes below.

## Plugin status against Blacklight 9

**To test a plugin and validate it** Run the plugin with the latest version of blacklight/main.

### Tested and known to work
1. [blacklight-hierarchy](https://github.com/sul-dlss/blacklight-hierarchy)
1. [blacklight_range_limit](https://github.com/projectblacklight/blacklight_range_limit) - Tested and working in blacklight 9.x pre-releases as of blacklight_range_limit 9.0
1. [blacklight_dynamic_sitemap](https://github.com/sul-dlss/blacklight_dynamic_sitemap)
1. [blacklight-gallery](https://github.com/projectblacklight/blacklight-gallery)
1. [arclight](https://github.com/projectblacklight/arclight/) https://github.com/projectblacklight/arclight/pull/1596 (needs a release cut)

### Tested and in need of upgrade
1. [spotlight](https://github.com/projectblacklight/spotlight) Due to: https://github.com/projectblacklight/spotlight/pull/3429

### Testing in progress

1. [blacklight_marc](https://github.com/projectblacklight/blacklight_marc)

### Not yet tested

1. [blacklight_oai_provider](https://github.com/projectblacklight/blacklight_oai_provider)
1. [blacklight_iiif_search](https://github.com/boston-library/blacklight_iiif_search)
1. [blacklight_advanced_search](https://github.com/projectblacklight/blacklight_advanced_search) - release needed
1. [geoblacklight](https://github.com/geoblacklight/geoblacklight) - a number of UI issues, in progress PR open


-----------

## Upgrade Notes

1. The `shared/header_navbar` partial no longer exists.  If you used this in your application, then `render blacklight_config.header_component.new(blacklight_config: blacklight_config)` instead.

1. The `catalog/constraints` partial no longer exists.  If you call this in your application, instead `render blacklight_config.view_config(document_index_view_type).constraints_component.new(search_state: search_state)`

1. If you use importmap-rails to access Blacklight Javascript files, change the line `import 'blacklight'` to `import 'blacklight-frontend'`. (probably in an `application.js` file)

1. If you used to use `import 'blacklight-frontend/app/assets/javascripts/blacklight/blacklight'`, it should now be switched to `import 'blacklight-frontend'`

1. For SCSS, if you used to `@import 'blacklight-frontend/app/assets/stylesheets/blacklight/blacklight';`, it should now be switched to `@import 'blacklight-frontend/stylesheets/blacklight';`.

1. `Blacklight::Document::Email` and `Blacklight::Document::Sms` have been removed. You may need to modify your `app/models/solr_document.rb` to remove the `use_extension` for these.

1. `Blacklight::ConstraintComponent` now accepts a `Blacklight::ClausePresenter`, rather than a `Blacklight::FacetItemPresenter`

1. `Blacklight::DocumentComponent`'s initializer no longer accepts a presenter parameter.  Instead, pass a `Blacklight::DocumentPresenter` to the document parameter.

1. `Blacklight::DocumentTitleComponent`'s initializer no longer accepts a document parameter.  Instead, pass a `Blacklight::DocumentPresenter` to the presenter parameter.

1. **Bootstrap 5** is now _required_. BL8 supported BS4 & BS5, but Bootstrap 4 reached EOL in Jan 2023. If you are upgrading from a Bootstrap 4 app, please consult [Bootstrap's Migrating to v5 docs](https://getbootstrap.com/docs/5.3/migration/#v500). Pay extra attention to all the changes there tagged as `breaking` (there are many).

1. **Customizing CSS**. Following [Bootstrap's CSS evolution](https://getbootstrap.com/docs/5.3/customize/css-variables/), a Blacklight 9 application's styles can be customized without requiring Sass compilation. Previous BL8 Sass variables like `$logo-width` have now been moved to native CSS custom properties (variables) like `var(--bl-logo-width)`. See Blacklight's compiled [blacklight.css](https://github.com/projectblacklight/blacklight/blob/main/app/assets/builds/blacklight.css) file and Bootstrap's compiled [bootstrap.css](https://github.com/twbs/bootstrap/blob/main/dist/css/bootstrap.css) file to see available variables. Note that Bootstrap variables are prefixed with `bs-*` and Blacklight variables have `bl-*`. 
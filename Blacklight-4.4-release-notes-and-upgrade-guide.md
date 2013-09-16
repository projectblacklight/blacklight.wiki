## Release Notes
### 4.4.0


Features
- [#598](https://github.com/projectblacklight/blacklight/issues/598) Show thumbnails (if available) for documents in search results
- [#594](https://github.com/projectblacklight/blacklight/issues/594) Provide Blacklight configuration support for linking field values to facets
- [#589](https://github.com/projectblacklight/blacklight/issues/589) Javascript should init on ready or page:load for turbolinks
- [#588](https://github.com/projectblacklight/blacklight/issues/588) Blacklight JSON API for search and show
- [#577](https://github.com/projectblacklight/blacklight/issues/477) Solr field collapsing support

Bug Fixes
- [#640](https://github.com/projectblacklight/blacklight/issues/640) solr_helper.solr_param_quote now allows digits in un-escaped arg
- [#590](https://github.com/projectblacklight/blacklight/issues/590) Bookmark cucumber test passing despite not working
- [#587](https://github.com/projectblacklight/blacklight/issues/587) ampersands in the context object are being double escaped which is causing Zotero
- [#534](https://github.com/projectblacklight/blacklight/issues/534) Blacklight::CatalogHelperBehavior#paginate_params values of first_page? and last_page? incorrectly set?
- [#525](https://github.com/projectblacklight/blacklight/issues/525) Changes to correct bug translation in bookmark form when javascript replacement
- [#585](https://github.com/projectblacklight/blacklight/issues/585) adding keyboard accessibility to the facet expanders
- [#563](https://github.com/projectblacklight/blacklight/issues/563) Login page should have focus in the email field, not the search field.

Other Improvements
- [#600](https://github.com/projectblacklight/blacklight/issues/600) Decomposing blacklight generator
- [#599](https://github.com/projectblacklight/blacklight/issues/599) Improving speed of blacklight generator
- [#597](https://github.com/projectblacklight/blacklight/issues/597) Rewrite document_counter logic in header
- [#596](https://github.com/projectblacklight/blacklight/issues/596) Don't generate devise views by default
- [#595](https://github.com/projectblacklight/blacklight/issues/595) move kaminari pagination helpers into Blacklight::SolrResponse, so kaminari can work with our response objects natively.
- [#591](https://github.com/projectblacklight/blacklight/issues/591) Remove cucumber. All features have been ported to rspec feature tests.
- [#584](https://github.com/projectblacklight/blacklight/issues/584) Move onload_text out of layouts/blacklight.html.erb
- [#515](https://github.com/projectblacklight/blacklight/issues/515) Run bundle install after generating bootstrap-sass into the Gemfile
- Update lightbox_dialog.js - Adding an event for DOM change when modal is already shown

[[Changes|https://github.com/projectblacklight/blacklight/compare/v4.3.0...v4.4.0]]

## Upgrade Guide
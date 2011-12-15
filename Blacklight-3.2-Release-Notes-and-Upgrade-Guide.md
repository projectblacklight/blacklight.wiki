## Overview

Blacklight 3.2 introduces a number of new features to Blacklight, including the Rails asset pipeline, a configuration refactor, and support for Solr 3.x by default.

### Upgrading to Rails 3.1

If you are still using Rails 3.0, you should first update your project to work with Rails 3.1. Start by fixing any Rails 3.0 deprecation warnings (as those features may no longer exist or fail silently in Rails 3.1). There are some good resources to help you with the upgrade (e.g. [[http://railscasts.com/episodes/282-upgrading-to-rails-3-1?view=asciicast]]). 

### Assets
Blacklight 3.2 uses the Rails 3.1 asset pipeline for all assets, stylesheets and javascript. The CSS has been refactored and now uses SCSS to enable easy changing of some common parameters/colors. In addition, it no longer uses YUI-grids CSS framework. (Instead it uses Susy grid css framework).

What does this mean for you?

* Small (hopefully) upgrade costs.

* Use of the asset pipeline to compress and streamline all css files into one.

* Easier theming of blacklight.

After having upgraded to BL 3.2 (and Rails 3.1), the first thing you should do is upgrade to use the asset pipeline. The Blacklight gem's standard behavior for including CSS and Javascript in your app **requires the asset pipeline**. (Of course, if you don't  use the CSS or Javascript distributed with Blacklight, or want to roll your own custom way to include it, you could choose to continue without using the asset pipeline) 

Run the Blacklight generator to upgrade from Blacklight 3.1 to 3.2:
```
$ rails g blacklight
```

This should update the `application.css` and `application.js` files with references to the new Blacklight assets. You will still need to move or update your local assets and customizations. 

**Note**

* Now, if you have  you will need to change your layout to use the new ids, look at: https://github.com/projectblacklight/blacklight/blob/master/app/views/layouts/blacklight.html.erb for reference on the new tags (#page, #bd, #hd, #footer, #main, #main_container, #sidebar). The old yui tags have no meaning in the new css.

* This also means that any local CSS that overrides Blacklight's CSS, if your uses the old yui-grids id's in your CSS selectors, you probably want to change them to use the new id's. (#doc, #doc2, etc,, as well as any .yui-*)

### Per-controller configuration

In previous versions of Blacklight, configuring Blacklight was done using a global configuration hash (created in `config/initializers/blacklight_config.rb`).   Blacklight 3.2 
Blacklight 3.2 deprecates the global Blacklight.config configuration in  and replaces it with a DSL-style configuration on your controller. The new style should maintain most of the old semantics, but with additional clarity. The new configuration is based on OpenStruct, which allows you to have arbitrary configuration keys. 

The configuration is accessible in a number of ways:

Outside the controller context:
```
CatalogController.blacklight_config
```

A helper method is also provided for accessing the configuration from a helper, view, or within the controller:
```
blacklight_config
```

There are also helper methods for common configuration operations.
blacklight_config.add_index_field
blacklight_config.default_search_field
blacklight_config.default_sort_field


An example of the new style configuration is available at 
[[https://github.com/projectblacklight/blacklight/blob/master/lib/generators/blacklight/templates/catalog_controller.rb]]

### Facet refactor

### Solr 3.5

### SolrMarc

### Jettywrapper

### RSolr-ext


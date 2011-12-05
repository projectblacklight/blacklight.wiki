## Overview
BL 3.2, uses the asset pipeline for all assets. The CSS has been refactored, and now uses SCSS to enable easy changing of some common parameters/colors. In addition, it no longer uses YUI-grids CSS framework. (Instead it uses Susie grid css framework (sp?))

What does this mean for you?

* Small (hopefully) upgrade costs.

* Use of the asset pipeline to compress and streamline all css files into one.

* Easier theming of blacklight.

### Upgrading path

After having upgraded to BL 3.2 (and Rails 3.1), the first thing you should do is upgrade to use the asset pipeline. The Blacklight gem's standard behavior for including CSS and Javascript in your app **requires the asset pipeline**. (If you don't want to use BL CSS or JS at all, or want to roll your own custom way to include it, you could get away without the asset pipeline, but in general you probably want it for easiest BL use). 

More information about the asset pipeline can be found: http://guides.rubyonrails.org/asset_pipeline.html (section 9 deals specifically with upgrading.)

After you have created your application.cs and application.js, do not include any references to Blacklight in the files (as the word 'blacklight') will cause the generator to assume that you are already setup. Run rails g blacklight, and it will update the application.cs and application.js files with the relevant files.

Note that you do not need anymore: any image files from blacklight, jquery-ui, any javascripts from blacklight, any stylesheets from blacklight. You will still need all your local customizations. 

**Note**

* Now, you will need to change your layout to use the new ids, look at: https://github.com/projectblacklight/blacklight/blob/master/app/views/layouts/blacklight.html.erb for reference on the new tags (#page, #bd, #hd, #footer, #main, #main_container, #sidebar). The old yui tags have no meaning in the new css.

* This also means that any custom local CSS you had over-riding BL CSS, if your uses the old yui-grids id's in your CSS selectors, you probably want to change them to use the new id's. (#doc, #doc2, etc,, as well as any .yui-*)

Please add or suggest on the IRC channel/email list any feedback or missing steps.

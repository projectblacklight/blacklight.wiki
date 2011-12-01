## Overview
BL 3.3, uses the asset pipeline for all assets. The CSS has been refactored, and now uses SCSS to enable easy changing of some common parameters/colors. In addition, it no longer uses YUI as well.

What does this mean for you?
* Small (hopefully) upgrade costs.
* Use of the asset pipeline to compress and streamline all css files into one.
* Easier theming of blacklight.

### Upgrading path

After having upgraded to BL 3.3 (and Rails 3.1), the first thing you should do is upgrade to use the asset pipeline.

More information about the asset pipeline can be found: http://guides.rubyonrails.org/asset_pipeline.html (section 9 deals specifically with upgrading.)

After you have created your application.cs and application.js, do not include any references to Blacklight in the files (as the word 'blacklight') will cause the generator to assume that you are already setup. Run rails g blacklight, and it will update the application.cs and application.js files with the relevant files.

Note that you do not need anymore: any image files from blacklight, jquery-ui, any javascripts from blacklight, any stylesheets from blacklight. You will still need all your local customizations. 

Now, you will need to change your layout to use the new ids, look at: https://github.com/projectblacklight/blacklight/blob/master/app/views/layouts/blacklight.html.erb
for reference on the new tags (#page, #bd, #hd, #footer, #main, #main_container, #sidebar). The old yui tags have no meaning in the new css.

Please add or suggest on the IRC channel/email list any feedback or missing steps.

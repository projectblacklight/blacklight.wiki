Issues: https://github.com/projectblacklight/blacklight/issues?milestone=2&state=open

## Upgrade notes:

### Compass/susy upgrade

[Compass](https://github.com/chriseppstein/compass) (our CSS framework) and [Susy](http://susy.oddbird.net/) have been updated to a new major release. This will necessitate some changes in installations already running BL 3.2.

New installations should just use the generator as normal.

Existing installations should do the following:

In your gemfile, in `group :assets`, remove any reference to the compass gem, and add:
    gem 'sass-rails', '~> 3.2.0'
    gem 'compass-rails', '~> 1.0.0'
    gem 'compass-susy-plugin', '~> 0.9.0'

You can remove 'config/initializers/sass.rb'

You should add, if you have not already: 'config/compass.rb'
    require 'susy'
    project_type = :rails

If you have made any references to `@import "blacklight/grids/susy_framework"` in your css (to get access to the grid mixins), you should change those to `@import "susy"` 



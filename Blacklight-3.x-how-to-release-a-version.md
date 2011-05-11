Note:  You must be an owner to publish a new version of the Gem.   An existing owner can add you.

1. Update the version in the file /lib/blacklight/version.rb

      >      module Blacklight
      >           VERSION = "3.0pre3"
      >      end

2. Build the gem.  The command will create a blacklight-3.0pre3.gem in the base directory.

      > gem build blacklight.gemspec

3. Push the gem up to Gem Cutter

      > gem push blacklight-3.0pre3.gem

That is it.
For additional information please see https://rubygems.org/pages/gem_docs
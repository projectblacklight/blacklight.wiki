This feature was removed in Blacklight 7.  `Blacklight::SavedSearches` and the `SavedSearchesController` were removed, and their respective routes removed from `config/routes.rb`.  See https://github.com/projectblacklight/blacklight/pull/1736

Blacklight search URLs are stable and can be bookmarked using any browser or third-party bookmark manager.

Blacklight also tracks search history in the scope of a session. Searches can be also be permanently persisted for a user.

 
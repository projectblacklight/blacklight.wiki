> NOTE: This wiki provides developer documentation for the latest Blacklight release. For documentation of older releases, please see the end of this page.

Blacklight is an open source Ruby on Rails "engine" that provides a basic discovery interface for searching an [Apache Solr](http://lucene.apache.org/solr) index, including fielded searching, applying and removing facet constraints, sorting and paginating through search results, and more. As an engine, Blacklight components are customizable via Rails (templating) mechanisms to meet the search and discovery needs of heterogeneous data, allowing different information displays for different types of objects.

Other out-of-the-box features include:

* Stable URLs for search and record pages allow users to bookmark, share, and save search queries for later access
* A JSON API For searching and retrieving records
* RSS and Atom feeds of search results
* OpenURL/Z39.88 COinS support, allowing plugins like Zotero to easily extract data from the page.
* OpenSearch and schema.org, a collection of simple formats for the sharing of search results.

## About this guide

This wiki provides high-level documentation of Blacklight and supplements the inline code documentation (also available from [RubyDocs](https://www.rubydoc.info/github/projectblacklight/blacklight)). This wiki assumes you have prior experience with Ruby and Ruby on Rails. If you have no prior experience with either, there are some good free resources on the internet for learning Ruby, including:

- [Mr. Neighborly's Humble Little Ruby Book](https://archive.org/details/ost-computer-science-humble-little-ruby-book/page/n1)
- [Programming Ruby](http://ruby-doc.com/docs/ProgrammingRuby/)
- [Why's (Poignant) Guide to Ruby](https://poignant.guide/)

And resources for learning Rails, including:

- [Rails tutorial](http://ruby.railstutorial.org/)
- [Railsbridge](http://docs.railsbridge.org/docs/)

Additionally, you may want to review the official [Apache Solr Tutorial](http://lucene.apache.org/solr/tutorial.html), as the underlying search index and configuration provides and powers much of the Blacklight user experience but are outside the scope of this guide. This includes topics like how to index data into Solr, how to configure Solr request handlers, and the Solr schema format.

## Requirements

Each version of Blacklight may have specific requirements for underlying technologies and inherits some requirements from upstream software (like Rails, Solr, etc). As of Blacklight 9, these requirements are:

- Ruby 3.3 or greater
- Rails 7.2 or greater (note that Rails has [additional prerequisites](https://guides.rubyonrails.org/getting_started.html#creating-a-new-rails-project-installing-rails), including SQLite3)
- Solr 9 or greater (which again has [its own system requirements](https://solr.apache.org/guide/solr/9_10/deployment-guide/system-requirements.html), including Java 11 or greater)

In general, Blacklight provides support for currently supported versions of Ruby, Ruby on Rails, and related components.

## Getting started

The [[quickstart guide|Quickstart]] will walk you through running Solr, building a new Rails application with Blacklight, and indexing a sample set of records. You can also start from a [pre-generated Blacklight application](https://github.com/projectblacklight/intro-to-blacklight-2020). 

Additional [workshop materials](http://workshop.projectblacklight.org) are available for learning how to customize and extend the application. 

## Features and configuration

Blacklight provides out-of-the-box support for many types of search interactions through configuration, and with additional customization can be adapted to work with many types of data and user experience needs.

- [[Connecting to a Solr index|Solr Configuration]]
- [[Indexing your data into Solr]]
- [[Extending or Modifying Blacklight Search Behavior]] How to change the way the Blacklight discovery feature works.

### Blacklight configuration

A list of available Blacklight configuration options, and their default values, is available at
[`blacklight/configuration.rb`](https://github.com/projectblacklight/blacklight/tree/main/lib/blacklight/configuration.rb). In addition to the Blacklight-defined configuration discussed here, you may also add application-specific configuration (e.g. for controlling behavior in overridden partials) or plugin-specific configuration.

#### General configuration
- [[Results views|Results-views-in-Blacklight-8]]
- [[Models]]
- [[Discovery settings|Configuration - Solr fields]]
- [[Other configuration]]

#### Fields
- [[Results view|Configuration - Results View]]
- [[Facets|Configuration - Facet Fields]]

### Customizing behavior

There are many ways to override Blacklight's out-of-the-box user experience and search interactions because Blacklight is distributed as a Rails engine that resides within your own application. This means that most any customization can be done within your application by overriding Blacklight-provided behaviors without needing Blacklight to support specific configuration for less common or application-specific use cases. That said, this wiki has a [[directory of Blacklight plugins|Blacklight-Add-ons]] that has some types of functionality that is not in core Blacklight but is easily shared across multiple applications.

- [[Understanding Rails and Blacklight]] How the Blacklight engine integrates with your application
* [[Providing your own view templates]]: Overriding the out-of-the-box Blacklight templates the Rails way.
* [[Configuring Rails Routes]]

### Customizing the UI

* [[Theming]]: Overriding the Blacklight CSS
* [[Pagination]]: Advice on how to customize pagination with Kaminari
- [[Adding new document actions]] How to extend the document actions with application-specific behavior
- [[Internationalization]]: Translating (or simply customizing) the Blacklight copy

### Other Customizations
* [[User Authentication]]: Connecting Blacklight with an existing Authentication system
* [[Vector and Hybrid search]]

### Other Plugins
* There are lots of plugins and add-ons, documented [here](https://github.com/projectblacklight/blacklight/wiki/Blacklight-Add-ons).

### API documentation
- [[Atom Responses]]
- [[JSON API]]
- [["raw" JSON API|Legacy-JSON-API]]

## Support

### Communication
Don't be scared to ask a question on the `#blacklight` channel in the [Code4Lib Slack team](http://code4lib.slack.com). If you're not on Code4Lib Slack, you can [request an invitation](http://code4lib.org/slack). This is the primary place where conversation takes place.

We appreciate you checking the documentation first and asking an educated question, but don't beat your head against the wall -- sometimes the existing documentation may be out of date and inaccurate.

There is also a [[Blacklight mailing list|http://groups.google.com/group/blacklight-development]]. 
In order to reduce spam, the first time you post your email will be held in a moderation queue, but as soon as your first message is approved your posts won’t be held for moderation any longer. 

* [[Bug Tracker|https://github.com/projectblacklight/blacklight/issues/]]
* [[Mailing List|http://groups.google.com/group/blacklight-development]]
* [[Monthly Community Call|https://github.com/projectblacklight/blacklight/wiki/Blacklight-Community-Call]]

### Versions Supported
The Blacklight community actively supports the most current version of Blacklight. This support includes bug fixes, code refactoring to accommodate evolving dependencies, and new feature development.

After a new version is released, there is no active support for previous versions. All versions preceding the current version can be effectively considered "End of Life," though no specific EOL date will be assigned. Community members may still patch or backport features to previous versions as per their needs, but it should not be expected.


## Contributing to Blacklight

### Roles
**Contributor**: Anyone is welcome to contribute to the Blacklight project. You can participate in Blacklight Community discussions, and provide pull requests, documentation, suggestions, and criticism. 

**Committer**: A committer is a contributor who has write access to the code repository, and the role carries some expectations around engagement in community discussions, code review, and maintenance. See [Becoming a Committer](https://github.com/projectblacklight/blacklight/wiki/Contributing-to-Blacklight#becoming-a-committer).

### Decision-Making
Priorities for Blacklight are often discussed at the monthly Community Call and annual Blacklight Summit. They are generally based around the needs of participating institutions. Significant changes are expected to be vetted in consultation with the community via the Community Call, Slack, mailing list, and discussions on GitHub issues or pull requests. Decisions are typically indicated in the form of whether or not PRs get approved and merged by committers.

The [Blacklight Community Call](https://github.com/projectblacklight/blacklight/wiki/Blacklight-Community-Call) can help answer questions, brainstorm new initiatives, and identify challenges for future prioritization. The annual Blacklight Summit ([example from 2025](https://sites.google.com/stanford.edu/blacklightsummit2025/home)) is a moment for the community to present initiatives at their institutions, learn more about specific issues, and engage in conversation with colleagues from other institutions.

A Blacklight Usability Working Group was also formed in July 2026. This group will be a good place to propose, discuss, and help steer new feature development.

### More About Contributing to Blacklight
* [[Contributing to Blacklight]]
* [Pull Requests for Blacklight](https://github.com/projectblacklight/blacklight/blob/main/CONTRIBUTING.md#making-your-changes)
* [[How to release a version]]
* [[Testing and Developing Blacklight]]

## Frequently asked Questions
* [[FAQ]]

### Older Documentation
This wiki provides developer documentation for the ```main``` branch of Blacklight, which may include documentation of features not present in every Blacklight version. For documentation of specific Blacklight releases, see also:

* [[Home]]
* [[Blacklight 5.9|https://github.com/projectblacklight/blacklight/tree/release-5.9/doc]]
* [[Blacklight 4.7|https://github.com/projectblacklight/blacklight/tree/release-4.7/doc]]
* [[Blacklight 3.x|https://github.com/projectblacklight/blacklight/tree/release-3.8/doc]]
* [[Blacklight 3.0 or 3.1|https://github.com/projectblacklight/blacklight/tree/release-3.1/doc]]
* [[Blacklight 2.x|https://github.com/projectblacklight/blacklight/tree/v2.9-frozen/doc]] for all Blacklight 2.x releases; version-specific documentation is also available:
    * [[Blacklight 2.7|https://github.com/projectblacklight/blacklight/tree/v2.7.0/doc]]
    * [[Blacklight 2.6|https://github.com/projectblacklight/blacklight/tree/v2.6.0/doc]]
    * [[Blacklight 2.5|https://github.com/projectblacklight/blacklight/tree/v2.5.0/doc]]
    * [[Blacklight 2.4|https://github.com/projectblacklight/blacklight/tree/v2.4.2/doc]]
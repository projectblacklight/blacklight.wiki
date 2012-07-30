[[https://github.com/projectblacklight/projectblacklight.github.com/raw/master/images/logo.png]]

Blacklight is an open source Ruby on Rails gem that provides a discovery interface for any Solr (http://lucene.apache.org/solr) index. Blacklight provides a default user interface which is customizable via the standard Rails (templating)  mechanisms. Blacklight accommodates heterogeneous data, allowing different information displays for different types of objects.

This wiki provides developer documentation for the latest Blacklight release. For documentation on older releases, see the end of this page.

## Getting Started
* [[Quickstart|Quickstart]]
* [[FAQs]]
* [[Release Notes And Upgrade Guides]]
* [[Download|https://rubygems.org/gems/blacklight]]
* [[Project News|http://projectblacklight.org/blog.html]]
* [[Search|http://projectblacklight.org/search.html]]
* [[Demo|http://demo.projectblacklight.org]]
* [[Bootstrap Revamp Discussion]]
* [[Wishlist/Roadmap|Wishlist-Roadmap]]
* [[Example installations|Examples]]

## Support
>
Don't be scared to ask a question on the [[Blacklight mailing list|http://groups.google.com/group/blacklight-development]]. We appreciate you checking the documentation first and asking an educated question, but don't beat your head against the wall -- sometimes the existing documentation may be out of date and inaccurate.
>
In order to reduce spam, the first time you post your email will be held in a moderation queue, but as soon as your first message is approved your posts won’t be held for moderation any longer. 
>
Some Blacklight developers hang out on our IRC channel, usually during North American office hours. On `chat.freenode.net`, channel `#blacklight`. Stop in and say hi, we're happy to help with questions when we have time. [[http://freenode.net/faq.shtml]].

* [[Bug Tracker|https://github.com/projectblacklight/blacklight/issues/]]
* [[Mailing List|http://groups.google.com/group/blacklight-development]]
* [[Hudson Continuous Integration|http://hudson.projectblacklight.org]]

## Features
Blacklight provides a flexible Ruby on Rails based discovery interface on top of the (open source) Apache Solr enterprise search server. More information about Solr is available at the [[Solr web site|http://lucene.apache.org/solr/]]. Out of the box, Blacklight is configured to work with library MARC records, but can be used with nearly any existing Solr index as well. A demo application is available at [[http://demo.projectblacklight.org|http://demo.projectblacklight.org]].

- Stable URLs for search and record pages allow users to bookmark, share, and save search queries for later access
- Every Blacklight search provides RSS and [[Atom Responses]] of search results 
- For compatible records, an [[OpenURL/Z39.88 COinS|http://www.zotero.org/support/dev/making_coins]] object is embedded in each document, which allows plugins like Zotero to easily extract data from the page.
- Blacklight supports [[OpenSearch|http://www.opensearch.org/Home]], a collection of simple formats for the sharing of search results. 
- Faceted searching 
- Search queries can be targeted at specific sets of fields
- Results sorting
- Tools for exporting records to Refworks or Endnote, sending records via Email or SMS, or as a formatted citation. 

[[Blacklight Add-ons]] are packages maintained outside of the Blacklight core for providing additional features, behaviors, etc.


## Customizing Blacklight

* [[Introduction|CUSTOMIZING]] An introduction to customizing the Blacklight application through configuration, custom code, and skinning.
* [[Extending or Modifying Blacklight Search Behavior]] How to change the way the Blacklight discovery feature works.
* [[User authentication|User Authentication]] Using Blacklight with an alternative user authentication provider (SSI/LDAP/etc)
* [[Changing the pagination display|Pagination]]
* [[How to configure Blacklight to talk to your (pre-existing) Solr index]]
* [[Using a custom solr index|Using a custom solr uniquekey field]] (obsolete??)

## Contributing to Blacklight

* [[Contributing to Blacklight]]
* [[Community Principles]]
* [[How to release a version]]
* [[Testing]]

## Releases
Blacklight releases are published on the [[Rubygems.org blacklight project|https://rubygems.org/gems/blacklight]].

For a list of features and bugfixes in Blacklight releases, see the [[Changelog|http://jira.projectblacklight.org/jira/browse/CODEBASE#selectedTab=com.atlassian.jira.plugin.system.project%3Achangelog-panel]] in JIRA and [[Release announcements|http://projectblacklight.org/blog.html]] on the project blog.

### Documentation
This wiki provides developer documentation for the ```master``` branch of Blacklight, which may include documentation of features not present in every Blacklight version. For documentation of specific Blacklight releases, see also:

* [[Home]]
* [[Blacklight 3.0 or 3.1|https://github.com/projectblacklight/blacklight/tree/release-3.1/doc]]
* [[Blacklight 2.x|https://github.com/projectblacklight/blacklight/tree/v2.9-frozen/doc]] for all Blacklight 2.x releases; version-specific documentation is also available:
    * [[Blacklight 2.7|https://github.com/projectblacklight/blacklight/tree/v2.7.0/doc]]
    * [[Blacklight 2.6|https://github.com/projectblacklight/blacklight/tree/v2.6.0/doc]]
    * [[Blacklight 2.5|https://github.com/projectblacklight/blacklight/tree/v2.5.0/doc]]
    * [[Blacklight 2.4|https://github.com/projectblacklight/blacklight/tree/v2.4.2/doc]]
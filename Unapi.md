# unAPI

unAPI is a tiny HTTP API any web application may use to co-publish discretely identified objects in both HTML pages and disparate bare object formats. It consists of three parts: an identifier microformat, an HTML autodiscovery link, and three HTTP interface functions, two of which have a standardized response format. [http://unapi.info/](http://unapi.info/)

## /catalog/unapi

Provides a list of object formats available for all objects. By default, this is only OAI Dublin Core XML (which can be automatically generated from the Semantic Fields information).

Implementors may customize this list by altering the [Blacklight.config[:unapi]](https://github.com/projectblacklight/blacklight/blob/master/config/initializers/blacklight_config.rb#L263) hash, which is the same format as the [Blacklight::Solr::Document#export_formats](https://github.com/projectblacklight/blacklight/blob/master/lib/blacklight/solr/document.rb#L155) output.

## /catalog/unapi?id=IDENTIFIER 

Provides a list of object formats available for the object identified by "IDENTIFIER". The object formats are generated from the Document Extension Framework [Blacklight::Solr::Document#export_formats](https://github.com/projectblacklight/blacklight/blob/master/lib/blacklight/solr/document.rb#L155).

In the future, Blacklight may provide mechanisms within the Document Extension Framework for filtering the list of object formats (see [CODEBASE-301](http://jira.projectblacklight.org/jira/browse/CODEBASE-301)). In the meantime, to filter this list of object formats, implementors are encouraged to override [./app/views/catalog/unapi.xml.builder](https://github.com/projectblacklight/blacklight/blob/master/app/views/catalog/unapi.xml.builder) (or CatalogController#unapi) locally.

## /catalog/unapi?id=IDENTIFIER&format=FORMAT 

Provides the raw "FORMAT" representation for the object identified by "IDENTIFIER"
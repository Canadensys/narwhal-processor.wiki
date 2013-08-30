_this page contains ideas and a base for discussion : feeback needed_

## Building a authoritive country list
An authority list of country names and their alternate names can be automaticly created from geonames linked data. A such approch allow us to have maintened data and the possibility to only get want we need.

## Loading resources locally?
For processing oriented purpose, we need fast access and not rate limit on the different external resources. So the proposed approach consist of caching the needed RDF locally and create a simple structure in memory for faster access. For country names lookup, we do not want to load the entrire RDF in memory, only the name and the alternate names (in different languages). 

## Handling misspellings
Country's Alternate names do not include misspellings. We would need to build and maintain our own mapping. The logical for to handle that seems to be a SKOS using a [hiddenLabel](http://www.w3.org/TR/skos-primer/#sechidden).
Here is an example of a [Turtle SKOS](http://www.w3.org/TR/skos-primer/) file mapping [geonames](http://www.geonames.org/ontology/documentation.html) country resource to country name misspellings:

```none
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

<http://sws.geonames.org/6251999/>
  skos:prefLabel "Canada"@en;
  skos:hiddenLabel "canda";
  skos:hiddenLabel "cananda" .
```
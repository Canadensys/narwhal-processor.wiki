[Turtle SKOS](http://www.w3.org/TR/skos-primer/) mapping [geonames](http://www.geonames.org/ontology/documentation.html) country resource to country name misspellings:

```
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

<http://sws.geonames.org/6251999/>
  skos:prefLabel "Canada"@en;
  skos:hiddenLabel "canda";
  skos:hiddenLabel "cananda" .
```
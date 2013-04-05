Country names are processed using the [gbif-parsers](http://code.google.com/p/gbif-common-resources/) library. This CountryProcessor wraps the GBIF library to implement the `DataProcessor` interface and adds Java Bean support.
It will also try to match the country name to a controlled vocabulary list. The country list represents the world as it is today. An historic mapping will be done but, accuracy could differ depending on the country (e.g. USSR -> Russia).

```java
AbstractDataProcessor countryProcessor = new CountryProcessor();
MockOccurrenceModel mockRawModel = new MockOccurrenceModel();
MockOccurrenceModel mockModel = new MockOccurrenceModel();

mockRawModel.setCountry("u.s.a");
ProcessingResult pr = new ProcessingResult();
countryProcessor.processBean(mockRawModel, mockModel, null, pr);
System.out.println(mockModel.getCountry());
//prints : United States
```
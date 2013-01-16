Country names are processed using the [gbif-parsers](http://code.google.com/p/gbif-common-resources/) library. It basically just wraps the GBIF library to implement the `DataProcessor` interface and to add Java Bean support.
This basic processor will trying to match the country name to a controlled vocabulary list. The country list represents the world as it is today. A historic mapping will be done but, accuracy could differ depending on the country (e.g. USSR -> Russia).

```java
DataProcessor dateProcessor = new CountryProcessor();
MockOccurrenceModel mockRawModel = new MockOccurrenceModel();
MockOccurrenceModel mockModel = new MockOccurrenceModel();

mockRawModel.setCountry("u.s.a");
ProcessingResult pr = new ProcessingResult();
dateProcessor.processBean(mockRawModel, mockModel, null, pr);
System.out.println(mockModel.getCountry());
//prints : United States
```
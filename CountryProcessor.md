Country names are processed using the [gbif-parsers](http://code.google.com/p/gbif-common-resources/) library.
This basic processor will trying to match the country name to a controlled vocabulary list.

```java
DataProcessor dateProcessor = new CountryProcessor();
MockOccurrenceModel mockRawModel = new MockOccurrenceModel();
MockOccurrenceModel mockModel = new MockOccurrenceModel();

mockRawModel.setCountry("u.s.a");
ProcessingResult pr = new ProcessingResult();
dateProcessor.processBean(mockRawModel, mockModel, null, pr);
System.out.println(mockModel.getCountry());
//this will print United States
```
This processor allow you to find the continent name of a country. The processing is a simple match between the [ISO 3166-1 alpha 2](http://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code and the continent.

```java
DataProcessor ccProcessor = new CountryContinentProcessor("countryISOLetterCode", "continent");
//use mock object for demo		
MockCountryCodeHolder mockRawModel = new MockCountryCodeHolder();
MockOccurrenceModel mockModel = new MockOccurrenceModel();

//set NO (Norway)
mockRawModel.setCountryISOLetterCode("CA");
ccProcessor.processBean(mockRawModel, mockModel, null, pr);
		
System.out.println(mockModel.getContinent());
//prints : Europe
```
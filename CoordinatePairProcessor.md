This processor allows to split a coordinate pair string into latitude and longitude parts. The coordinate pair can be either a decimal or a degree/minute/second coordinates. The accepted separators are : coma(,), semicolon(;), slash(/) and tab(\t). For a decimal coordinates the order shall be latitude/longitude. For a degree/minute/second coordinates the order is not important since the cardinal direction will be used to find the proper order.

The resulting latitude and longitude are strings and are not validated. It is not the purpose of this processor to handle single coordinate.

## Usage
Simple example:
```java
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
//degree, minute, second coordinates
String[] coordinates = cpProcessor.process("40°26′47″N/74°0′21.5022″W", null);
System.out.println("lat:"+coordinates[CoordinatePairProcessor.LATITUDE] + " , long:" + coordinates[CoordinatePairProcessor.LONGITUDE]);
//prints: lat:40°26′47″N , long:74°0′21.5022″W

//decimal coordinates
coordinates = cpProcessor.process("43.6525,-79.381667", null);
System.out.println("lat:"+coordinates[CoordinatePairProcessor.LATITUDE] + " , long:" + coordinates[CoordinatePairProcessor.LONGITUDE]);
//prints: lat:43.6525 , long:-79.381667
```
Fix coordinates order example:
```java
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
//degree, minute, second coordinates
String[] coordinates = cpProcessor.process("74°0′21.5022″W/40°26′47″N", null);
System.out.println("lat:"+coordinates[CoordinatePairProcessor.LATITUDE] + " , long:" + coordinates[CoordinatePairProcessor.LONGITUDE]);
//prints: lat:40°26′47″N , long:74°0′21.5022″W
```

##Combining with another coordinates processor
To extract decimal numbers from a coordinate pair, you will need to use 2 processors.

```java
//declare processors
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();

String[] coordinates = cpProcessor.process("40°26′47″N/74°0′21.5022″W", null);
Float lat = dmtdProcessor.process(coordinates[CoordinatePairProcessor.LATITUDE], null);
Float lng = dmtdProcessor.process(coordinates[CoordinatePairProcessor.LONGITUDE], null);
System.out.println("lat:"+lat + " , long:" + lng);
//prints: lat:40.44639 , long:-74.005974
```

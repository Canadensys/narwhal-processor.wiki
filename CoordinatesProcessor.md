##Content
* [CoordinatePair Processor](#cp_proc)
* [DegreeMinuteToDecimal Processor](#dmsd_proc)
* [CoordinatesToWGS84 Processor](#ctw_proc)
* [Combining coordinates processor](#ccp_proc)

## <a name="cp_proc"></a>CoordinatePair Processor
This processor splits a coordinate pair string into latitude and longitude members. The coordinate pair can be in either decimal or degree/minute/second form and accepted separators are : coma(,), semicolon(;), slash(/) and tab(\t). For a decimal coordinate pair, the order is assumed to be latitude, longitude. For a degree/minute/second coordinate pair, the order is not important because each member of the pair requires an explicit cardinal direction.

The resultant latitude and longitude are non-validated strings. It is not the purpose of this processor to handle a single coordinate. See the DegreeMinuteToDecimalProcessor below.

### Usage
Simple example:
```java
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
//degree, minute, second coordinates
String[] coordinates = cpProcessor.process("40°26′47″N/74°0′21.5022″W", null);
System.out.println("lat:"+coordinates[LatLongProcessorHelper.LATITUDE_IDX] + " , long:" + coordinates[LatLongProcessorHelper.LONGITUDE_IDX]);
//prints: lat:40°26′47″N , long:74°0′21.5022″W

//decimal coordinates
coordinates = cpProcessor.process("43.6525,-79.381667", null);
System.out.println("lat:"+coordinates[LatLongProcessorHelper.LATITUDE_IDX] + " , long:" + coordinates[LatLongProcessorHelper.LONGITUDE_IDX]);
//prints: lat:43.6525 , long:-79.381667
```
Fix coordinates order example:
```java
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
//degree, minute, second coordinates
String[] coordinates = cpProcessor.process("74°0′21.5022″W/40°26′47″N", null);
System.out.println("lat:"+coordinates[LatLongProcessorHelper.LATITUDE_IDX] + " , long:" + coordinates[LatLongProcessorHelper.LONGITUDE_IDX]);
//prints: lat:40°26′47″N , long:74°0′21.5022″W
```
## <a name="dmsd_proc"></a>DegreeMinuteToDecimal Processor
This processor allows you to process a degree:minute:second coordinate into a decimal one.

###Supported format
 * 40°26'47"N
 * 40°26′47″N
 * 40d 26m 47N
 * 40d 26m 47sN
 * 40:26:47N
 * 40d 26' 47" N
 * 40° 26.7717N

###Usage
Here is an example using the process function of the DegreeMinuteToDecimalProcessor:
```java
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();
Double[] coordinate = dmtdProcessor.process("40°26′47″N","74° 0′ 21.5022″ W", null);
		
System.out.println(coordinate[LatLongProcessorHelper.LATITUDE_IDX].floatValue());
//prints: 40.44639

System.out.println(coordinate[LatLongProcessorHelper.LONGITUDE_IDX].floatValue());
//prints: -74.005974
```
Error display:
```java
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();
ProcessingResult pr = new ProcessingResult();
Double[] coordinate = dmtdProcessor.process("40°26′47″","74° 0′ 21.5022″ W", pr);
System.out.println(pr.getErrorString());
//prints: No cardinal direction provided in [40°26′47″].
```

## <a name="ctw_proc"></a>CoordinatesToWGS84 Processor
In order to use this processor, you need to include some GeoTools 10 dependencies:
```
<dependency>
	<groupId>org.geotools</groupId>
	<artifactId>gt-epsg-hsql</artifactId>
	<version>10.0</version>
</dependency>
<dependency>
	<groupId>org.geotools</groupId>
	<artifactId>gt-main</artifactId>
	<version>10.0</version>
</dependency>
```
```java
//ToDo
```

## <a name="ccp_proc"></a>Combining coordinates processor
To extract decimal numbers from a coordinate pair, you will need to use 2 processors.

```java
//declare processors
CoordinatePairProcessor cpProcessor = new CoordinatePairProcessor();
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();

String[] coordinateStr = cpProcessor.process("40°26′47″N/74°0′21.5022″W", null);
Double[] coordinate = dmtdProcessor.process(coordinateStr[LatLongProcessorHelper.LATITUDE_IDX],coordinateStr[LatLongProcessorHelper.LONGITUDE_IDX], null);
System.out.println("lat:"+coordinate[LatLongProcessorHelper.LATITUDE_IDX].floatValue() + " , long:" + coordinate[LatLongProcessorHelper.LONGITUDE_IDX].floatValue());
//prints: lat:40.44639 , long:-74.005974
```
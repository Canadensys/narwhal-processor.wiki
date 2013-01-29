This processor allows you to process a degree:minute:second coordinate into a decimal one.

##Supported format
 * 40°26'47"N
 * 40°26′47″N
 * 40d 26m 47N
 * 40d 26m 47sN
 * 40:26:47N
 * 40d 26' 47" N
 * 40° 26.7717N

##Usage
Here is an example using the process function of the DegreeMinuteToDecimalProcessor:
```java
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();
System.out.println(dmtdProcessor.process("40°26′47″N", null));
//prints: 40.44639

System.out.println(dmtdProcessor.process("74° 0' 21.5022\" W",null));
//prints: -74.005974
```
Error display:
```java
DegreeMinuteToDecimalProcessor dmtdProcessor = new DegreeMinuteToDecimalProcessor();
ProcessingResult pr = new ProcessingResult();
dmtdProcessor.process("40°26′47″", pr);
System.out.println(pr.getErrorString());
//prints: No cardinal direction provided in [40°26′47″]
```
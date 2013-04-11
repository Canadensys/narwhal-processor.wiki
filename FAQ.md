## Why the narwhal-processor doesn't accept a date like 03/12/1999?
The narwhal-processor (as of today) only produces precise results. The date 03/12/1999 could be 3-December-1999 (Gregorian little-endian) or 12-March (middle-endian, often used in the United States). Note that a date like 14/12/1999 will be parsed since it is not ambiguous. The date processor will eventually include an option to ignore middle-endian dates.

## Why not returning a Java Date object in the date processor?
Simply because the date processor can handle partial dates and the Java Date object is not able to store them (as JDK 7).
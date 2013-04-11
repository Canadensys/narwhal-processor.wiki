## Why the narwhal-processor doesn't accept a date like 03/12/1999?
The narwhal-processor (as of today) only produces precise results. The date 03/12/1999 could be 3-December-1999 (Gregorian little-endian) or 12-March (middle-endian, often used in the United States). Note that a date like 14/12/1999 will be parsed since it is not ambiguous. The date processor will eventually include an option to ignore middle-endian dates.

## Why not returning a Java Date object in the date processor?
Simply because the date processor can handle partial dates and the Java Date object is not able to store them (as JDK 7).

## How can I create a date range from a partial date?
If you can only store complete dates, you might want to create a date range from a date like Jun 2003.
If you want to create a date range starting with first day of the month and finishing with the last day of the month, you can use JSR-310 YearMonth.
e.g.
```
YearMonth ym = YearMonth.of(2012, 2);
ym.lengthInDays();
```
**Important** : If you plan to query those dates using a date range (e.g. give me all records between May 1st and May 8th) this solution will require an additional mechanism. You will need a way to differentiate a real date range from the ranges created to accommodate partial dates.
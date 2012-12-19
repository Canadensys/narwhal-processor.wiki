Dates and partial dates are processed using the [JSR-310](http://threeten.sourceforge.net/) library.
This basic processor will only parse date where an exact result can be found.

**Note** : For dates that only contain numbers, those 3 separators are supported : dash(-), slash(/) and dot(.).

##Supported Gregorian big-endian(Year-Month-Day)
ISO 8601 date:
* 1987-06-03 (1987-6-3)
* 1987-06 (1987-6)
* 1987
* 19870603 (zeros are mandatory here)
* 1987 Jun 03 (1987 Jun 3)

##Supported Gregorian little-endian(Day-Month-Year)
* 3 Jun 1987 (03 Jun 1987)
* 31-12-2012*

##Supported Middle-endian(Month-Day-Year)
* Jun 3 1987 (Jun 03 1987)
* 12-31-2012*

##Other supported date format:
* Jun 1987
* Jun

\* If it's not possible to clearly identify the day and the month (like 11-10-2012) the date will not be parsed.


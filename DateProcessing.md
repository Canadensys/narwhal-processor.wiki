Dates and partial dates are processed using the [JSR-310](http://threeten.sourceforge.net/) library.
This basic processor will only parse date where an exact result can be found.

Supported ISO 8601 date:
* 1987-06-03
* 1987-06
* 1987

Other supported date format:
* Jun 3 1987
* Jun 03 1987
* 1987 Jun 3
* 1987 Jun 03
* 3 Jun 1987
* 03 Jun 1987
* Jun 1987
* Jun


## Current Rules
* All processors shall be Thread-Safe after creation. To ease this requirement, processors should avoid state variables and setters.
* One instance per configured processor should be used. Singleton is not enforced to allow different creational pattern.
* All processors shall allow to process [Java beans](http://en.wikipedia.org/wiki/JavaBeans) as defined by the DataProcessor interface. This feature allow to accommodate all different user model classes.
* All processors shall have at least 2 constructors. A default constructor and at least another one allowing to configure the field name(s).
* All processors shall have a process function that allows to process the data without a Java Bean. This method will be faster and should be used internally by the processBean(...) function.

## Questions
### Why objects like ProcessingResult are passed in parameter instead of a return type?
Simply because those objects can be optional and to also allow the calling class to decide to create or not new object on each call.
## Current Rules
* All processors shall be Thread-Safe after creation. To ease this requirement, processors should avoid state variables and setters.
* One instance per configured processor should be used. Singleton is not enforced to allow different creational pattern.
* All processors shall allow to process [Java beans](http://en.wikipedia.org/wiki/JavaBeans) as defined by the DataProcessor interface. This feature allow to accommodate all different user model classes.

## Questions
### Why objects like ProcessingResult are passed in parameter instead of a return type?
Simply because those objects can be optional and to also allow the calling class to decide to create or not new object on each call.
## Current Rules
* All processor shall be Thread-Safe after creation. To ease this requirements, processors should avoid state variables and setters.
* One instance per configured processor should be used. Singleton is not enforced to allow different creational pattern.

## Questions
### Why objects like ProcessingResult are passed in parameter instead of a return type?
Simply because those objects can be optional and to also allow the calling class to decide to create or not new object on each call.
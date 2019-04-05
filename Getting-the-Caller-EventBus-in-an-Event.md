> In this page, you'll learn how to retrieve the caller event bus in an Event. If you have any issues with the wiki, you can create a new issue <a href="https://github.com/BrokenEarthDev/EventBus/issues">here</a>

## The "CallerEventBus" annotation
Getting the caller event bus in an event when called without the `CallerEventBus` annotation can be difficult. Using this annotation, you can get the caller event bus in an event. 

### How to: Getting the Caller EventBus in an Event
Getting the caller event bus can be simple - create a non-static, non-final uninitialized EventBus object and annotate it with `CallerEventBus`. Now when the event is called, the uninitialized field will be initialized by the caller EventBus.

![Trying to retrieve the caller event bus in an event class](https://i.imgur.com/R9dbjgT.png)

Later, you can use the EventBus object when the event is called.

> You can simply get an event bus object in an event class when called by annotating a non-static, non-final uninitialized EventBus object and annotating it with `CallerEventBus`.
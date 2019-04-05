> In this page, you'll learn about two types of events: delayed event and cancellable event.
> If you have any issues with the wiki, don't hesitate to create a new issue <a href="https://github.com/BrokenEarthDev/EventBus/issues">here</a>

## Types of Events
There are two types of events: **delayed event** and **cancellable event**. You can make an event a delayed event by annotating it with `DelayedEvent`. You can make an event a cancellable event by annotating it with `CancellableEvent`.

### Delayed Event
A **delayed event** is an event when called, the execution of event methods listening to the event will be delayed. You can make an event a delayed event by annotating it with `DelayedEvent` and specifying the delay in the parameter. Please note that the delay is measured in milliseconds (a thousandth of a second)

![Example of a delayed event](https://i.imgur.com/o5pd6zp.png)

If you call `DeathOnMessageEvent`, all event methods listening to the event will run 0.45 seconds after the event is called.

### Cancellable Event
A **cancellable event** is an event that can be cancelled from execution. Trying to call a cancelled event will have no effect. No event methods will be called. A cancellable event is created by annotating an event class with `CancellableEvent`. Subclasses of cancelled events won't run.
 
![Example of a cancellable event](https://imgur.com/YlvnqJD.png)

Cancelling, uncancelling, and checking if an event is cancelled.

![Cancelling, uncancelling, an checking if an event is cancelled](https://i.imgur.com/mabI7A7.png)


#### An event can be both cancelled and delayed events.

**Summary**
> A delayed event is an event that can be delayed. It is created by annotating an event with `DelayedEvent`. A cancellable event is an event that can be cancelled from execution. It is created by annotating an event with `CancelledEvent`.

## Glossary

|Term| meaning|
|-|-|
|Cancellable event| An event, created by annotating it with `CancellableEvent`, that can be cancelled from execution.|
|Delayed event| An event created by annotating it with `DelayedEvent`. The execution of its event method(s) are delayed.|
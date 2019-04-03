> In this page, you'll learn how to register and unregister an event listener. If you have any issues with the wiki, don't hesitate to create a new issue <a href="https://github.com/BrokenEarthDev/EventBus/issues">here</a>

## Registering. What does it mean?
If you want an event method to be called, you will have to **register** the listener in the event bus. Registering an event method will add a listener object in a list within an EventBus object.
Before an event method is called, an EventBus object searches all methods in registered objects to identify more event methods that might be also called.
You can **unregister** a listener, too. If you unregister a listener, all event methods listening to an event won't be called.

**Summary**
> You'll have to register a listener containing an event method if you want it to be called. If you unregister a listener,
all event methods listening to an event won't be called.

## Registering and Unregistering a Listener
You can unregister a listener by calling the `unregister` method 

### **Steps:** Registering a listener
You'll have to create a listener class containing an event method. `FartEvent` is an empty event class. You can, of course, include more than one event method in a class.

![Image of Listener class](https://i.imgur.com/JmXD9Ot.png)

Next, create an EventBus instance. You can create an instance in a listener class. After creating an EventBus instance,
you can register the listener.

![Creating and instance and registering an event](https://i.imgur.com/UcpIYL3.png)

**Pro tip:** You can register and unregister more than one listeners in a line if you have more than one listener.
```java
EVENT_BUS.register(l1, l2, l3);
EVENT_BUS.unregister(l7, l9);
```

**Summary**
> You can register a listener by calling `register` in an EventBus object. You can also unregister a listener by
calling `unregister`.
## Glossary

| **Term** | **Meaning** |
|----------|-------------|
| Register | Registering a listener will create an entry in an EventBus object. When an event is called, the EventBus will search the class for event methods listening to the event |
| Unregister | Unregistering a listener will remove an entry in an EventBus object. The EventBus will no longer search the class for event methods listening to the event when an event is called |
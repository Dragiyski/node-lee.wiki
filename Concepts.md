# Concepts

Page here is to explain the idea for creating this library and what problem it solves. This library is asynchronous event emitter with listener ordering.

## What is asynchronous?

Asynchronous (async) is ability to reduce the ***wait*** time of certain operation by using that time for something else. There are many models that can do that, but async model is widely and easily accepted.

This model is used in a web browser from historical times. The scripting language supported by browser take full control over the program (on modern browser over the web page). Executing something like HTTP request can require visible amount of time (from 50ms to more than 10 seconds) in which time script is waiting and browser cannot do anything (including redrawing, handling mouse clicks, etc). To prevent that an object has a special placeholder functions (usually their name starts with *on*). That functions are executed when the request is ready instead of returning result to caller.

### Development of async models

#### EventTarget

While functions mentioned above are called events, they are like placeholders. In theory event is something that allow multiple subscribers (in case of javascript - function) to be specified, but that model allow only one function per object event. To resolve this W3C creates special class ``EventTarget``. This class have ``addEventListener`` and ``removeEventListener`` methods to add multiple subscribers to specified event.

#### EventEmitter

*NodeJS* is application written in C++ build on *google*'s open-source javascript engine. An application has basic services to operate file system, open processes, handling socket connections and build over them HTTP connection and operate on the console and allow C++ module extensions. All of this operations requires wait time (connection with external system or reading from HDD). From what already used widely as a model in browsers, the *NodeJS* created ``EventEmitter`` - a class allowing to add events like ``EventTarget``, but with greater freedom of event format. ``EventTarget`` requires all event to receive one argument - an object instance of ``Event`` with limited inteface. ``EventEmitter`` lift that restriction allowing any number of arguments of any type.

#### Callback function

For most operation ``EventEmitter`` fired only two types of events:
* Some positive event containing result for successful operation.
* An **error** event describing failure of the specified operation.

Creating a whole object and then attaching some function as listeners is too much as service user usually add one success listener and one error listener (at minimum that no less than 5-6 lines of code). *NodeJS* invented a better approach - one callback to rule them all. First argument is an error object (which is ``null`` when no error) and second is the result of operation (which is not passed on error). Since functions are first class citizen of javascript, one could chain some operations by passing the given callback function to the operation. That approach allow creating async operations in 1-3 lines of code.

#### Promises

While the callback function is great achievement of *NodeJS* allowing to chain async operations, it requires all methods/functions to accept callback as last argument. If someone define an IDL for a method with one argument, the implementation should be with two arguments (which is not what IDL said). Promises doesn't require change in interface, but on return value. Promise is an object that wrap a single value - the result of async operation. However that result is not immediately available, but calling ``then`` method of ``Promise`` with callback function, will call that callback when the value is ready.

Best of promises is that you can call ``then`` many times:

```javascript
//acquire promise from somewhere
promise.then(function(value) { ... })
    .then(function(afterTask1) { ... })
    .then(function(afterTask2) { ... })
    .catch(function(error) { ... });
```

Acquiring a promise is usually done by call an async method/function, but promise doesn't require change in interface of the function (IDL could be followed).

## Why event emitter

The above description describes promises to be improvement over callback functions, which are improvement over emitter. Why not use promises directly? Because callback function improvement is a replacement for event emitter with one-time call of successful or error event. If however events could be called many times or there are multiple positive events (or event multiple negative events), this cannot be (easily) done with callback function or promise. For example the HTTP server emits a *connection* event every time someone make a request, but HTTP server remains active during and after the request to accept other client requests.

## Is there something missing?

Although event emitter solves complex cases (where promises solve simpler ones), emitter lack of some good features.
* Emitter emits an event calling every listener in internal order (usually the order of adding).
* Calling a listener completes immediately after returning from the listener function. The listener is unable to perform async operation and return result to the emitter.

Event-subscribe model for other langauges are used not only to provide information to third-party modules in application, but as extension points. For example in PHP symfony2 framework form validation emits an event allowing subscribers to perform additional validations before and after internal implementation. A plug-in for such application can be easily written.

In NodeJS however one cannot for example connect/send query to database in event listener and return it back to emitter, because receiving result from query requires wait time and it is async operation. However ``emit`` method has no way to make it wait async operation completion.

## Listener with promises

This library makes it possible to make event emitter with event listeners which in controlled way wait for operation to complete. This is done by just return a promise or promise-like object from listener. This says to emitter "There is an value that will be not ready immediately".

## Multi-call listeners

Standard event emitter perform no check if the same function is added twice for the same event. This makes it possible to call a function twice or more per event. This is usually a bug, since listener implementer can as easily create a loop inside the listener. This library ensure a function is not called twice or more for the same event.

## Listener ordering

Sometimes it is not enough to be notified for event. Sometimes another listener for the same event must perform operations on a data before a specified listener is called. In short one listener could depend on the work of another listener. This library gives the ability to describe those dependencies and ensure that all dependency listener functions are called and their operations are completed before called dependent listener functions.
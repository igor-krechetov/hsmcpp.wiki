# Overview
hsmcpp library is asynchronous by design. All transitions within it are handled through events queue. To make things asynchronous, processing of this queue must be done on a separate thread or some kind of event loop. Since requirements to such processing mechanism will be different from project to project, it was decided to make it an additional abstraction (_IHsmEventDispatcher_) which could be replaced based on your specific needs.

_IHsmEventDispatcher_ responsibilities include:
* asynchronously invoke listeners callback after receiving event was emitted;
* provide thread-safe way to emit events;
* maintain a list of listeners;

When initializing HSM object it's required to provide an instance of IHsmEventDispatcher. Clients can use on of the built-in dispatchers or implement their own.

# Built-in dispatchers
Currently hsmcpp includes the following dispatchers:
* **HsmEventDispatcherSTD**
  * internally starts std::thread and uses it to dispatch HSM events
* **HsmEventDispatcherGlib**
  * dispatches hsm events through Glib main loop. No additional threads are created.
* **HsmEventDispatcherGlibmm**
  * same as HsmEventDispatcherGlib, but uses Glibmm (C++ wrapper over Glib) and Glib::Dispatcher to handle events. No additional threads are created.

Since these dispatchers have dependencies on external libraries and only one of them is usually need it's possible to disable them from compilation using these CMake options:
* DISPATCHER_GLIB
* DISPATCHER_GLIBMM
* DISPATCHER_STD

_TODO: safety for HsmEventDispatcherGlibmm_

# Implementing custom dispatchers
Even though STD based dispatcher will work in all situations, sometimes it's not desirable or even impossible to have an additional unmanaged thread running in the process (for example in case of RTOS systems which often utilize watchdog mechanism). In this case it's possible to use your own dispatcher by implementing IHsmEventDispatcher interface. When doing so keeping the following things in mind:
* emit() method should be thread-safe.
* start() method is used by HSM to start event dispatching. It is called during initialize() and must be non blocking. Calling this method when dispatching is already ongoing should always return TRUE.
* registerEventHandler must support multiple callbacks registration. This is needed to support sharing dispatcher between different HSM instances.

Here is an example of how HsmEventDispatcherSTD dispatcher is working:
[[/doc/wiki/wiki_dispatchers_std.png|alt=wiki_dispatchers_std]]
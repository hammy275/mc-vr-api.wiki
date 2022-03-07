`mc-vr-api` adds several events. Unlike the API functions and data however, the events are objects rather than interfaces, and are stored in the `net.blf02.vrapi.event` package rather than the `net.blf02.vrapi.api` package. Although these are the case, it's important to note that:

- The event objects themselves will never have features removed or changed, only added to. This way, code that worked before will continue to work.
- Updates to event objects result in version changes in the same way API updates are.

You can view the package containing all of the events [here](https://github.com/hammy3502/mc-vr-api/tree/master/src/main/java/net/blf02/vrapi/event).
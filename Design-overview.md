## Summary
NHooked strives to be a simple, scalable and reliable web hook provider framework. If you want to be a web hook provider (as opposed to a consumer), then it may have some utility for you. While it is easy to create 'one shot' simplistic web hook providers, it takes a bit more effort to craft ones that can be as reliable as requirements dictate.

So, if you have a situation where you want to publish events to consumers using web hooks, consider using NHooked.

## Basic operation
Covered in greater detail in _core abstractions_ (next), the operation of NHooked is:
* An engine instance is started
* It rehydrates itself as required
* It starts a message processor instance (MPI)
* The MPI's connected message source is interrogated to see if messages exist to be sent to consumers
* If so, a subscription (c.f. a web hook consumer) is located that matches the current message
* A message handler is found that can process the current subscription; either one that is already running, or needs to be started
* The message is given to the located message handler
* MPI Processing continues
* If the engine is asked to stop, the current MPI is asked to dehydrate

## Core abstractions
I've (re)used a few ideas that find use in other arenas. NHooked is interface driven, so everything (within reason) is pluggable.
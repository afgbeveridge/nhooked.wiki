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
I've (re)used a few ideas that find use in other arenas. NHooked is interface driven, so everything (within reason) is pluggable. NHooked in particular uses some pub/sub terms, but in reality its operation is tailorable within that to be either broadcast or PTP.

### ITopic
Represents some subject of interest. This could be rather general ('Some change happened') or highly specific.

### ISubscription
A subscription is the representation of a consumer in NHooked. Subscriptions are associated with:
* A topic 
* A monicker; this is a means to directly target a subscription. If an inbound message has a channel monicker set, and subscription matching uses monickers, then this allows a message to be directly target to a subscription.
* A set of quality attributes that control the way messages are handled. For example, guaranteeing delivery
* A sink; the target for the processing of a message that matches this subscription. A typical web hook sink will be an HTTP endpoint 

### IMessage
An instance of an IMessage is retrieved by the message source attached to an MPI; it is typically published by a producer of web hook events to NHooked, for subsequent distribution.

Key properties are:
* A topic name; often used in subscription matching
* A channel monicker; used to directly target a web hook consumer
* A body; the content of the message that will be published to the web hook consumer

## Example abstractions context
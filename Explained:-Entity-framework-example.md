# Overview
There is a simple entity framework (EF) example included in the examples project, that uses AutoMapper for simple mapping, and Castle Windsor and NLogger implementations of NHooked interfaces. This page just highlights some important points, and may be (but hopefully is not) out of date with respect to repo source.

## AutoMapper initialization
Almost the first line:

`MappingInitializer.Execute();`

Creates maps for all EF to interface (and back again) actions.

## Create a component factory
The IComponentFactory interface is a thin wrapper on some for of DI/IOC container. In the EF example, we use a Castle Windsor implementation:

`IComponentFactory factory = new CastleWindsorBackedComponentFactory();`

## Instantiate a basic engine
The basic IEngine implementation handles spin up and spin down behaviour, perhaps one might say orchestrating message processing behaviour at a high level. It requires that it be informed of certain interface implementations required for it to operate, which are then registered with an instance of IComponent factory (which it is constructed with).

`ExecutingEngine = `

  `new Engine(factory)`

   `.AddFailureHandler<InMemoryFailureHandler>()`

   `.LogProvider<NLogLogger>()`

   `.MessageHandler<InMemoryMessageHandler>()`

   `.MessageMatcher<ChannelMonickerMessageMatcher>()`

   `.MessageSource<HttpMessageSource>()`

   `.SubscriptionStore<PersistentSubscriptionStore>();`

A simple fluent interface is used for registration. The key interface implementations registered are:
* IFailureHandler - more than one can be registered, which form a chain of command used to handle undeliverable messages
* ILogger - a log provider, in this case a default one based on NLog
* IMessageHandler - a message handing implementation
* IMessageMatcher - used by message handling to match an inbound message to a subscription
* IMessageSource - the message source that the message processor uses to accept new (inbound) messages
* ISubscriptionStore - a store of subscriptions (in this case, an EF one)  

## Identify the engine
To facilitate engine dehydration and hydration, each engine instance must have a unique (and nominally invariant) identifier. The next line creates a test one:

`ExecutingEngine.UniqueId = "2";`

## Add some ancillary service registrations
These are also required services for engine operation, but to avoid cluttering the IEngine interface, these have been left separate:

`factory.Register<IHydrationService, DatabaseHydrationService>();`

An EF implementation used to dehydrate and hydrate the engine
`factory.Register<IContentParser, JsonContentParser>();`

Used by the HttpMessageSource to parse inbound content into IMessage instances; in this case, we will be expecting Json

`factory.Register<IConfigurationSource, DictionaryConfigurationSource>(BuildConfiguration());`

A simple dictionary instance used to share configuration across the entire implementation.

`factory.Register<ITopicStore, PersistentTopicStore>();`

An EF topic store.

`factory.Register<IWorkPolicy, BasicWorkPolicy>();`

A policy implementation that is used to decide on handing of message delivery failures, retry attempt limits and so on.

`factory.Register<IAuditService, DatabaseAuditService>();`

To support auditing of processed or failed messages, and EF implementation of the IAudit service exists.

## Adding test subscriptions
There is a method `AddTestSubscriptions` that creates a few persistent subscriptions if they do not already exist. I'd normally expect subscriptions to be created via another means, such as a sign up or configuration web site made available to potential consumers.

This is mostly straightforward, but one of the subscriptions is a little more complex, as below:

`var quality = QualityAttributes.Default;`

`quality.SinkQuality = new SinkQualityAttributes { RequestTimeout = 5000 };`

`quality.GuaranteeDelivery = true;`

`quality.MaxRetry = 3;`

`quality.BackOffPeriod = 10000;`

`subs = new Subscription {`

  `Topic = t,`

  `ChannelMonicker = "ReliableRemoteClient",`

  `UniqueId = Guid.NewGuid().ToString(),`

  `Sink = new HttpMessageSink { Target = new Uri("http://localhost:/9998/HookedIn") },`

  `QualityConstraints = quality,`

`};`

This creates:
* A subscription against an existing topic
* Changes the quality attributes of the subscription to require message delivery, with max attempts of 3 per delivery attempt, and a back off period of 10 seconds if subscription processing is blocked
* Changes the sink quality attributes to have a 5 second timeout when dispatching a message
* Gives the subscription a monicker (nickname)
* Makes the sink an Http POST target, with a specified URI

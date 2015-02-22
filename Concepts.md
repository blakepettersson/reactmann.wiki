## Events

Events are just structs. They're sent over Protocol Buffers, and in Reactmann they are treated as immutable objects. Each event has these (optional) fields:

  field       | description
------------- | -------------
host          | A hostname, e.g. "api1", "foo.com"
service       | e.g. "API port 8000 reqs/sec"
state         | Any string less than 255 bytes, e.g. "ok", "warning", "critical"
time          | The time of the event, in unix epoch seconds
description   | Freeform text
tags          | Freeform list of strings, e.g. ["rate", "fooproduct", "transient"]
metric        | A number associated with this event, e.g. the number of reqs/sec.
ttl           | A floating-point time, in seconds, that this event is considered valid for. Expired states may be removed from the index.

## The index

The index is a table of the current state of all services tracked by Reactmann. Each event is uniquely indexed by its host and service. The index just keeps track of the most recent event for a given (host, service) pair.

Streams run quickly and retain as little state as possible. The index is Reactmann state table; its picture of the world. The dashboard, network clients, and streams can all query the index to see what the system looks like now. The Dashboard is just an HTML view of the index.

Events entered into the index have a `:ttl` field which indicate how long that event is valid for. Events that sit in the index for longer than their TTL are removed from the index and reinserted into the event streams with state "expired". Instead of polling for failure, just let events expire. Services which fail to check in regularly can be handled by the same state-transition streams you use for error handling.

## Streams

TODO

## Stream composition

TODO

## Queries

Clients can query the index for particular events using a simple query language. Dashboard views are each powered by a single query. Queries can be applied on the index of past events, but can also tap into the stream of events going to the index in real-time.

```
# Simple equality
state = "ok"

# Wildcards
(service =~ "disk%") or 
(state != "critical" and host =~ "%.trioptimum.com")

# Standard operator precedence applies
metric_f > 2.0 and not host = nil

# Anything with a tag "product"
tagged "product"

# All states
true
```

Query messages return a list of matching events. See the [query tests](https://github.com/blakepettersson/reactmann/blob/master/reactmann-core/src/test/java/reactmann/QueryTest.java) for tons of examples, or read [the full grammar](https://github.com/blakepettersson/reactmann/blob/master/reactmann-core/src/main/java/riemann/Query.g).
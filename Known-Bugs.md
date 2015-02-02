While we strive to write bug-free software the first time around, sometimes a bug or two gets through. Here's what we've found so far but haven't delivered fixes for.

###501 Error Using PATCH and DELETE

At present, our Akamai configs are not yet accepting these verbs. For the time-being, you can use the X-HTTP-Method-Override header to get around this limitation.

###JSON Schema not currently valid

Our usage of JSON Schema is not yet 100% to spec. We do plan to be compliant before launch.

###Some errors retrieving list members on US3 and US7

We're missing some API-specific data on some accounts on those shards and we're working to backfill those. 
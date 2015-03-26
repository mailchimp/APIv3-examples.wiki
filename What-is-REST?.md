##What is REST?
"REST" stands for [Representational State Transfer](http://en.wikipedia.org/wiki/Representational_state_transfer). It's an architectural style distilled from the architecture of the World Wide Web by Roy Fielding in 2000. The true, academic definition comprises [six constraints](http://whatisrest.com/rest_constraints/index), and there are effectively [zero APIs that are fully and truly RESTful](http://www.intridea.com/blog/2010/4/29/rest-isnt-what-you-think-it-is). Like many other APIs, version 3.0 of the MailChimp API is not fully RESTful, but we have tried to follow the most valuable practices from both the official definition and the commonly (mis)understood definition of the style.

In short, API v3.0 is made up of resources (like subscribers or campaigns) and you can perform a uniform set of operations (create, read, update, or delete) using standard HTTP verbs (POST, GET, PATCH, and DELETE). The API is fully discoverable because of hypermedia links found in each response and each representation describes itself fully with JSON Schema.

###Features of v3.0 that contribute to its RESTfulness
####Nouns rather than verbs
REST APIs are based on representations of resources and they ought to share a well-defined, uniform interface. As a result, we try to limit the appearance of verbs in our API to the HTTP Methods of the request. As a general rule, URLs and URIs within the API shouldn't contain verbs, as they typically cannot be resources.

In MailChimp API v3.0, the endpoints are URIs for representations of certain resources. For example, you can find a collection of lists by requesting /lists/ and individual lists are accessed at `/lists/{list_id}`.

####Effective use of HTTP methods and response codes
With a few variations (described below), the API handles HTTP methods in the standard way and returns appropriate and well-known status codes. GET requests can be considered safe (they will never change the resource representation), while PATCH and DELETE are [idempotent](http://restcookbook.com/HTTP%20Methods/idempotency/). POST is neither safe nor idempotent.

If your Firewall rules don't support the more exotic HTTP methods (like PATCH or DELETE), we also support the [X-HTTP-Method-Override Header](https://developers.google.com/gdata/docs/2.0/basics?csw=1#UpdatingEntry). To use that, pass the method you want to use in that header and make your call over POST. Attempting to mix any other actual method with an override will result in an error.

One place where our adherence to standard response codes might trip you up: if you receive a [204 No Content](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html), there will be no body content to parse. This is most likely to happen with DELETE requests and could lead to trouble if your JSON parser doesn't handle empty responses gracefully.

####Self-describing representations of resources
We use [JSON Schema](http://json-schema.org/) to describe each representation, and every response contains a [LINK header](http://json-schema.org/latest/json-schema-core.html#anchor35) pointing to the schema document that describes it. Furthermore, the schemas contain validation and type information to facilitate error-checking your own requests and automatically generating wrapper libraries and documentation.

All JSON Schema for v3.0 is located at [https://us1.api.mailchimp.com/schema/3.0/](https://us1.api.mailchimp.com/schema/3.0/).

####Fully discoverable
The entirety of the API can be traversed by starting with the root and following hypermedia links presented in the resource representations returned by each successive call. This includes descending into sub-resources and creating or editing resources. This technique is often referred to as [HATEOAS](http://en.wikipedia.org/wiki/HATEOAS) – Hypermedia As The Engine Of Application State. That said, we don't expect users to traverse the API to make calls, and we consider the resource end-points and URL conventions to be a part of the contract that a particular version of the API advertises. HATEOAS serves, primarily, as a way to improve the experience of developers learning the MailChimp API for the first time.

###Ways we deviate from REST
####Verbs still used, if sparingly
There are still places where moving entirely from verbs to nouns would be confusing. The most clear example is _campaign send_. One RESTful option would be a boolean "sent" property on an object. "Sending" would consist of a PATCH call setting "sent" = true. This can get messy, as we then have to explain in documentation that it is okay to set "sent" to “true,” but once it has been set to "true" it cannot be changed back to "false.” It also makes it easier to send a campaign accidentally and could be potentially confusing for campaigns in a "sending" state. Another RESTful alternative would be for each campaign to have a sub-resource that can be created (POST to the /campaign/id/sends endpoint, for example). This conflicts with "sends”—meaning individual emails to users—and it might suggest that more than one send can be made on a campaign.

What's actually happening is that we're trying to shoe-horn a purely RPC action into a REST framework. Rather than try to fake it, we chose to break from REST. To send a campaign, the user will send a POST request to `/campaigns/<campaign_id>/actions/send`. All action endpoints are namespaced in this way, in accordance with [this suggestion](https://github.com/interagent/http-api-design).

####No specific MIME types for individual representations
It is typically recommended that companies use their own custom MIME type rather than the generic JSON type. At this time, we have not changed from the generic JSON content type, as the benefits to that seem somewhat more theoretical than practical.
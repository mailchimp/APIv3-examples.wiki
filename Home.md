#Introduction

Version 3.0 of the MailChimp API is a departure from previous iterations, and as such, was constructed wholly from scratch.  MailChimp API v3.0 adheres mostly to [REST standards](https://github.com/mailchimp/APIv3-examples/wiki/What-is-REST) with a few exceptions (which will be discussed later).  The generic format for API v3.0 endpoints is:

`https://<dc>.api.mailchimp.com/3.0/`

The `<dc>` portion of the URL corresponds to the datacenter for the account (see: [Authentication](#)).

The root directory contains a mapping of all available API v3.0 resources and their associated subresources.  Each resource is typically broken down into a `resource/<id>` format, with subresources following suit.  For instance, if you were looking for information about list, generally, you'd make a request to `https://<dc>.api.mailchimp.com/3.0/lists`, which would return a collection of the 10 most recent campaigns created in the account.

For accessing an individual list, you'd make a request to `https://<dc>.api.mailchimp.com/3.0/lists/<list_id>`.

##Only JSON
For version 3.0, we will only be supporting JSON data serialization.  All POST/PUT requests require a valid JSON object for the body.

##Supported HTTP verbs
MailChimp API v3.0 supports the following HTTP verbs:

|----|								 |
|GET | Used for retrieving resources.|
|----|								 |
|PUT | Used for updating resources with partial JSON data. For instance, a Campaign resource has title and body attributes. A PUT request may accept one or more of the attributes to update the resource.  For more information about this deviation from REST standards, see [PUT vs. PATCH](https://github.com/mailchimp/APIv3-examples/wiki/What-is-REST%3F#put-vs-patch).|
|----|								 |
|POST|	 Used for creating resources.|
|----|								 |
|DELETE| Used for deleting resources.|
|----|								 |

Not all endpoints will support all HTTP methods.  For example, reports cannot be modified and, as such, only `GET` requests are supported for those endpoints.  Each endpoint's JSON schema will dictate which HTTP methods are available in the [LINK header](https://github.com/mailchimp/APIv3-examples/wiki/What-is-REST%3F#self-describing).

Typically, collections allow new instances to be created with a `POST` request, while individual instances can be modified or deleted with a `PUT` or `DELETE` request, respectively.

##Batch opetations
`TODO: Not yet implemented`

##Actions
`TODO: Not yet implemented`
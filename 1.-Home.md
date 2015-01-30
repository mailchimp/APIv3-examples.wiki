##Introduction

Version 3.0 of the MailChimp API is a departure from previous iterations, and as such, was constructed wholly from scratch.  MailChimp API v3.0 adheres mostly to [REST standards](https://github.com/mailchimp/APIv3-examples/wiki/2.-What-is-REST) with a few exceptions (which will be discussed later).  The generic format for API v3.0 endpoints is:

`https://<dc>.api.mailchimp.com/3.0/`

The `<dc>` portion of the URL corresponds to the datacenter for the account (see: [Authentication](https://github.com/mailchimp/APIv3-examples/wiki/3.-Authentication)).

##Resources
The root directory contains a mapping of all available API v3.0 resources and their associated subresources.  Each resource is typically broken down into a `resource/<id>` format, with subresources following suit.  For instance, if you were looking for information about lists, you'd generally make a request to `https://<dc>.api.mailchimp.com/3.0/lists`, which would return a collection of the 10 most recent lists created in the account.

For accessing an individual list, you'd make a request to `https://<dc>.api.mailchimp.com/3.0/lists/<list_id>`.

Each resource will contain a links header which will display all available interactions and subresources.  Using the 

###Only JSON
For version 3.0, we will only be supporting JSON data serialization.  All POST/PATCH requests require a valid JSON object for the body.

###Supported HTTP verbs
MailChimp API v3.0 supports the following HTTP verbs:

**GET** -- Used for retrieving resources.

**PATCH** -- Used for updating resources with partial JSON data. A Campaign resource, for example, has title and subject line attributes. A `PATCH` request may accept one or more of the attributes to update the resource.

**POST** -- Used for creating resources.

**DELETE** -- Used for deleting resources.

Not all endpoints will support all HTTP methods.  For example, reports cannot be modified and, as such, only `GET` requests are supported for those endpoints.  Each endpoint's JSON schema will dictate which HTTP methods are available in the [LINK header](https://github.com/mailchimp/APIv3-examples/wiki/2.-What-is-REST%3F#self-describing).

Typically, collections allow new instances to be created with a `POST` request, while individual instances can be modified or deleted with a `PATCH` or `DELETE` request, respectively.

###Batch operations
`TODO: Not yet implemented`

In previous versions of the API, we offered specific batch methods for processing list members in bulk. Version 3.0 allows users to pass an array of objects to a collection resource without the need for a specific method or syntax. Batch methods are available on most collections and will be noted with the specific documentation when they are unavailable.

By making a `PATCH` request to the `/campaigns` endpoint with an array of campaign objects, you are allowed to create multiple campaigns at the same time.  This is convenient for testing content or sending to specific segments of your list.

In the same way, subscribers can be added in bulk with a `PATCH` request to the `/lists/<id>/members` endpoint.

###Actions
`TODO: Not yet implemented`

While the MailChimp API is based on REST, there are a few key ways where the available HTTP methods don't fit in with the way MailChimp behaves.  These actions are typically verbs such as "send" or "share."  To send a campaign REST-fully, a user would probably make a `PATCH` request to the campaign resource, toggling an `is_sent` property from `false` to `true`.  However, there are various states and edge cases where this would simply not work.

Instead, we've grouped any non-RESTful methods into their own "actions" endpoint.  Actions work by having the user make a `POST` request to an action endpoint.  As an example, sending a campaign with the ID of `abc123` would require a `POST` request to `/campaigns/abc123/actions/send`.

All resource actions are listed under the documentation for the individual resource.
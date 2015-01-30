Some resources will accept query parameters to modify the API response.  These query parameters can change the length, structure, and actual content of the API's return.

##Partial responses
For some requests, the full response according to the JSON Schema will not be needed.  In these instances, you can limit the return from the API by specifying which fields we should explicitly return in the body.  This can be done by adding a `fields` query parameter to the end of the URL.  Values are written as `{object}.{property}` and multiple values are comma-separated.

If, for example, you only wanted to return list names and list IDs from the lists endpoint, you'd make a GET request to `/lists?fields=lists.name,lists.id`.  That endpoint will return the following:

```json
{
	"lists": [
		{
			"id": "c0840b060d",
			"name": "List Name #1"
		},
		{
			"id": "d73ea1b268",
            "name": "List Name #2"
        },
		{
			"id": "d366f0070e",
			"name": "List Name #3"
		}
	]
}
```

Resource properties that are also JSON objects may contain multi-part fieldnames. As an example, returning _only_ the company name for a lists collection requires a GET request to `/lists?fields=lists.contact.company`. 

```json
{
	"lists":[
		{
			"contact":{
				"company":"MailChimp"
			}
		},
		{
			"contact":{
				"company":"MailChimp"
			}
		},
		{
			"contact":{
				"company":"MailChimp"
			}
		}
	]
}
```

Limiting field selections to just required fields can help speed up the overall response time of the API and, in turn, simplify the process of parsing the return.

###Pagination
Pagination was one of the things we sought to improve and standardize with v3.0 of the MailChimp API.  In previous versions, there was a lack of consistency where some methods that allowed for pagination based on `start` and `limit` parameters, and others that allowed pagination based on `count` and `offset`.  With v3.0, we've standardized pagination to use the parameters `count` and `offset` across all collection resources.

By default, all collections return the first 10 instances of a resource.  The `count` parameter only accepts non-negative, whole numbers with no current ceiling as to how many instances can be returned with a single request.  However, the more instances returned, the longer the response can take.

The `offset` parameter acts as a paging option, starting with an offset of 0 and moving upward in increments of 1, providing `$count` results from the `$offset` position.  For example, a list with 1,000 members may have a `count` value of 50 and an `offset` value of 100.  This will return members 101 - 151.  A `count` value of 50 with an `offset` of 1 will return subscriber 2-51.

Choosing an `offset` that is outside of the range of available items will result in an empty API response.

###Order
`TODO: Not yet implemented`

###Filtering
`TODO: Not yet implemented`
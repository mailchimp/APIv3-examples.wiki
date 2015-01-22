#Partial responses
Some instances will accept query parameters to modify the API response.

##Field selection
For some requests, the full response according to the JSON Schema will not be needed.  In these instances, you can limit the return from the API by specifying which fields we should explictly return in the body.  This can be done by adding the query parameter`fields=` to the end of your URL.  Values are written as `{object}.{property}` and multiple values are comma-separated.

For instance, if you only wanted to return list names and list ids from the lists endpoint, you'd make a GET request to `/lists?fields=lists.name,lists.id`.  That endpoint will return the following:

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

Resource properties that are also JOSN objects may contain multi-part fieldnames.  For instance, returning just the company name for a lists collection requires a GET request to `/lists?fields=lists.contact.company`, which will return the following:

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

##Pagination
Pagination was one of the things we sought to improve and standardize with v3.0 of the MailChimp API.  In previous versions, there was a lack of consistency where some methods that allowed for pagination based on `start` and `limit` parameters and some that allowed pagination based on `count` and `offset`.  With v3.0 we've standardized pagination to use the parameters `count` and `offset` across all collection resources.

By default, all collections return the first 10 instances of a resource.  The `count` parameter only accepts non-negative, whole numbers with no current ceiling as to how many instances can be returned with a single request.  However, the more instances returned, the longer the response can take.

The `offset` parameter acts as a paging option, starting with an offset of 0 and moving upward.  If an offset is requested that it outside of the range of available instances, the return will be an empty collection.

##Order
`TODO: Not yet implemented`

##Filtering
`TODO: Not yet implemented`
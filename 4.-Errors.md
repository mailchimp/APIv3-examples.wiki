#Errors
`TODO: Not yet complete`

Errors in the API will correspond with an appropriate response code.  Status codes that are of the 400-type typically indicate that the user can correct this issue.  For instance, a missing required parameter or having the wrong URL for the endpoint will both produce `4XX` responses.  When a 400 status code is returned, we expect that the request will be tried again once the issue has been corrected.

```json
{
	"type": "To Be Determined",
	"title": "API Key Missing",
	"status": 403,
	"detail": "API Key not found in your request.",
	"strict_validation": false
}
```

Any 500-type response code means that there is a systemic problem, and the user should not try again.  If you encounter a 500 error, please reach out to our API support team with the details about the call and the information in the response.

```json
{
	"type":"about:blank",
	"title":"Internal Server Error",
	"status":500,
	"detail":"A deep, internal error has occurred during the processing of your request. Please contact support.",
	"exception":"ee4ef483e8ddaac0133da637ad6a4526",
	"raw_error":null
}
```

`TODO: The below section is not yet implemented.`

##Forcing errors
As part of our API best practices, we recommend checking for errors, determining their type, and, when applicable, trying again with the corrected request.  However, generating errors just to test error checking is not an ideal workflow.  To reduce the amount of work needed, we accept a special error-producing header.  Within the header, the user sets the specific response code they want to receive.  When the request is sent to the API, regardless of the body content, we'll return the given error.
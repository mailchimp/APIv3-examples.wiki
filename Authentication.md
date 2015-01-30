##Authentication
We provide a valid, signed certificate for all API methods. Those manually coding Submit URLs can simply change the http to https in the URL (make sure your connection library supports HTTPS!).

In previous versions of the MailChimp API, authentication could be passed as a query parameter in the URL. For v3.0, all authentication needs to be included in the `Authorization` header. API keys and OAuth2 tokens will both work with the following format:

`Authorization: apikey YOUR-API-KEY`

Individual user authentication is still datacenter-based, so each API endpoint accessed will need to use the URL specific to your datacenter.  For example, if the last part of your API key is `us6`, all API endpoints for your account will reside at `https://us6.api.mailchimp.com/3.0/`.

###What about testing in the browser?
Some developers feel most comfortable exploring an API by browser. Because of that, we do allow you to pass your API Key in the querystring as an `apikey` parameter. This only works for GET requests, however, and we don't recommend this method for your production systems. 

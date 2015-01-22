#Authentication
`TODO: HTTPS is not currently required, but probably should be.`

We provide a valid, signed certificate for all API methods. Those manually coding Submit URLs can simply change the http to https in the URL (make sure your connection library supports HTTPS!).

In previous versions of the MailChimp API, authentication could be passed as a query parameter in the URL.  For v3.0, all authentication needs to be included in the `Authorization` header.  API keys and OAuth2 tokens will both work with the following format:

`Authorization: apikey YOUR-API-KEY`

Individual user authentication is still datacenter-based, so each API endpoint accessed will need to use the URL specific to your datacenter.  For instance, if the last part of your API key is `us6`, all API endpoints for your account will reside at `https://us6.api.mailchimp.com/3.0/`.
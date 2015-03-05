##New Features Planned for v3.0
There are three future milestones planned for version 3.0. Public beta, API launch, and at least one post-launch release. We hope to kick off the public beta near the beginning of March and launch sometime in April. We haven't set any dates for our post-launch release.

###Identifying your Subscribers
If you found v2.0's email ID, list email ID, and email address options frustrating, v3.0 will be a breath of fresh air. Throughout v3, anytime you need to reference a list subscriber, you'll do that with the MD5 Hash of their email address. Checking to see if a user is subscribed to a list is as simple as making a call like this and then interpreting the results: 
 
`GET /lists/<list_id>/members/<md5_hash_of_email>`

**Estimated Timeline:** Already live in v3.0


###The API Playground
The API Playground is a web-interface that allows you to explore the API by making actual calls and seeing the responses. You can visit the playground by going to 

`https://<dc>.api.mailchimp.com/playground/`

The `<dc>` portion of the URL corresponds to the datacenter for the account (see: [[Authentication]]).

**Estimated Timeline:** Basic GET requests are working right now. Over the coming weeks we'll be adding the ability to filter, sort, and paginate GET requests as well as allowing you to create, edit, and delete resources.

###Automations
**Estimated Timeline:** Public Beta

###Drag & Drop Campaigns
**Estimated Timeline:** Read is working now. Rearranging and deleting blocks will be finished by the public beta. A limited ability to add content will be working by launch. Full control will come in a release after launch. 

###List Creation
**Estimated Timeline:** Already in v3.0!

###Full access to the file manager, including uploads
**Estimated Timeline:** Launch

###Asynchronous Batch Operations
**Estimated Timeline:** Post-Launch

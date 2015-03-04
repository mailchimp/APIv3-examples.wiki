The MailChimp API Playground is a way to explore v3.0 of the API without writing a line of code or reading a word of documentation. The playground is a client for the API that allows you to see, with your own data, what resources are available and what data the responses to those calls have in them. You find the playground at:

`https://<dc>.api.mailchimp.com/playground`

The `<dc>` portion of the URL corresponds to the datacenter for the account (see: [[Authentication]]).

**Note:** The Playground will remember your place if you leave and return, so it's best not to use it on a shared or public computer.

### Getting Started  

You'll need to get a working [API key](https://admin.mailchimp.com/account/api-key-popup) to use the playground. Once you have that, visit the URL above, enter your API key, and press Go! 

If the API key was valid and the call succeeded, you'll see the root level resources that are available. Clicking on any of those will make a corresponding GET request and display the results. The resulting page (and all playground pages other than the root) has three tabs.

"Details" is the first tab, and displays the returned data in an format convenient for browsing. You'll either see a list of links to individual resources (click them to make another GET call) or the data from an individual resource, depending on the call. Drop-down boxes allow you to view sub-resources, like subscribers on one of your lists, and take other actions on that resource.

The "Request" and "Response" tabs show you the raw data sent and received for the current call.

### Call History

As you make calls, they are added to the history, which you'll find in the top right corner in a dropdown.  From this menu, you'll be able to scroll through and go back to old calls you've made, along with deleting one or all of your history items and logging out.  You need to log out if you want to change API keys.

### Existing Functionality and Future Plans

Currently, only GET calls are supported. POST, PATCH, and DELETE calls will be added as the beta rolls on. 
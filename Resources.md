Below is a list of the resources that have been completed and the HTTP Verbs (See, [[What is REST?]]) that they support. More resources are coming over the course of the beta -- version 3.0 will contain all of the features of v2.0 and then some. 

The structure below may not be comprehensive and is intended mostly to give you an idea of the shape of the API. The [[API schema documents|JSON Schema]] will have more detailed information.

 - **API Root** `GET /3.0/`  
   This resource is nothing more than links to other resources available through the API.
     - **Templates** `GET /3.0/templates`  
       A collection of all of an account's available templates.
         - **Template Instance** `GET or PATCH or DELETE /3.0/templates/{id}`  
           Details about an individual template.
             - **Template Content** `GET or PATCH /3.0/templates/{template_id}/content`  
               The raw HTML from the template.
     - **Tracked Conversations** `GET /3.0/conversations`  
       A collection of this account's tracked conversations. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
         - **Conversation** `GET /3.0/conversations/{id}`  
           Details about an individual conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
             - **Subscriber List** `GET or PATCH or DELETE /3.0/lists/{id}`  
               Details of an individual subscriber list. Lists contain subscribers who have opted-in to receive correspondence from you or your organization.
                 - **Email Clients** `GET /3.0/lists/{list_id}/clients`  
                   Top email clients used, as measured by their user-agent string
                 - **Interest Groupings** `GET or POST /3.0/lists/{list_id}/interest-groupings`  
                   Interest groupings are used to categorize a list's subscribers based on their interests or preferences
                     - **Interest Groupings** `GET or PATCH or DELETE /3.0/lists/{list_id}/interest-groupings/{id}`  
                       Interest groupings are used to categorize a list's subscribers based on their interests or preferences
                         - **Interest Groups** `GET or POST /3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups`  
                           Interest groups are individual categories that list subscribers can be assigned to based on their interests or preferences
                             - **Interest Group** `GET or PATCH or DELETE /3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups/{group_id}`  
                               Interest groups are individual categories that list subscribers can be assigned to based on their interests or preferences
                 - **Collection of Merge Fields** `GET or POST /3.0/lists/{list_id}/merge-fields`
                     - **Merge Field** `GET or PATCH or DELETE /3.0/lists/{list_id}/merge-fields/{merge_id}`
                 - **Collection of Segments** `GET or POST /3.0/lists/{list_id}/segments`
                     - **List** `GET or PATCH or DELETE /3.0/lists/{list_id}/segments/{id}`
                         - **Collection of a List's Members** `GET or POST /3.0/lists/{list_id}/segments/{segment_id}/members`
                 - **Growth History** `GET /3.0/lists/{list_id}/growth-history`  
                   A month-by-month accounting of this list's growth
                     - **Growth History** `GET /3.0/lists/{list_id}/growth-history/{month}`
                 - **List Members** `GET or POST /3.0/lists/{list_id}/members`  
                   Indivuals who are or have been subscribed to this list
                     - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                       Indivuals who are or have been subscribed to this list
                         - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                         - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                         - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                             - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
                 - **List Activity** `GET /3.0/lists/{list_id}/activity`  
                   Up to the previous 180 days of daily detailed aggregated activity stats for a given list. Does not include AutoResponder or Automation activity.
                 - **Abuse Complaints** `GET /3.0/lists/{list_id}/abuse-reports`  
                   A collection of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
                     - **Abuse Complaint** `GET /3.0/lists/{list_id}/abuse-reports/{id}`  
                       Details of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
             - **Collection of Conversation Messages** `GET or POST /3.0/conversations/{conversation_id}/messages`  
               Messages from a specific conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
                 - **Conversation Message** `GET /3.0/conversations/{conversation_id}/messages/{id}`  
                   An individual message within a conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
             - **Campaign** `GET or DELETE /3.0/campaigns/{id}`  
               A summary of an individual campaign's settings and content.
                 - **Campaign Content** `GET /3.0/campaigns/{campaign_id}/content`  
                   An individual, editable content area within a campaign.
                 - **Campaign Reports** `GET or POST /3.0/campaigns/{campaign_id}/feedback`  
                   A summary of the comment feedback for a given campaign.
                     - **Campaign Feedback** `GET or PATCH or DELETE /3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                       An individual item of campaign feedback.
     - **E-Commerce** `GET /3.0/ecomm`  
       This resource serves as a namespace for ecommerce-related resources.
         - **Ecomm360 Stores** `GET /3.0/ecomm/stores`  
           A collection of this account's ecommerce stores.
             - **Ecommerce Store** `GET /3.0/ecomm/orders/{id}`  
               Details about an individual ecommerce store.
         - **Ecomm360 Orders** `GET /3.0/ecomm/orders`  
           A collection of this account's ecommerce orders.
             - **Ecommerce Order** `GET /3.0/ecomm/orders/{id}`  
               Details about an individual ecommerce order.
     - **Campaign Reports** `GET /3.0/reports`  
       A collection of reports for sent campaigns.
         - **Campaign Report** `GET /3.0/reports/{id}`  
           Report details about a sent campaign.
             - **Campaign** `GET or DELETE /3.0/campaigns/{id}`  
               A summary of an individual campaign's settings and content.
                 - **Campaign Content** `GET /3.0/campaigns/{campaign_id}/content`  
                   An individual, editable content area within a campaign.
                 - **Campaign Reports** `GET or POST /3.0/campaigns/{campaign_id}/feedback`  
                   A summary of the comment feedback for a given campaign.
                     - **Campaign Feedback** `GET or PATCH or DELETE /3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                       An individual item of campaign feedback.
             - **Eepurl Activity** `GET /3.0/reports/{campaign_id}/eepurl`  
               A summary of the social activity for the campaign's URL.
             - **Campaign Advice Report** `GET /3.0/reports/{campaign_id}/advice`  
               A collection of feedback based on a campaign's stats.
             - **Open Locations** `GET /3.0/reports/{campaign_id}/locations`  
               The top open locations for a specific campaign. [Open location instances are not individually addressable]
             - **Abuse Complaints** `GET /3.0/reports/{campaign_id}/abuse-reports`  
               A collection fo abuse complaints for a specific campaign. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
                 - **Abuse Complaints** `GET /3.0/reports/{campaign_id}/abuse-reports/{id}`
             - **Click Detail Report** `GET /3.0/reports/{campaign_id}/click-details`  
               A collection of URLs included in the campaign, each with their own specific ID.
                 - **Click Detail Report** `GET /3.0/reports/{campaign_id}/click-details/{id}`
                     - **Campaign** `GET or DELETE /3.0/campaigns/{id}`  
                       A summary of an individual campaign's settings and content.
                         - **Campaign Content** `GET /3.0/campaigns/{campaign_id}/content`  
                           An individual, editable content area within a campaign.
                         - **Campaign Reports** `GET or POST /3.0/campaigns/{campaign_id}/feedback`  
                           A summary of the comment feedback for a given campaign.
                             - **Campaign Feedback** `GET or PATCH or DELETE /3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                               An individual item of campaign feedback.
                     - **Click Detail Members** `GET /3.0/reports/{campaign_id}/click-details/{url_id}/members`  
                       A collection of members who clicked on a specific link within a campaign.
                         - **Click Detail Member** `GET /3.0/reports/{campaign_id}/click-details/{url_id}/members/{email_id}`  
                           An instance representing a single list subscriber who clicked on a link in a campaign.
                             - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                               Indivuals who are or have been subscribed to this list
                                 - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                                 - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                                 - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                                   The last 50 member events for a list.
                                 - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                                     - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
             - **Email Activity** `GET /3.0/reports/{campaign_id}/email-activity`  
               A collection of subscribers' activity within a specific campaign.
                 - **Email Activity** `GET /3.0/reports/{campaign_id}/email-activity/{email_id}`  
                   A summary of a member's interaction with a given campaign.  Includes opens, clicks, and bounces.
                     - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                       Indivuals who are or have been subscribed to this list
                         - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                         - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                         - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                             - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
             - **Unsubscribes** `GET /3.0/reports/{campaign_id}/unsubscribed`  
               A collection of members who have unsubscribed from the campaign.
                 - **Unsubscribes** `GET /3.0/reports/{campaign_id}/unsubscribed/{email_id}`
                     - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                       Indivuals who are or have been subscribed to this list
                         - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                         - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                         - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                             - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
             - **Domain Performance** `GET /3.0/reports/{campaign_id}/domain-performance`  
               The stats for the top-performing email domains for a campaign.
             - **Sent-To** `GET /3.0/reports/{campaign_id}/sent-to`  
               A collection of subscribers who were sent a campaign.
                 - **Sent To** `GET /3.0/reports/{campaign_id}/sent-to/{email_id}`
                     - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                       Indivuals who are or have been subscribed to this list
                         - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                         - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                         - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                             - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
     - **Campaign Reports** `GET or POST /3.0/campaigns`  
       A summary of the campaigns within an account.
         - **Campaign** `GET or DELETE /3.0/campaigns/{id}`  
           A summary of an individual campaign's settings and content.
             - **Campaign Content** `GET /3.0/campaigns/{campaign_id}/content`  
               An individual, editable content area within a campaign.
             - **Campaign Reports** `GET or POST /3.0/campaigns/{campaign_id}/feedback`  
               A summary of the comment feedback for a given campaign.
                 - **Campaign Feedback** `GET or PATCH or DELETE /3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                   An individual item of campaign feedback.
     - **Subscriber Lists** `GET or POST /3.0/lists`  
       A collection of subscriber lists associated with this account. Lists contain subscribers who have opted-in to receive correspondence from you or your organization.
         - **Subscriber List** `GET or PATCH or DELETE /3.0/lists/{id}`  
           Details of an individual subscriber list. Lists contain subscribers who have opted-in to receive correspondence from you or your organization.
             - **Email Clients** `GET /3.0/lists/{list_id}/clients`  
               Top email clients used, as measured by their user-agent string
             - **Interest Groupings** `GET or POST /3.0/lists/{list_id}/interest-groupings`  
               Interest groupings are used to categorize a list's subscribers based on their interests or preferences
                 - **Interest Groupings** `GET or PATCH or DELETE /3.0/lists/{list_id}/interest-groupings/{id}`  
                   Interest groupings are used to categorize a list's subscribers based on their interests or preferences
                     - **Interest Groups** `GET or POST /3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups`  
                       Interest groups are individual categories that list subscribers can be assigned to based on their interests or preferences
                         - **Interest Group** `GET or PATCH or DELETE /3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups/{group_id}`  
                           Interest groups are individual categories that list subscribers can be assigned to based on their interests or preferences
             - **Collection of Merge Fields** `GET or POST /3.0/lists/{list_id}/merge-fields`
                 - **Merge Field** `GET or PATCH or DELETE /3.0/lists/{list_id}/merge-fields/{merge_id}`
             - **Collection of Segments** `GET or POST /3.0/lists/{list_id}/segments`
                 - **List** `GET or PATCH or DELETE /3.0/lists/{list_id}/segments/{id}`
                     - **Collection of a List's Members** `GET or POST /3.0/lists/{list_id}/segments/{segment_id}/members`
             - **Growth History** `GET /3.0/lists/{list_id}/growth-history`  
               A month-by-month accounting of this list's growth
                 - **Growth History** `GET /3.0/lists/{list_id}/growth-history/{month}`
             - **List Members** `GET or POST /3.0/lists/{list_id}/members`  
               Indivuals who are or have been subscribed to this list
                 - **List Members** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{id}`  
                   Indivuals who are or have been subscribed to this list
                     - **Collection of Ecommerce Orders** `GET /3.0/lists/{list_id}/members/{email_id}/ecomm`
                     - **Collection of Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/goals`
                     - **Member Activity Events** `GET /3.0/lists/{list_id}/members/{email_id}/activity`  
                       The last 50 member events for a list.
                     - **Collection of Notes** `GET or POST /3.0/lists/{list_id}/members/{email_id}/notes`
                         - **Member Notes** `GET or PATCH or DELETE /3.0/lists/{list_id}/members/{email_id}/notes/{id}`
             - **List Activity** `GET /3.0/lists/{list_id}/activity`  
               Up to the previous 180 days of daily detailed aggregated activity stats for a given list. Does not include AutoResponder or Automation activity.
             - **Abuse Complaints** `GET /3.0/lists/{list_id}/abuse-reports`  
               A collection of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
                 - **Abuse Complaint** `GET /3.0/lists/{list_id}/abuse-reports/{id}`  
                   Details of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
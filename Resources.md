Below is a list of the resources that have been completed and the HTTP Verbs (See, [[What is REST?]]) that they support. More resources are coming over the course of the beta -- version 3.0 will contain all of the features of v2.0 and then some. 

The structure below may not be comprehensive and is intended mostly to give you an idea of the shape of the API. The [[API schema documents|JSON Schema]] will have more detailed information.

 - **API Root** `GET https://dev.api.mailchimp.com/3.0/`  
   This resource is nothing more than links to other resources available through the API.
     - **Templates** `GET https://dev.api.mailchimp.com/3.0/templates`  
       A list an account's available templates.
         - **Template Instance** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/templates/{id}`  
           Information about a specific template.
             - **Template Content** `GET or PATCH https://dev.api.mailchimp.com/3.0/templates/{template_id}/content`  
               The raw HTML from the template.
     - **Tracked Conversations** `GET https://dev.api.mailchimp.com/3.0/conversations`  
       A collection of this account's tracked conversations. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
         - **Conversation** `GET https://dev.api.mailchimp.com/3.0/conversations/{id}`  
           Details about an individual conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
             - **Subscriber List** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{id}`  
               Information about a specific list.
                 - **Email Clients** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/clients`  
                   Top email clients used, as measured by their user-agent string
                 - **Interest Groupings** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings`  
                   Interest groupings are used to categorize a list's subscribers based on their interests and preferences. These correspond to Group Titles in a list.
                     - **Interest Groupings** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{id}`  
                       Interest groupings are used to categorize a list's subscribers based on their interests or preferences.
                         - **Interest Groups** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups`  
                           Interest groups are categories, or Group Names, that list subscribers can be assigned to based on their interests or preferences.
                             - **Interest Group** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups/{group_id}`  
                               Interest groups are categories, or Group Names, that list subscribers can be assigned to based on their interests or preferences.
                 - **Collection of Merge Fields** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/merge-fields`  
                   The merge field (formerly merge vars) for a given list. These correspond to merge fields in MailChimp's lists and subscriber profiles.
                     - **Merge Field** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/merge-fields/{merge_id}`  
                       A merge field (formerly merge vars) for a specific list. These correspond to merge fields in MailChimp's lists and subscriber profiles.
                 - **Collection of Segments** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments`  
                   A list of available segments.
                     - **List** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments/{id}`  
                       Information about a specific segment.
                         - **Collection of a List's Members** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments/{segment_id}/members`  
                           A list of individuals who are currently or have been prevoiusly subscribed to a specific list and assigned to a specific segment, including members who have bounced or unsubscribed.
                 - **Growth History** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/growth-history`  
                   A month-by-month summary of a specific list's growth activity.
                     - **Growth History** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/growth-history/{month}`  
                       A summary of a specific list's  growth activity for a specific month and year.
                 - **List Members** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members`  
                   Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                     - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                       Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                         - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                           A list of ecommerce orders associated with this member and list.
                         - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                           The last 50 Goal events for a member on a specific list.
                         - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                           The last 10 notes for a specific list member, based on date created.
                             - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                               A specific note for a specific member.
                 - **List Activity** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/activity`  
                   Up to the previous 180 days of daily detailed aggregated activity stats for a given list. Does not include AutoResponder or Automation activity.
                 - **Abuse Complaints** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/abuse-reports`  
                   A collection of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
                     - **Abuse Complaint** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/abuse-reports/{id}`  
                       Details of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
             - **Collection of Conversation Messages** `GET or POST https://dev.api.mailchimp.com/3.0/conversations/{conversation_id}/messages`  
               Messages from a specific conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
                 - **Conversation Message** `GET https://dev.api.mailchimp.com/3.0/conversations/{conversation_id}/messages/{id}`  
                   An individual message within a conversation. Conversation tracking is a feature available to paid accounts that lets you view replies to your campaigns from inside your MailChimp account.
             - **Campaign** `GET or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{id}`  
               A summary of an individual campaign's settings and content.
                 - **Campaign Content** `GET https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/content`  
                   A specific, editable content area in a specific campaign.
                 - **Campaign Reports** `GET or POST https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback`  
                   A summary of the comment feedback for a specific campaign.
                     - **Campaign Feedback** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                       A specific feedback message from a specific campaign.
     - **E-Commerce** `GET https://dev.api.mailchimp.com/3.0/ecomm`  
       This resource serves as a namespace for ecommerce-related resources.
         - **Ecomm360 Stores** `GET https://dev.api.mailchimp.com/3.0/ecomm/stores`  
           A list of an account's e-commerce stores.
             - **Ecommerce Store** `GET https://dev.api.mailchimp.com/3.0/ecomm/orders/{id}`  
               Information about an specific e-commerce store.
         - **Ecomm360 Orders** `GET https://dev.api.mailchimp.com/3.0/ecomm/orders`  
           A list of an account's e-commerce orders.
             - **Ecommerce Order** `GET https://dev.api.mailchimp.com/3.0/ecomm/orders/{id}`  
               Information about an specific e-commerce order.
     - **Campaign Reports** `GET https://dev.api.mailchimp.com/3.0/reports`  
       A list of reports containing campaigns marked as Sent.
         - **Campaign Report** `GET https://dev.api.mailchimp.com/3.0/reports/{id}`  
           Report details about a sent campaign.
             - **Campaign** `GET or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{id}`  
               A summary of an individual campaign's settings and content.
                 - **Campaign Content** `GET https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/content`  
                   A specific, editable content area in a specific campaign.
                 - **Campaign Reports** `GET or POST https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback`  
                   A summary of the comment feedback for a specific campaign.
                     - **Campaign Feedback** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                       A specific feedback message from a specific campaign.
             - **Eepurl Activity** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/eepurl`  
               A summary of social activity for the campaign, tracked by EepURL.
             - **Campaign Advice Report** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/advice`  
               A list of feedback based on a campaign's statistics.
             - **Open Locations** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/locations`  
               Top open locations for a specific campaign.
             - **Abuse Complaints** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/abuse-reports`  
               A list of abuse complaints for a specific list.
                 - **Abuse Complaints** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/abuse-reports/{id}`  
                   A specific abuse report associated with a specific campaign.
             - **Click Detail Report** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/click-details`  
               A list of URLs and unique IDs included in HTML and plain-text versions of a campaign.
                 - **Click Detail Report** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/click-details/{id}`
                     - **Campaign** `GET or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{id}`  
                       A summary of an individual campaign's settings and content.
                         - **Campaign Content** `GET https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/content`  
                           A specific, editable content area in a specific campaign.
                         - **Campaign Reports** `GET or POST https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback`  
                           A summary of the comment feedback for a specific campaign.
                             - **Campaign Feedback** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                               A specific feedback message from a specific campaign.
                     - **Click Detail Members** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/click-details/{url_id}/members`  
                       A collection of members who clicked on a specific link within a campaign.
                         - **Click Detail Member** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/click-details/{url_id}/members/{email_id}`  
                           A subscriber who clicked a specific URL in a specific campaign.
                             - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                               Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                                 - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                                   A list of ecommerce orders associated with this member and list.
                                 - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                                   The last 50 Goal events for a member on a specific list.
                                 - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                                   The last 50 member events for a list.
                                 - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                                   The last 10 notes for a specific list member, based on date created.
                                     - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                                       A specific note for a specific member.
             - **Email Activity** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/email-activity`  
               A list of member's subscriber activity in a specific campaign.
                 - **Email Activity** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/email-activity/{email_id}`  
                   A list of a member's subscriber activity in a specific campaign, including opens, clicks, and bounces.
                     - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                       Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                         - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                           A list of ecommerce orders associated with this member and list.
                         - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                           The last 50 Goal events for a member on a specific list.
                         - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                           The last 10 notes for a specific list member, based on date created.
                             - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                               A specific note for a specific member.
             - **Unsubscribes** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/unsubscribed`  
               A list of members who have unsubscribed from a specific campaign.
                 - **Unsubscribes** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/unsubscribed/{email_id}`  
                   A member who unsubscribed from a specific campaign.
                     - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                       Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                         - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                           A list of ecommerce orders associated with this member and list.
                         - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                           The last 50 Goal events for a member on a specific list.
                         - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                           The last 10 notes for a specific list member, based on date created.
                             - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                               A specific note for a specific member.
             - **Domain Performance** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/domain-performance`  
               Statistics for the top-performing email domains in a campaign.
             - **Sent-To** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/sent-to`  
               A list of subscribers who were sent a specific campaign.
                 - **Sent To** `GET https://dev.api.mailchimp.com/3.0/reports/{campaign_id}/sent-to/{email_id}`  
                   A subscriber's status for a specific campaign.
                     - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                       Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                         - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                           A list of ecommerce orders associated with this member and list.
                         - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                           The last 50 Goal events for a member on a specific list.
                         - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                           The last 50 member events for a list.
                         - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                           The last 10 notes for a specific list member, based on date created.
                             - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                               A specific note for a specific member.
     - **Campaign Reports** `GET or POST https://dev.api.mailchimp.com/3.0/campaigns`  
       A summary of the campaigns within an account.
         - **Campaign** `GET or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{id}`  
           A summary of an individual campaign's settings and content.
             - **Campaign Content** `GET https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/content`  
               A specific, editable content area in a specific campaign.
             - **Campaign Reports** `GET or POST https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback`  
               A summary of the comment feedback for a specific campaign.
                 - **Campaign Feedback** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/campaigns/{campaign_id}/feedback/{feedback_id}`  
                   A specific feedback message from a specific campaign.
     - **Subscriber Lists** `GET or POST https://dev.api.mailchimp.com/3.0/lists`  
       A collection of subscriber lists associated with this account. Lists contain subscribers who have opted-in to receive correspondence from you or your organization.
         - **Subscriber List** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{id}`  
           Information about a specific list.
             - **Email Clients** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/clients`  
               Top email clients used, as measured by their user-agent string
             - **Interest Groupings** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings`  
               Interest groupings are used to categorize a list's subscribers based on their interests and preferences. These correspond to Group Titles in a list.
                 - **Interest Groupings** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{id}`  
                   Interest groupings are used to categorize a list's subscribers based on their interests or preferences.
                     - **Interest Groups** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups`  
                       Interest groups are categories, or Group Names, that list subscribers can be assigned to based on their interests or preferences.
                         - **Interest Group** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/interest-groupings/{grouping_id}/groups/{group_id}`  
                           Interest groups are categories, or Group Names, that list subscribers can be assigned to based on their interests or preferences.
             - **Collection of Merge Fields** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/merge-fields`  
               The merge field (formerly merge vars) for a given list. These correspond to merge fields in MailChimp's lists and subscriber profiles.
                 - **Merge Field** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/merge-fields/{merge_id}`  
                   A merge field (formerly merge vars) for a specific list. These correspond to merge fields in MailChimp's lists and subscriber profiles.
             - **Collection of Segments** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments`  
               A list of available segments.
                 - **List** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments/{id}`  
                   Information about a specific segment.
                     - **Collection of a List's Members** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/segments/{segment_id}/members`  
                       A list of individuals who are currently or have been prevoiusly subscribed to a specific list and assigned to a specific segment, including members who have bounced or unsubscribed.
             - **Growth History** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/growth-history`  
               A month-by-month summary of a specific list's growth activity.
                 - **Growth History** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/growth-history/{month}`  
                   A summary of a specific list's  growth activity for a specific month and year.
             - **List Members** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members`  
               Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                 - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                   Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                     - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                       A list of ecommerce orders associated with this member and list.
                     - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                       The last 50 Goal events for a member on a specific list.
                     - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                       The last 50 member events for a list.
                     - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                       The last 10 notes for a specific list member, based on date created.
                         - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                           A specific note for a specific member.
             - **List Activity** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/activity`  
               Up to the previous 180 days of daily detailed aggregated activity stats for a given list. Does not include AutoResponder or Automation activity.
             - **Abuse Complaints** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/abuse-reports`  
               A collection of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
                 - **Abuse Complaint** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/abuse-reports/{id}`  
                   Details of abuse complaints for a specific list. An abuse complaint occurs when your recipient clicks to 'report spam' in their email program.
     - **Automations** `GET https://dev.api.mailchimp.com/3.0/automations`  
       A summary of the automations within an account.
         - **Automation Workflow** `GET or DELETE https://dev.api.mailchimp.com/3.0/automations/{id}`  
           A summary of an individual automation workflow's settings and content.
             - **Automation Emails** `GET https://dev.api.mailchimp.com/3.0/automations/{workflow_id}/emails`  
               A summary of the emails in an automation workflow.
                 - **Automation Workflow Email** `GET or DELETE https://dev.api.mailchimp.com/3.0/automations/{workflow_id}/emails/{id}`  
                   A summary of an individual automation workflow email's settings and content.
                     - **Campaign Content** `GET or PATCH https://dev.api.mailchimp.com/3.0/automations/{parent_campaign_id}/emails/{campaign_id}/content`  
                       An individual, editable content area within a campaign.
                     - **Automation Email Queue** `GET or POST https://dev.api.mailchimp.com/3.0/automations/{workflow_id}/emails/{email_id}/queue`  
                       A summary of the queue for an email in an automation workflow.
                         - **Subscriber in Automation Queue** `GET https://dev.api.mailchimp.com/3.0/automations/{workflow_id}/emails/{email_id}/queue/{id}`  
                           A summary of a subscriber in an automation email's queue.
                             - **List Members** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{id}`  
                               Individuals who are currently or have been previously suscribed to this list, including members who have bounced or unsubscribed.
                                 - **Collection of Ecommerce Orders** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/ecomm`  
                                   A list of ecommerce orders associated with this member and list.
                                 - **Collection of Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/goals`  
                                   The last 50 Goal events for a member on a specific list.
                                 - **Member Activity Events** `GET https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/activity`  
                                   The last 50 member events for a list.
                                 - **Collection of Notes** `GET or POST https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes`  
                                   The last 10 notes for a specific list member, based on date created.
                                     - **Member Notes** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/lists/{list_id}/members/{email_id}/notes/{id}`  
                                       A specific note for a specific member.
     - **File Manager** `GET https://dev.api.mailchimp.com/3.0/ecomm`  
       This resource serves as a namespace for file-manager-related resources.
         - **Gallery Folders** `GET or POST https://dev.api.mailchimp.com/3.0/file-manager/folders`  
           A listing of all avaialable folders within an account's gallery.
             - **Gallery Folder** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/file-manager/folders/{id}`  
               An individual folder listed in an account's gallery.
         - **Gallery** `GET or POST https://dev.api.mailchimp.com/3.0/file-manager/files`  
           A listing of all avaialable images and files within an account's gallery.
             - **Gallery File** `GET or PATCH or DELETE https://dev.api.mailchimp.com/3.0/file-manager/files/{id}`  
               An individual file listed in an account's gallery.
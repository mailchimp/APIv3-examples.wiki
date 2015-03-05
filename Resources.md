Below is a list of the resources that have been completed and the HTTP Verbs (See, [[What is REST?]]) that they support. More resources are coming over the course of the beta -- version 3.0 will contain all of the features of v2.0 and then some. 

The structure below may not be comprehensive and is intended mostly to give you an idea of the shape of the API. The [[API schema documents|JSON Schema]] will have more detailed information.

## Lists
- /lists/ -- `GET`, `POST`
- /lists/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/abuse-reports/ -- `GET`, `POST`
    - /lists/{list_id}/abuse-reports/{id} -- `GET`, `DELETE`
    - /lists/{list_id}/activity/ -- `GET`
    - /lists/{list_id}/clients/ -- `GET`
    - /lists/{list_id}/growth-history/ -- `GET`
    - /lists/{list_id}/growth-history/{month} -- `GET`
    - /lists/{list_id}/interest-groupings/ -- `GET`, `POST`
    - /lists/{list_id}/interest-groupings/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/interest-groupings/{grouping_id}/groups/ -- `GET`, `POST`
    - /lists/{list_id}/interest-groupings/{grouping_id}/groups/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/members/ -- `GET`, `POST`
    - /lists/{list_id}/members/{email_hash} -- `GET`, `PATCH`, `DELETE`
        - /lists/{list_id}/members/{email_hash}/activity -- `GET`
        - /lists/{list_id}/members/{email_hash}/ecomm -- `GET`
        - /lists/{list_id}/members/{email_hash}/ecomm/{id} -- `GET`
        - /lists/{list_id}/members/{email_hash}/goals -- `GET`
        - /lists/{list_id}/members/{email_hash}/notes -- `GET`, `POST`
        - /lists/{list_id}/members/{email_hash}/notes/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/merge-vars/ -- `GET`, `POST`
    - /lists/{list_id}/merge-vars/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/segments/ -- `GET`, `POST`
    - /lists/{list_id}/segments/{id} -- `GET`, `PATCH`, `DELETE`
    - /lists/{list_id}/actions/reset -- `POST`

## Conversations
- /conversations/ -- `GET`
- /conversations/{id} -- `GET`
    - /conversations/{conversation_id}/messages/ -- `GET`
    - /conversations/{conversation_id}/messages/{id} -- `GET`

## Reports
- /reports/ -- `GET`
- /reports/{id} -- `GET`
    - /reports/{campign_id}/abuse-reports/ -- `GET`
    - /reports/{campaign_id}/abuse-reports/{id} -- `GET`
    - /reports/{campaign_id}/advice/ -- `GET`
    - /reports/{campaign_id}/click-details/ -- `GET`
    - /reports/{campaign_id}/click-details/{id} -- `GET`
        - /reports/{campaign_id}/click-details/{url_id}/members/ -- `GET`
        - /reports/{campaign_id}/click-details/{url_id}/members/{hash} -- `GET`
    - /reports/{campaign_id}/locations/ -- `GET`
    - /reports/{campaign_id}/sent-to/ -- `GET`
    - /reports/{campaign_id}/sent-to/{id} -- `GET`
    - /reports/{campaign_id}/unsubscribed/ -- `GET`
    - /reports/{campaign_id}/unsubscribed/{id} -- `GET`
    - /reports/{campaign_id}/email-activity/ -- `GET`
    - /reports/{campaign_id}/email-activity/{id} -- `GET`
    - /reports/{campaign_id}/eepurl/ -- `GET`
    - /reports/{campaign_id}/domain-performance/ -- `GET`
    - /reports/{campaign_id}/ecomm/ -- `GET`
    - /reports/{campaign_id}/ecomm/{id} -- `GET`

## Campaigns
- /campaigns/ -- `GET`
- /campaigns/{id} -- `GET`,
    - /campaigns/{campaign_id}/feedback -- `GET`, `POST`
    - /campaigns/{campaign_id}/feedback/{id} -- `GET`, `PATCH`
    - /campaigns/{campaign_id}/actions/send -- `POST`
    - /campaigns/{campaign_id}/actions/pause -- `POST`
    - /campaigns/{campaign_id}/actions/resume -- `POST`
    - /campaigns/{campaign_id}/actions/schedule -- `POST`
    - /campaigns/{campaign_id}/actions/test -- `POST`

## Templates
- /templates/ -- `GET`
- /templates/{id} -- `GET`, `DELETE`
    - /templates/{template_id}/content -- `GET`
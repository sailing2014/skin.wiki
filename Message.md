Message API
===
- - -

## Overview ##

 * Domain
   * skin.x1.com

 * Protocol
   * https

 * Version
    * Current: v1
 * Change log
   *  2016/8/17  add clear message list api

 * Http Status
```
   200 => "HTTP/1.1 200 OK",
   400 => "HTTP/1.1 400 Bad Request",
   401 => "HTTP/1.1 401 Unauthorized",
   404 => "HTTP/1.1 404 Not Found",
   500 => "HTTP/1.1 500 Internal Server Error"
```

 * Error Message

  > Success Response
```
    {
      "errorCode": 0,
      "errorMessage": "Request successful!",
      "data":DataObject
    }
```
  >  Error Response
```
    {
      "errorCode": 1,
      "errorMessage": "Parameterseters Error!"
    }
```

 * Base URI
 
| ENV | Base URI | Comment |
|---|---|---|
|  Product | https://skin.x1.com/v1 | |
|  Test | https://test.skin.x1.com/v1| |
|  Dev | https://dev.skin.x1.com/v1 |Only for SDCP team |
 
- - -
### Api list  ###

#### 1. Get the account message  (/message/list) ####

 * Notes: Get all message of a account

 * Path: $BASE_URI/message/list?uid=:uid

 * Method: GET

 * Parameters :

| Name       | Data Type      | Value or Limited         | Description |
|---|---|---|---|
| token         | string(required) | \S{1,100}$ | User token | 
| uid           | integer(required)| \d{1,11} | The user id |
| page_size     | integer          | Min=1,Max=20,default(10) |
| page_now      | integer          | Min=1,default(1) |  |


 * Example:
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/list?uid=10000013
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Message list got successful",
    "data":[{
       "type": 1,       
       "message_id":"456461",
       "title": "关爱贴士",
       "have_read":0,
       "content": "亲爱的,明天有雨，记得带伞哟~",       
       "created_at": 1416304080
    },{
       "type": 1,      
       "message_id":"456462",
       "have_read":1,
       "title": "充电提醒",
       "content": "小肤电量仅剩10%,主人记得给我充电哈",
       "created_at": 1416304080
    }]   
}
```

  * data Format

| Field    | Type              | Value or Limited|Description|
|---|---|---|---|
| type |  int(required)    |              | message type.1-->from system,0--> from user |
| message_id  |  string(required)    |               | message  id |
| title       |  string(required)    |               | message  title |
| content     |  string(required)    |               | message  content |
| created_at  |  integer(required)   |               | message  create timestamp with unix |
| have_read   |  integer(required)   | boolean[0,1]  | have already read flag |

- - -

#### 2. Get message detail ####

 * Notes: Get a message detail by message id

 * Path: $BASE_URI/message/:message_id?uid=:uid

 * Method: GET

 * Parameters :

| Name    | Data Type       | Value or Limited          | Description |
|---|---|---|---|
| message_id |  string(required) | Length>=1,Length<=50 |  The message id| 
| uid        |  integer(required)| \d{1,11} | The user id | 
| token      |  string(required) | \S{1,100}$ | User token | 

 * Example:
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/get_message_detail/45646?uid=10000013
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Message detail got success",
    "message": {
        "message_id": "user_message:10000001:1428636899",
        "type": 1,
        "title": "事件提醒",
        "have_read": 0,
        "content": "回复对方",
        "created_at": 1428636899
    }
}
```

   * data Format

| Name    | Data Type     | Description     |
|---|---|---|
| message_id| string(required) | message id      |
| type |  int(required)    |              | message type.1-->from system,0--> from user |
| title   | string(required) | message title   |
| content | string(required) | message  content |
| created_at  |  integer(required)   |               | message  create timestamp with unix |
| have_read   |  integer(required)   | boolean[0,1]  | have already read flag |
- - -

#### 3. User reomve message  ####

 * Notes: User remove a message by message id

 * Path: $BASE_URI/message/:message_id?uid=:uid

 * Method: DELETE

 * Parameters :

| Name    | Data Type       | Value or Limited         | Description |
|---|---|---|---|
| token      |  string(required) | \S{1,100}$ | User token.    | 
| message_id |  string(required) | Length>=1,Length<=50 |  The message id| 
| uid        | integer(required) | \d{1,11} | The user id.   | 


 * Example:
> Require
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/remove_message/user_message:10000001:1428636899?uid=10000013
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```
- -  -

#### 4. User clear message list ####

 * Notes: User  clear message list

 * Path: $BASE_URI/message/list

 * Method: DELETE

 * Parameters :

| Name    | Data Type       | Value or Limited         | Description |
|---|---|---|---|
| token      |  string(required) | \S{1,100}$ | User token.    | 


 * Example:
> Require
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/list
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```

- - -

#### 5. set message status to read ####

 * Notes:set a message's status to read

 * Path: $BASE_URI/message/:message_id

 * Method: PUT

 * Parameters :

| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| token   |  string(required)   | \S{1,100}$    | User token.    | 
| uid     |  integer(required)  | \d{1,11}      | The user id.   | 
| message_id |  string(required)  | \d{1,50}    | The user id.   | 

 * Example:
> Request
```
curl -X POST \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{"uid":1000001}' \
https://$BASE_URI/message/user_message:10000001:1428636899
```
> Response
```
{
     "errorCode": 0,
     "errorMessage": "success"     
}
```

---

#### 6. Regist push account(/message/push_account) ####

 * Notes: app regist push account.

 * Path: $BASE_URI/message/push_account

 * Method: POST

 * Parameters :

| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| token      |  string(required) | \S{1,100}$ | User token.| 
| uid     | integer(required) | \d{1,11} | The user id.| 
| push_id |  string(required) | \d{5,70},android format:{$channelId:$userId}\\ios format:{$apptoken}|  push id | 
| plat    |  string(required) |  [android,ios] | app os Name| 

 * Example:

> Request
```
curl -X POST \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{    
"uid": "10000001",
"push_id": "dc3cdc9745b0cbaa7e9706f1459cf7",
"plat": "ios"
 }' \
https://$BASE_URI/message/push_account
```
> Response
```
{
     "errorCode": 0,
     "errorMessage": "success"    
}
```

- - -

#### 7. get push account(push_account) ####

 * Notes: app get a push account.

 * Path: $BASE_URI/message/push_account/:uid

 * Method: GET

 * Parameters :

| Name | Data Type          | Value or Limited  | Description |
|---|---|---|---|
| token   |  string(required)    | \S{1,100}$           | User token.    | 
| uid     | integer(required)    | \d{1,11}             | The user id.   | 

 * Example:
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/push_account/10000013
```
> Response
```
{     
    "errorCode": 0,
    "errorMessage": "success",
    "data": {
            "uid": 10000000,
            "push_id": "4010061418129297164:4110972036",
            "plat": "android"
            }
}
```

  * Object(data) Format

| Sub Field   | Type           | Value or Limited | Description    |
|---|---|---|---|
| uid            |  integer(required)|                   | The user id       | 
| push_id        |  string(required) |                   | app push id       | 
|  plat          |  string(required) |  [android,ios]    |  plat os Name     | 

- - -

#### 8. Remove a push account(push_account) ####

 * Notes: app remove a push account.

 * Path: $BASE_URI/message/push_account/:uid

 * Method: DELETE

 * Parameters :

| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| token   |  string(required)   | \S{1,100}$ | User token.    | 
| uid     |  integer(required)  | \d{1,11}   | The user id.   | 

 * Example:
> Require
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/push_account/10000013
```
> Response
```
{
     "errorCode": 0,
     "errorMessage": "success"    
}
```

- - -

-----

### Comment 

#### 1. Add comments ####

 * Notes: user add product or encyclopedia comment

 * Path: $BASE_URI/message/comments

 * Method: POST

 * Parameters :

| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| token   |  string(required)   | \S{1,100}$ | User token.    | 
| product_id     |  string  | \S{8,64}   | product_id, if you will comment product,then product_id is required.  | 
| encyclopedia_id |  string  | \S{8,64}   | encyclopedia_id,  if you will comment encyclopedia,then encyclopedia_id is required. | 
| content | string(required)| \S{1,512} | comment content |
| reply_uid | int | \d{8,32} | '@' user id, if you want to reply someone,then this reply_uid is required. | 


 * Example:
> Require
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{    
"product_id": "skin:product:56f11096bf06a",
"content": "过敏性肌肤的宝宝们慎用！"
 }' \
https://$BASE_URI/message/comments
```
> Response
```
{
     "errorCode": 0,
     "errorMessage": "success",
     "data":{"comment_id":"skin:comments:56f9ecdd27672"}
}
```

- - -

#### 2. Get comment list ####

 * Notes: user add product or encyclopedia comment

 * Path: $BASE_URI/message/comments/{doc_id}

 * Method: GET

 * Parameters :

| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| token   |  string(required)   | \S{1,100}$ | User token.    | 
| product_id     |  string  | \S{8,64}   | product_id, if you will comment product,then product_id is required to replace doc_id.   | 
| encyclopedia_id |  string  | \S{8,64}   | encyclopedia_id,  if you will comment encyclopedia,then encyclopedia_id is required to replace doc_id. | 


 * Example:
> Require
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/message/comments/skin:product:56f11096bf06a
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [
        {
            "comment_id": "skin:comment:5714ac2da6552",
            "uid": 10000018,
            "nickname": "梅格妮",
            "image": "http://oss.aliyuncs.com/qiwo-dev/87417255deaee2d5729.png.thumb.638x310.png",
            "content": "hello world!",
            "time": 1460972589
        },
        {
            "comment_id": "skin:comment:5714b0cb9b9d6",
            "uid": 10000018,
            "nickname": "梅格妮",
            "image": "http://oss.aliyuncs.com/qiwo-dev/87417255deaee2d5729.png.thumb.638x310.png",
            "content": "过敏性肌肤的宝宝们慎用!",
            "time": 1460973771
        }
    ]
}
```

- - -

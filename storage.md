Storage API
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
   * ...

 * Http Status
```
   200 => "HTTP/1.1 200 OK",
   400 => "HTTP/1.1 400 Bad Request",
   401 => "HTTP/1.1 401 Unauthorized",
   404 => "HTTP/1.1 404 Not Found",
   500 => "HTTP/1.1 500 Internal Server Error"
```

 * Response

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
      "errorMessage": "Parameter Error!"
    }
```

 * Base URI
 
    | ENV | Base URI | Comment |
|---|---|---|
|  Product | https://skin.x1.com/v1 | |
|  Test | https://test.skin.x1.com/v1| |
|  Dev | https://dev.skin.x1.com/v1 |Only for SDCP team |

## API list of storage##


- - -


### 1. Get user skin result list (storage/user_skin_list) ###

 * Notes: User get skin result list
 * Path: $BASE_URI/storage/user_skin_list/:uid
 * Method: GET
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| uid | int  (required) | | User Id|
| token | string  (required) | | User TOKEN|

 * Example:
> Request
```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \  
  https://$BASE_URI/user/update/10000013
```

> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 10000018,
        "skin": [
            {
                "test_type": 1,
                "result": 2,
                "result_title": "轻度油性"
            },
            {
                "test_type": 2,
                "result": 1,
                "result_title": "重度敏感"
            },
            {
                "test_type": 3,
                "result": 1,
                "result_title": "色素沉着"
            },
            {
                "test_type": 4,
                "result": 2,
                "result_title": "皱纹"
            }
        ]
    }
}
```

> possible errorCode
```
    4371111  => user takes no test yet!
```

   * skin Format

| Name    | Data Type     | Description     |
|---|---|---|
| test_type| integer(required) | test type     |
| result| integer(required) | result type     |
| result_title | string(required) | result title |

---


### 2. Get total number of participants (storage/total) ###

 * Notes: Get total number of participants
 * Path: $BASE_URI/storage/total/:type
 * Method: GET
 

 * Example:
> Request
```shell
curl -X GET\
  -H "Content-Type: application/json" \
  https://$BASE_URI/storage/total/1
```
> Response
```
  {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "type": 1,
        "total": 391122
    }
}
```
> type
```
1 --> device detect
2 --> test detect
```
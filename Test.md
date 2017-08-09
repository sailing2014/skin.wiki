Test API
===
- - -

## Overview ##

 * Domain
   * skin.x.com

 * Protocol
   * https

 * Version
    * Current: v1
 * Change log

 * Base URI
 
    | ENV | Base URI | Comment |
|---|---|---|
|  Product | https://skin.x.com/v1 | |
|  Test | https://test.skin.x.com/v1| |
|  Dev | https://dev-skin.x.com/v1 |Only for developing team |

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
      "errorMessage": "Parameters Error!"
    }
```

## API list of test##

- - -

### 1. Get all test types  (test/types) ###

 * Notes: Get all test types
 * Path: $BASE_URI/test/types
 * Method: GET 

 * Example
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
https://$BASE_URI/test/types
```
> Response
 ```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data":[
            {"test_type":1,"title":"干性/油性"},
            {"test_type":2,"title":"敏感/耐受性"},
            {"test_type":3,"title":"色素/非色素"},
            {"test_type":4,"title":"易皱纹/紧致"}
           ]
}
```

### 2. Get problems by type  (test/problems) ###

 * Notes: Get test problems by type
 * Path: $BASE_URI/test/problems/:test_type
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| test_type | int  (required) | test type |

 * Example
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
https://$BASE_URI/test/problems/1
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "total": 10,
        "test_type": 1,
        "questions": [
            {               
                "question_id": "skin:test:question:1456819761",
                "title": "早上护肤后，中午到下午会油光满面?",
                "choices": [
                    {                        
                        "index": "A",
                        "content": "从来不会"
                    },
                    {                        
                        "index": "B",
                        "content": "只在夏天会"
                    },
                    {                       
                        "index": "C",
                        "content": "在春夏秋会"
                    },
                    {                        
                        "index": "D",
                        "content": "四季都会"
                    }
                ]
            }
        ]
    }
}
```
  
- - -

### 3. Get test type results (test/type/results) ###

 * Notes: Get all test types
 * Path: $BASE_URI/test/type/results/:test_type
 * Method: GET 

 * Example
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
https://$BASE_URI/test/type/results/1
```
> Response
 ```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "test_type": 1,
        "results": [
            {
                "result": 1,
                "title": "重度油性"
            },
            {
                "result": 2,
                "title": "轻度油性"
            },
            {
                "result": 3,
                "title": "轻度干性"
            },
            {
                "result": 4,
                "title": "重度干性"
            }
        ]
    }
}
```

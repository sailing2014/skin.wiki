Detect API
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
   * ...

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
      "errorMessage": "Parameters Error!"
    }
```

 * Base URI
 
| ENV | Base URI | Comment |
|---|---|---|
|  Product | https://skin.x.com/v1/| |
|  Test | https://test.skin.x.com/v1/| |
|  Dev | https://dev.skin.x.com/v1/|Only for x team |
 
- - -
### Api list  

#### 1. Set user skin characteristics (detect/reuslt) ####

 * Notes: user set her own skin characteristics directly

 * Path: $BASE_URI/detect/result

 * Method: POST

 * Parameters :

| Name       | Data Type      | Value or Limited         | Description |
|---|---|---|---|
| token         | string(required) | \S{1,100}$ | User token | 
| uid           | integer(required)| \d{1,11} | The user id |
| test_type| integer(required)     | [1,2,3,4] | skin test type |
| result| integer(required)   | [1,2,3,4] |  skin characteristics.e.g. 1-->重度干性,2-->轻度干性,3-->轻度油性,4-->重度油性|


 *  Example:
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{    
"test_type": 1,
"uid": 10000018,
"result": 2
 }' \
https://$BASE_URI/result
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

 * data 

| Name    | Data Type     | Description     |
|---|---|---|
| test_type| integer(required) | test type     |
| result| integer(required) | result    |
| result_title| string(required) | result title   |

- - -


#### 2. Submit user answers  (detect/answers) ####

 * Notes: Get user skin type by submit test answers

 * Path: $BASE_URI/detect/answers

 * Method: POST

 * Parameters :

| Name    | Data Type       | Value or Limited          | Description |
|---|---|---|---|
| token         | string(required) | \S{1,100}$ | User token | 
| uid           |  integer(required)| \d{1,11} | The user id | 
| test_type          |  integer(required) | \S{1,100}$ | test type| 
| answers | array | | user answers |

 * Example:
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{    
"test_type": 1,
"uid": 1000001,
"answers": [{"question_id":"skin:test:question:1456819761","choice_index":"A"},{"question_id":"skin:test:question:1456819751","choice_index":"D"},{"question_id":"skin:test:question:1456809751","choice_index":"B"}]
 }' \
https://$BASE_URI/detect/answers
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data": {
    "test_type": 1,
    "result": 2,
    "title": "您的肌肤属于轻度油性皮肤",
    "content": "ORNT类皮肤堪称\"女神肌\"，这类皮肤无瑕疵、色调均匀、容光焕发、不易衰老；容易护理、不受年龄影响、适应所有化妆品。对该类皮肤而言，良好的基因加上良好的护肤习惯结合起来，就能创造冻龄皮肤。适度的油性，紧致的皮肤是远离衰老的象征。在外伤或炎症后，皮肤细胞没有任何产生色斑的倾向；也没有痤疮、红肿、色斑或干燥的困扰。青年时期，该类皮肤偏油性，到了40多岁，皮肤油脂分泌会开始正常化，变得不那么油腻。使用各种护肤品的同时，需要注意防晒保养皮肤，不吸烟，以保持肌肤美丽",
    "result_title": "轻度油性"
  }
}
```

   * data 

| Name    | Data Type     | Description     |
|---|---|---|
| test_type | integer | test type   |
| result| integer | skin type by detecting|
| result_title| string| skin result title |
| content | string |　result detail content |
| title| string |　result detail title|

- - -

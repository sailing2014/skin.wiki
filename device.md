# Device API #

## Authentication
 Sent token in a header   
 Example
```
$ curl -H "token: OAUTH-TOKEN" https://dev-skin.x1.com/v1/device
```

## Change log
 *   2016/6/10 add average list api return
 *   2016/6/14 daily record api differs from weekly and monthly records
 *   2016/6/30  did added
 *   2016/8/23  modify 6. get latest analytics  result  data format array to object
 *   2016/8/23  modify 7. get record add case that record type is 2 returning 3 records,namely previous one, current one, and next one.
 *   2016/8/24  modify 6 .7., previous and next timestamp added
 *   2016/9/9   modify 6 api param body_part added

## API List ##

### 1 add device (device) ###

 * Notes: add device by app
 * Path: $BASE_URI/device
 * Method: POST
 * Param :
 
| Name | Data Type    | Value or Limited | Description   |
| ---|---|---|---|
| mac  | string(required) |           | device mac address |
| uid    | int(required)          | \S{8,64}   | user id for binding |
| bta   | string(required) |           | device bluetooth address |

  * Return
   * Example

```
{
    "_status": {
        "_code": 200,
        "_message": "Request successful!"
    }
}
```


### 2  get device list ###

```
GET /v1/device
```

Example:  
* Request:

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::03b5fd1f856163bf5498c59cf31aba92" "https://dev-skin.x1.com/v1/device"

```

* Return:

```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [{               
                "did": "001a7db1b737",
                "adminUid": 10000002,
                "macAddress": "8C18D99FFD76",
                "Name": "美肤仪",  
                "password": "",                             
                "status": 1,
                "hwVersion": "",
                "fwVersion": "5.50",
                "registerTime": 1447037429,
                "lastLoginTime": 0,            
                "p2pUid": "SB7RF71AZD5NCYHL111A",
                "p2pPwd": 19042581,
                "p2pId": "admin"
        }]
}
```

### 3. check binding status while binding device ###

```
GET /v1/device/check
```

Example:  
* Request

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::d3a4d6f2be9d7e5e2cdbeb3d75810c1f" "https://dev-skin.x1.com/v1/device/check"
```

* Return

```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data":{
    "step":1,
    "did":"001a7db1b737"
  }
}
```

### 4. update device ###

```
PUT /v1/device/:did
```
Parameters

| Name | Data Type    | Value or Limited | Description   |
| ---|---|---|---|
| Name |string (require)|      -     | device Name |

Example:  
* Request:
```
curl -X PUT -H "Content-Type: application/json" -H "token: sess::94a651c593c25f69ed55e1bb6b91e489" -d '{
  "Name":"设备名"
}' "https://dev-skin.x1.com/v1/device/001a7db1b738"
```

* Return:
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```

### 5. remove device  ###

```
DELETE /v1/device/:did
```

Example:  
* Request:
```
curl -X DELETE -H "Content-Type: application/json" -H "token: sess::94a651c593c25f69ed55e1bb6b91e489" -d '' "https://dev-skin.x1.com/v1/device/001a7db1b738"
```

* Return:
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```


### 6. get latest analytics  result ###

```
GET /v1/device/record/latest/:did?body_part=:body_part
```

`NOTE`: 
 * if body_part is unknown then param body_part no need added .When user  jumps to this page the first time, you may request like the following Example.

Example:  
* Request

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::d3a4d6f2be9d7e5e2cdbeb3d75810c1f" "https://dev-skin.qiwocloudq.com/v1/device/record/latest/001a7db1b738"
```

* Return

```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "did": "001a7db1b738",
        "body_part": 1,
        "score": 86.65,
        "time": 1472009237,
        "previous": 1471934236,
        "next": 0,
        "types": [
            {
                "type": 1,
                "score": 83
            },
            {
                "type": 2,
                "score": 84.7
            },
            {
                "type": 4,
                "score": 64
            },
            {
                "type": 5,
                "score": 105
            },
            {
                "type": 3,
                "score": 86.4
            }
        ]
    }
}
```

 *  data 
     * body_part

| Value  | Description   |
|---|---|
| 0 |  the whole face 全脸|
|1| forehead 额头 |
|2 |canthus 眼角|
|3|cheek 脸颊|
|4|nose 鼻翼|

  * parts type

| Value  | Description   |
|---|---|
|0 |  weighted average 加权平均值|
|1| oil 油份|
|2 |elasticity肌肤弹性|
|3|pore & blackhead毛孔黑头|
|4|blotch 色素沉积|
|5|blood streak 过敏性|

### 7. get  one record with previous and next timestamp ###

```
GET /v1/device/record/:did?body_part=:body_part&time=:time
```

Example:  
* Request

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::d3a4d6f2be9d7e5e2cdbeb3d75810c1f" "https://dev-skin.qiwocloudq.com/v1/device/record/001a7db1b738?body_part=1&time=1471934030"
```

* Response

```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "did": "001a7db1b738",
        "body_part": 1,
        "score": 85.47,
        "time": 1471934030,
        "previous": 1471934028,
        "next": 1471934236,
        "types": [
            {
                "type": 1,
                "score": 67
            },
            {
                "type": 2,
                "score": 70.7
            },
            {
                "type": 4,
                "score": 100
            },
            {
                "type": 5,
                "score": 93
            },
            {
                "type": 3,
                "score": 85.5
            }
        ]
    }
}
```

### 8. get body_part weekly or monthly average list  ###

```
GET /v1/device/average/list/:did?body_part=:body_part&circle=:circle&type=:type&time=:unixtimestamp
```

Example:  

* Request:

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::d3a4d6f2be9d7e5e2cdbeb3d75810c1f" "https://dev-skin.qiwocloudq.com/v1/device/result/average/list/001a7db1b738?body_part=1&circle=1&type=0&time=1465833600"

```

*  Parameter

     *  circle

| Value  | Description   |
|---|---|
|1|weekly 周|
|2| monthly 月|

* Return

 ```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
       "did": "001a7db1b738",
        "body_part": 1,
        "circle": 1,
        "type":0,
        "time":1465833600,
        "average": [
            {
                "score": 65,
                "time": 1465833600
            },
            {
                "score": 65,
                "time": 1465747200
            },
            {
                "score": 65,
                "time": 1465660800
            },
            {
                "score": 65,
                "time": 1465574400
            },
           {
                "score": 65,
                "time": 1465488000
            },
            {
                "score": 65,
                "time": 1465401600
            },
             {
                "score": 65,
                "time": 1465315200
            }
        ]
    }
}
```

### 9. get daily list   ###

```
GET /v1/device/daily/list/:did?body_part=:body_part&type=:type&time=:unixtimestamp
```

Example:  

* Request:

```
curl -X GET -H "Content-Type: application/json" -H "token: sess::d3a4d6f2be9d7e5e2cdbeb3d75810c1f" "https://dev-skin.qiwocloudq.com/v1/device/result/daily/list/001a7db1b738?body_part=1&type=1&time=1465833600"

```

* Return

 ```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
       "did": "001a7db1b738",
        "body_part": 1,
        "type":1,
        "records": [
            {
                "score": 85,
                "time": 1465912800
            },
            {
                "score": 65,
                "time": 1465898400
            },
            {
                "score": 45,
                "time": 1465884000
            },
            {
                "score": 75,
                "time": 1465869600
            },
           {
                "score": 65,
                "time": 1465488000
            }
        ]
    }
}
```

### 10  delete analytic  ###
 ```
DELETE /v1/device/record?body_part=:body_part&time=:time
```
* Response 

```
{
  "errorCode": 0,
  "errorMessage": "Request successful! "
}
```

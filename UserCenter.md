User Center API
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
   * 2016/5/18 modify weather API from today to recent 3 days
   * 2016/5/27 modify user password validation to smsCode validation
   * 2016/6/11 modify ali image url original domain to qiwo domain
   * 2016/8/31 add punch clock api
   * 2016/9/2   add skin in get profile api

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

 * Base URI
 
| ENV | Base URI | Comment |
|---|---|---|
|  Product | https://skin.x1.com/v1 | |
|  Test | https://test-skin.x1.com/v1| |
|  Dev | https://dev-skin.x1.com/v1 |Only for developing team |

## API list of uc
   1. [Register user](#1-register-user) 
   2. [Get user profile](#2-get-user-profile)
   3. [Update user info](#3-update-user-info)
   4. [Change password](#4-change-password)
   5. [Reset password](#5-reset-password) 
   6. [Request a SMS for validation](#6-request-a-sms-for-validation)
   7. [validate sms code](#7-validate-sms-code)
   8. [Check identifier](#8-check-identifier-usercheck_identifier)
   9. [Login](#9-login)
   10. [Logout](#10-logout)
   11. [Oauth Login](#11-oauth-login)
   13. [Ali Upload token](#13-ali-oss-security-token)
   15. [Add feedback](#15-user-add-feedback)

- - -


~~### 1. Register user  ###~~

 * Notes: Register a new account
 * Path: $BASE_URI/user
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| password | string  (required) | .{6,32} | The password(length >=6) |
| mobile| string  |  | mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|
| smsCode | string  | ¥S{1,32} | The sms code,default:empty string |

 * Example:
> Request
```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{    
    "password": "13418543901",
    "mobile": "+8613760387834"
    "smsCode": "687488"
     }' \
  https://$BASE_URI/user
```
> Response
```
 {
  "errorCode": 0,
  "errorMessage": "Request successful!"  
}
```


### 2. Get user profile 

 * Notes: Get a user's profile
 * Path: $BASE_URI/user/:uid
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| uid |int  (required) |User Id|
| token |string  (required) |Access Token|

 * Example
> Request
```shell
curl -X GET \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/user/10000002
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "user": {
        "mobile": "+8613760387834",
        "image": "",
        "nickname": "梅格妮",
        "age": 24,
        "gender": 1,
        "province": "123",
        "area": "123",
        "uid": 10000002,
        "reg_time": 1432803201,
        "characteristics": {
            "type": "OSPW",
            "title": "崇拜日晒型皮肤",
            "description": "油性,敏感性,色素沉着,易皱纹",
            "detail": "油、发炎。这类皮肤皮脂丰富、不易长皱纹。保持良好的生活习惯，随着年龄增长会得到改善",
            "daily": "日常护理主要针对防治干燥，防治皮肤敏感，防治暗斑。同时要考虑到重建皮肤屏障，减少炎症反应。建议使用油性的洁面乳和具有抗炎舒缓成分的产品。选用敏感皮肤专用的护肤品，选择不添加香精香料，使用更温和的防腐剂和清洁剂的产品。不要使用爽肤水，选用含有硫或硒的温泉水，这两种成分都有抗炎效果。部分化学防晒剂可能会导致过敏，推荐使用物理防晒产品。",
            "solutions": "适合凉爽湿润的环境，持续保湿对DSPT人益处良多。DSPT型人会对多种产品和成分起反应，香水是最常见的过敏原。"
        }
    }
}
```
   * user

| Field | Type | Value |
|---|---|---|
| mobile | string |mobile number with Country Code. e.g +8613049489420  |
| reg_time | integer | timestamp | 
| uid  | integer | |


### 3. Update user info ###

 * Notes: Update a user's information, such as nickname, mobile phone number, a value of NULL will not modify
 * Path: $BASE_URI/user
 * Method: PUT
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| uid | int  (required) |User Id|
| token | string  (required) |User TOKEN|
| nickname|string| length <= 256 |
| province|string| length <= 256 |
| area |string| Area, length <= 256|
| gender | int | 1 -> man, 2->female, 3->secrecy |
| age | int |  |
| image|string| image path uri|

 * Example 
> Request
```shell
curl -X PUT \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  -d '{
    "gender":1,
    "nickname": "young"
     }' \ 
  https://$BASE_URI/user/10000013
```
> Response
```
{ 
    "errorCode": 0,
    "errorMessage": "User updated successful" 
}
```


~~### 4. Change password ###~~
 * Notes: update password
 * Path : $BASE_URI/user/password
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| method | string(required) | *''update''* only | this parameter must be "update" |
| mobile | string (required) |  | mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|
| old_password | string (required) |¥S{1,32) |The older password|
| new_password | string (required) |¥S{1,32) |The new password|
 
 * Example :
> Request
```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  -d '{
    "method":"update",
    "mobile":"+8613760387834",
    "oldPassword": "123456",
    "newPassword": "abc888888"
     }' \ 
  https://$BASE_URI/user/password
```
> Response
```
{  
    "errorCode": 0,
    "errorMessage": "User updated successful" 
}
```

~~### 5. Reset password ###~~

 * Notes: Reset pwd by sms for forgot password 
 * Path: $BASE_URI/user/password
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| method | string(required) | *''reset''* only | this parameter must be "reset" |
| mobile| string  (required) | | mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|
| new_password| string  (required) |¥S{1,32) |The new password|
| smsCode| string  (required) | |The sms code|

 * Example :
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{    
    "method":"reset",
    "mobile": "+8613418543903",
    "new_password": "123456",
    "smsCode": 888888
     }' \ 
  https://$BASE_URI/user/password
```
> Response
```
{
        "errorCode":0,
        "errorMessage":"reset password success"   
} 
```


### 6. Request a SMS for validation ###

 * Notes: Request a SMS for validation PIN code
 * Path: $BASE_URI/user/validation
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| method| string(required) |    |   value must be `send` |
|  mobile | string  (required) | ¥+![1-9]![0-9]{3,31} | mobile phone number，**MUST** start with *"+!CountryCode"*, such as +86 |
|type|	int(required)	| [1,2]| 1=>register,2=>login
 * Example :

> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "method":"send",
    "mobile":"+8613418543901",
    "type": 1
     }' \
  https://$BASE_URI/user/validation
```
> Response
```
{ 
         "errorCode": 0, 
        "errorMessage": "SMS request success"
} 
```

### 7. validate sms code ###

 * Notes: smsCode validation
 * Path: $BASE_URI/user/validation
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| method| string (required) |    |   value must be `check` |
| mobile| string  (required) |phone number with Country Code. e.g +8613049489420  |The user Name|
| smsCode| string  (required) | |The sms code|

 *  Example :
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "method":"check",
    "mobile":"+8613418543901",
    "smsCode": 666666
     }' \
  https://$BASE_URI/user/validation
```
> Response
```
{
         "errorCode":0,
        "errorMessage":"valita sms_code success"   
} 
```




### 8. Check mobile phone number 

 * Notes: Check phone number registered or not 
 * Path: $BASE_URI/user/mobile
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| mobile| string  (required) | mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|

 * Example :

> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  https://$BASE_URI/user/mobile/+8613418543901
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "exist": [
    1
  ]
}
```
> exist
```
  1 ---> user exist
  0 ---> user doesn't exist
```

---

### 9. Login ###

 * Notes: user login
 * Path: $BASE_URI/user/token
 * Method: POST
 * Parameters :
     
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| mobile | string  (required) | check mobile phone (¥+![1-9]![0-9]{3,31}) |  mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|
| smsCode| int(required) | \d{6} | smsCode|
 
 * Example:
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "mobile":"+8613418543901",
    "smsCode": 491465
     }' \
  https://$BASE_URI/user/token
```
> Response
```
 {  
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "user": {      
      "mobile": "+18679205312",
      "reg_time": 1417760870,
      "uid": 10000005,     
      "global_sesison": {
        "token": "sess::fcc5382b300e6f3f4eac5e8a90d53548",
        "expiration": "2014-12-05 14:28:57"
      }    
    }
 }
```
> errorCode Response
```
   3211 => User does not exist!
   3115 => Login failed!
```

   *  user : 
   
| Field | Type | Value |
|---|---|---|
| phone | string | |
| reg_time | int |timestamp |
| token | string | |
| expiration | string | |


### 10. Password login ###

 * Notes: user password login after smsCode login and no loginout
 * Path: $BASE_URI/user/pwd/token
 * Method: POST
 * Parameters :
     
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| mobile | string  (required) | check mobile phone (¥+![1-9]![0-9]{3,31}) |  mobile phone number, **MUST** start with *"+CountryCode"*, such as +86|
| password| strong(required) | \S{6,32} | password.'123456'|
 
 * Example:
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "mobile":"+8613418543901",
    "password": "123456"
     }' \
  https://$BASE_URI/user/pwd/token
```
> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "user": {
        "name": "",
        "reg_time": 1461833678,
        "uid": 10000002,
        "global_sesison": {
            "token": "sess::0b128d55d1b72d70cbc23f8e2559022d",
            "expiration": "2016-05-30 11:49:50"
        },
        "mobile": "+8613418543901"
    }
}
```
> errorCode Response
```
   3211 => User does not exist!
   3115 => Login failed!
   413117 =>Login failed!Please smsCode login first!
```

   *  user : 
   
 | Field | Type | Value |
 |---|---|---|
 | phone | string | |
 | reg_time | int |timestamp |
 | app_id     | string | |
 | token | string | |
 | expiration | string | |

### 11. Logout  ###

 * Notes: User logout
 * Path: $BASE_URI/user/token/:uid
 * Method: DELETE
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| uid| int  (required) |User id|

 *  Example :
> Request
```
curl -X DELETE \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://$BASE_URI/user/token/10000013
```
> Exist Response
```
{
  "errorCode": 413211,
  "errorMessage": "User does not exist!"
}
```
> NOT Exist Response
```
{
  "errorCode": 413211,
  "errorMessage": "User does not exist!"
}
```

### 12. oauth Login  ###

 * Notes: user oauth login
 * Path: $BASE_URI/user/token/oauth
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| platform | string  (required) | 'qq' 'weibo' or 'wechat' | |
| access_token | string  (required) | .{1,64} |AccessToken = md5(APP_SECRET + openid)|
| openid | string  (required) |.{1,64}| The user id |

 * Response Example :

~~~
{  
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "user": {
      "nickname": "xiao",
      "mobile": "18679205312",
      "reg_time": 1417760870,
      "uid": 10000005,  
      "global_sesison": {
        "token": "sess::fcc5382b300e6f3f4eac5e8a90d53548",
        "expiration": "2014-12-05 14:28:57"
      }
    }
  
}
~~~

~~~
{  
        "errorCode": 3211,
        "errorMessage": "User does not exist!"   
}
~~~

~~~
{    
        "errorCode": 3115,
        "errorMessage": "Login failed!"   
}
~~~


~~### 13. Oauth binding(user/oauth/binding) ###~~

 * Notes: user oauth binding
 * Path: $BASE_URI/user/oauth/binding
 * Method: POST
 * Parameters :
 
| Name | Data Type | Value or Limited | Description |
|---|---|---|---|
| mobile | string  (required) | mobile phone (¥+![1-9]![0-9]{3,31}) |Phone|
| password | string  (required) | .{6,32} | User's password|
| platform | string  (required) | .{1,64}|'qq' 'weibo' or 'wechat' |
| openid   | string  (required) | .{1,64} | openid |
| loginFlag | bool | | default true 是否同时登录|

 * Response Example :

~~~
{  
      "errorCode":0,
      "errorMessage":"Request  successful"   
}
~~~

~~~
{
    
        "errorCode": 3221,
        "errorMessage": "Password validate fail!"
    
}
~~~

- - -

### 14. Check platform openid  registered or not ###

 * Notes: Check platform openid registered or not 
 * Path: $BASE_URI/user/token/oauth?openid=:openid&platform=:platform
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| platform | string  (required) | .{1,64}|'qq' 'weibo' or 'wechat' |
| openid   | string  (required) | .{1,64} | The user id |

 * Example :

> Request
```
curl -X GET\
  -H "Content-Type: application/json" \
  https://$BASE_URI/user/token/oauth?openid=:openid&platform=qq
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "exist": [
    1
  ]
}
```
> exist
```
  1 ---> user exist
  0 ---> user doesn't exist
```

---
### 15. ali oss security token
 * Notes: app get ali oss uploading token
 * Path: $BASE_URI/oss/token
 * Method: POST  

 * Example:
> Request
```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/v1/oss/token
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data": {
    "AccessKeySecret": "CZIPLR3SZNY+JZ3f0fOiK3+blcsZ3QFk14CeijK4WNLCbXfbMYUGFG8TbKXXTsBY",
    "AccessKeyId": "UfwWu4XAuFCXNkxiyAQtvtclsCGtFkOGC6n2Y9T/KZs=",
    "Expiration": "2016-02-16T11:02:02Z",
    "SecurityToken": "Fh+NzPNfd3gzZZaeIvnFdvOBrEJLr0hH5WsClr9JQvSq3tCbjzrLnwkjs62xYMSzU+yc0ny55DqGJg2SMi0U8z7lfVZT0Mvr7k3P3fQpx+B4tqh4xYx7SecC6u7y4Uf4v4uJlqauy6BNwEnxKhUs34dZ6/3RCx+Qtmt7sE22o2vJ/RQIIzDEw5nV/S5m70RZcUMejAZB7nx9cxlh4bQen82Tc7FHjIYTw9J9r6F4VUtSkHH//vh0FXirZliE1kVri213RpPcEteF50PqgyAGU16JPFQjXWkvIM319mVBfVchHDUAzfF6MUyAZBBq0DDyaKGdnLgs1JDOn5nG9NX0tAjH/JvpYUP/pY57+Xwdhpg+HlO0kEQFSCARoTy0IZpRj9EdwuxD1Z9tQ/PA2xELd8sPgORz81Cg9DCX14DDcM4Zo6qfmdh6WBJ3mBeaVJ8zfdW25DZPNN9/pMmtJrqxjxh7COxfEaPxjZb0w8s986r/DRfWRHKX1VX+ksnvuew2HEeLb9Kn/VLaloXzs7xHXMWbxngPq94v6mZ2+ShpkK6OViD9+ULk5vJypyiWC99PZqYRgOQhu8Ow+bTMmq6kuwqJJy2/voNvJ3y/k/GE+vuiRvs1S8NaJRKh2WXnjQw2JqqPCdA3l2WCC11aOW3QGMxqp65Hdz8kK/tVCZVt+UY=",
    "BucketName": "x-x"
  }
}
```

*  image domain ***NOTES***

 ```
  oss.aliyuncs.com  ---->oss-x-x.x1.com

```

### 16. weather 
 * Notes: app get weather
 * Path: $BASE_URI/user/weather?city=:city
 * Method: GET

 * Example:
> Request
```shell
curl -X GET \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/v1/user/weather?city=深圳
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "basic": {
            "city": "深圳"
        },
        "now": {      //实时状况
            "cond": {
                "txt": "阵雨",
                "png": "http://files.heweather.com/cond_icon/300.png"
            },
            "tmp": "26",  //温度 摄氏度
            "hum": "65",  //湿度 百分比
            "uv": "弱"     //紫外线强度
        },
        "suggestion": "属中等强度紫外线辐射天气，外出时建议涂擦SPF高于15、PA+的防晒护肤品，戴帽子、太阳镜。",
        "daily_forecast": [ //天气预报
            {
                "date": "2016-05-18",   //当天
                "cond": {
                    "txt": "多云",
                    "png": "http://files.heweather.com/cond_icon/101.png"
                },
                "tmp": {
                    "max": "29",
                    "min": "23"
                },
                "hum": "78",
                "uv": "最弱"
            },
            {
                "date": "2016-05-19", //明天
                "cond": {
                    "txt": "阵雨",
                    "png": "http://files.heweather.com/cond_icon/300.png"
                },
                "tmp": {
                    "max": "30",
                    "min": "23"
                },
                "hum": "72",
                "uv": "最弱"
            },
            {
                "date": "2016-05-20", //后天
                "cond": {
                    "txt": "雷阵雨",
                    "png": "http://files.heweather.com/cond_icon/302.png"
                },
                "tmp": {
                    "max": "29",
                    "min": "24"
                },
                "hum": "77",
                "uv": "最弱"
            }
        ]
    }
}
```
> other failure response
```
{
  "errorCode": 4171111,
  "errorMessage": "unknown city"
}
```

---

### 17. user add feedback
    POST /v1/feedback

Parameters:  

|name  | datatype  | value or limited | description|
|:----:|:-----:|:--------:|:-----:|
| content| string(required) |    |    |

Example:
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  -d '{
    "content": "哼哼哈hi~"
     }' \
  https://{BaseUrl}/v1/feedback
```

> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```

---

### 18. user punch clock
    POST /v1/article/clock

Example:
> Request
```
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/v1/article/clock
```

> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```

---


## Error Code and Error Message ##
~~~
0 = "Request successful!";
400 = "Parameter Error!";
401 = "Permission Denied!"
404 = "Page Not Found!"
500 = "Server Error!"
3110 = "Register failed!"
3114 = "User get failed!"
3115 = "Login failed!"
3181 = "Short message send failed"
3191 = "Code validate failed"
3201 = "User does exist!"
3211 = "User does not exist!"
3221 = "Password validate fail!"
3141 = "User update failed!"
3151 = "User password update failed!"
3232 = "Token validate fail!"
~~~
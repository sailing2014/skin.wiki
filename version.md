# Device API #

## Authentication
 Sent token in a header   
 Example
```
$ curl -H "token: OAUTH-TOKEN" https://dev-skin.x.com
```

## Change log
 *   2016/9/8    create version api  doc,add version api

## API List ##

### 1.Get latest version download uri

    GET /v1/version?plat=1&version=1.0.0

`NOTES`: `plat`参数包含以下之一：`0`(android app)、`1`(ios app)、`2`(固件)

Example:
> Request
```shell
curl -X GET \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/v1/version?plat=1&version=1.0.0
```

> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data": {
    "isNew": 0,// 1是新版本，不需升级; 0不是最新版本 ,有升级版本
    "isMustUpdate": 1, //是否强制升级, 1强制升级 ，否则为0
    "version": "1.2.1",//新版本的版本号
    "downloadUrl": "https://itunes.apple.com/cn/app/bai-du-qian-bao-baidu-wallet/id992762663?mt=8",
    "md5": "",
    "description": "fix some bug"
  }
}
```   
---
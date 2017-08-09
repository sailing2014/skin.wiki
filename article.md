Article API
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
   * 2016/5/26 add todo list API and tododetail API
   * 2016/5/28 add encyclopedia page & size in both list API and search API
   * 2016/7/4   add get list by tag_id api
   * 2016/7/11     modify todo list products return format same as search list 
   * 2016/7/11     modify list return as sub string of content added
   * 2016/7/18     content field added in tips api 
   * 2016/8/31    add collect check in favnum check  api
   * 2016/9/13    add complex plan ,namely c_plan
   * 2016/9/13    add c_plan punch clock.
   * 2016/9/21     modify todo detail format 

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
|  Test | https://test.skin.x1.com/v1| |
|  Dev | https://dev.skin.x1.com/v1 |Only for SDCP team |

## API list of article ##

- - -

### 1. Get tags by uid(article/tags) ###

 * Notes: Get tags according users
 * Path: $BASE_URI/article/tags?uid=:uid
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
  https://$BASE_URI/article/tags?uid=10000013
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 1000001,
        "tags": [
            {
                "tag_id": "skin:article:tag:1",
                "title": "补水"
            },
            {
                "tag_id": "skin:article:tag:2",
                "title": "保湿"
            },
            {
                "tag_id": "skin:article:tag:3",
                "title": "护理"
            }
        ]
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
|uid|integer|user id |
| tag_id| string| tag unique id| 
| title | string | tag title|

- - -


### 2. get user skin characteristics  (article/characteristics) ###

 * Notes: get user skin characteristics according result
 * Path: $BASE_URI/article/characteristics?uid=:uid
 * Method: GET 

 * Example:
> Request
```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
  https://{BaseUrl}/article/characteristics?uid=1000001
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data": {
    "uid": 100000018,
    "characteristics": {
      "type": "ORPW",
      "title": "顽固性肤质",
      "description": "油性,耐受,非色素,易皱纹",
      "detail": "ORPW类型皮肤，俗称“顽固型肌肤”。此类型皮肤面临的挑战不小，除了不要担心过敏外，几乎无法避免其他皮肤问题。油脂分泌过度、毛孔扩张以及黑斑从青春期就开始影响容颜。皮肤油脂分泌在步入中年后会减少，但会留下扩张的毛孔，并在长过痤疮的地方留下疤痕，衰老过程也会导致皱纹。随着年龄增长，ORPW肤质的人在色斑和皱纹这两个方面都会受到打击。",
      "daily": "此类型皮肤可以充分利用耐受这个特征，尝试各种化妆品不会有过敏反应，即使含高浓度活性成分的产品，也可以使用，以满足皮肤需求。",
      "solutions": "皮肤本身油脂有抗衰老作用，日常护肤和饮食需添加抗氧化成分，应选择活性成分含量高的护肤品。"
    }
  }
}
```

  * characteristics

| Name | Data Type | Description |
|---|---|---|
| title|string | characteristics title |
| description|string  |characteristics description|
| detail | string (required) | characteristics  detail | 
| daily| string(required) | skin daily care |
| solutions | string(required) | skin solutions |

---

### 3. Get user skin tips(article/tips) ###

 * Notes: Get tips according user skin
 * Path: $BASE_URI/article/tips?uid=:uid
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
  https://{BaseUrl}/article/tips?uid=100000018
```
> Response
```
{
  "errorCode": 0,
  "errorMessage": "Request successful!",
  "data": {
    "uid": 100000018,
    "tips": {
      "encyclopedia_id": "skin:encyclopedia:56fa726683c2f",
      "title": "关于美服你不知道的事",
     "content": "薰衣草精油是由许多不同类型的芳香族化合物组成...",
      "thumb": "thumb_path",
      "favnum": 1,
      "pageView": 1
    }
  }
```
   * tips

| Name | Data Type | Description |
|---|---|---|
| title |string | tips title |
|content | string | sub string of content |
| thumb |string  |tips thumb |
| favnum | int(required) | tips favnum | 
| pageView | int(required) | skin pageView |

---


### 5. Get default or hot or latest encyclopedia list by uid(article/encyclopedia_list) ###

 * Notes: Get hot or latest encyclopedia list according users
 * Path: $BASE_URI/article/encyclopedia_list/:list_type?page=:page&size=:size
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| token |string  (required) |Access Token|
| list_type | int (required)  | list type. 1-->default,2-->hot,3-->latest |


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/encyclopedia_list/1?page=1&size=2
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 10000002,
        "list_type": 1,
        "total": 9,
        "page": 1,
        "size": 6,
        "encyclopedia_list": [
            {
                "encyclopedia_id": "skin:encyclopedia:57610ae060b70",
                "title": "薰衣草精油去痘印",
                "content": "薰衣草精油是由许多不同类型的芳香族化合物组成...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/57610ac852899.png",
                "favnum": 1,
                "pageView": 68
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5779db829e02e",
                "title": "buhshui",
                "content": "buhsuishap...",
                "thumb": "",
                "favnum": 0,
                "pageView": 4
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760f24d4fb69",
                "title": "痘印分类",
                "content": "痘痕也称痘痕，是因为感染发炎或外力挤压所形成...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f23ab5cdc.jpg",
                "favnum": 0,
                "pageView": 6
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5779fa5dc06d8",
                "title": "sdf",
                "content": "...",
                "thumb": "",
                "favnum": 0,
                "pageView": 4
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760eef6ce256",
                "title": "痘痘的部位说明你的身体问题 ",
                "content": "引发痘痘的直接原因 是皮肤油水失衡，油多水少...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760ee0cc8200.png",
                "favnum": 0,
                "pageView": 5
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5779dacda8890",
                "title": "heitou",
                "content": "lameizila laimeizila...",
                "thumb": "",
                "favnum": 0,
                "pageView": 0
            }
        ]
    }
}
```

   * encyclopedia_list

| Field | Type | Description|
|---|---|---|
| encyclopedia_id | string | encyclopedia unique id | 
| title | string | encyclopedia  title|
| content | string | sub string of encyclopedia content |
| thumb| string | encyclopedia thumb path|
|pageView | integer  | page view |
|favnum | integer | favnum | 

- - -


### 6. search encyclopedia list (article/search) ###

 * Notes: Search by keywords
 * Path: $BASE_URI/article/search?keywords=:keywords&page=:page&size=:size
 * Method: GET



 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/search?keywords=痘&page=1&size=3
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "keywords": "痘",
        "total": 5,
        "page": 1,
        "size": 3,
        "encyclopedia_list": [
            {
                "encyclopedia_id": "skin:encyclopedia:575fc825384b7",
                "title": "痘痘成因",
                "content": "痘痘，即所谓青春痘，又或者叫痤疮、粉刺，是一...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/575fc81df1705.jpg",
                "pageView": 0,
                "favnum": 0
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760f24d4fb69",
                "title": "痘印分类",
                "content": "痘痕也称痘痕，是因为感染发炎或外力挤压所形成...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f24651bcf.png",
                "pageView": 6,
                "favnum": 0
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760eef6ce256",
                "title": "痘痘的部位说明你的身体问题 ",
                "content": "引发痘痘的直接原因 是皮肤油水失衡，油多水少...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760ee2a5380f.jpg",
                "pageView": 5,
                "favnum": 0
            }
        ]
    }
}
```

   * encyclopedia_list

| Field | Type | Description|
|---|---|---|
| encyclopedia_id | string | encyclopedia unique id| 
| title | string | encyclopedia  title|
| content | string | sub string of encyclopedia content |
| thumb| string | encyclopedia thumb path|
|pageView | integer  | page view |
|favnum | integer | favnum | 

- - -

### 7. get encyclopedia list  by tag id(article/tags/list) ###

 * Notes: Search by keywords
 * Path: $BASE_URI/article/tags/list/:tag_id?page=:page&size=:size
 * Method: GET



 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/tags/list/skin:article:tag:5722bc5a2b4b8?page=1&size=10
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "total": 5,
        "page": 1,
        "size": 10,
        "tag_id": "skin:article:tag:5722bc5a2b4b8",
        "encyclopedia_list": [
            {
                "encyclopedia_id": "skin:encyclopedia:575fc825384b7",
                "title": "痘痘成因",
                "content": "痘痘，即所谓青春痘，又或者叫痤疮、粉刺，是一...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/575fc81df1705.jpg",
                "pageView": 0,
                "favnum": 0
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760eef6ce256",
                "title": "痘痘的部位说明你的身体问题 ",
                "content": "引发痘痘的直接原因 是皮肤油水失衡，油多水少...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760ee2a5380f.jpg",
                "pageView": 5,
                "favnum": 0
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760f24d4fb69",
                "title": "痘印分类",
                "content": "痘痕也称痘痕，是因为感染发炎或外力挤压所形成...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f24651bcf.png",
                "pageView": 6,
                "favnum": 0
            },
            {
                "encyclopedia_id": "skin:encyclopedia:57610ae060b70",
                "title": "薰衣草精油去痘印",
                "content": "薰衣草精油是由许多不同类型的芳香族化合物组成...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/57610ace38c61.jpg",
                "pageView": 68,
                "favnum": 1
            },
            {
                "encyclopedia_id": "skin:encyclopedia:5760f3d42a7fe",
                "title": "哪些护肤成分能有效抗痘？",
                "content": "痘痘主要因为皮脂分泌过多、毛囊堵塞，导致皮肤...",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f3a7e72cb.png",
                "pageView": 0,
                "favnum": 1
            }
        ]
    }
}
```

   * encyclopedia_list

| Field | Type | Description|
|---|---|---|
| encyclopedia_id | string | encyclopedia unique id| 
| title | string | encyclopedia  title|
| content | string | sub string of encyclopedia content |
| thumb| string | encyclopedia thumb path|
|pageView | integer  | page view |
|favnum | integer | favnum | 

- - -

### 8. Get encyclopedia detail (/article/encyclopedia) ###

 * Notes: Get encyclopedia detail
 * Path: $BASE_URI/article/encyclopedia/:encyclopedia_id
 * Method: PUT
 * Parameters:

| Field | Type | Description|
|---|---|---|
| uid | integer(required) | user id|
| token | string(required) | user token |
| encyclopedia_id | string(required) | encyclopedia unique id |   

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{"uid":1000001,"encyclopedia_id ":"article:encyclopedia:1"}'
https://$BASE_URI/article/encyclopedia/article:encyclopedia:1
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "encyclopedia": {
        "encyclopedia_id": "article:encyclopedia:1",
        "title": "梦妆",
        "from_nickname": "暖暖",
        "from_image": "image_path",
        "img": "image_path",
        "content": "清莲净澈温和洁面乳",
        "pageview": 258,
        "comments": 3,
        "favnum": 13
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
| encyclopedia_id| string | encyclopedia id| 
| title | string| product title |
| from_nickname | string | nickname if user who edit this page|
| from_image | string| image of user who edit this page |
| img |　string | image path |
| comments| integer | |
| favnum| integer | |
|pageView | integer | |

- - -


### 9. Praise encyclopedia (/article/encyclopedia/favnum) ###

 * Notes: Praise encyclopedia 
 * Path: $BASE_URI/article/encyclopedia/favnum
 * Method: PUT
 * Parameters:

| Field | Type | Description|
|---|---|---|
| uid | integer(required) | user id|
| token | string(required) | user token |
| encyclopedia_id | string(required) | encyclopedia unique id |   

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{"uid":1000001,"encyclopedia_id":""article:encyclopedia:1"}'
https://$BASE_URI/article/encyclopedia/favnum
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```

- - -

### 10. Cancel praise (/article/encyclopedia/favnum/cancel) ###

 * Notes: Praise encyclopedia 
 * Path: $BASE_URI/article/encyclopedia/favnum/cancel?encyclopedia_id=:encyclopedia_id
 * Method: DELETE
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| encyclopedia_id | string(required) | encyclopedia unique id |   

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/encyclopedia/favnum/cancel?encyclopedia_id=skin:encyclopedia:56fa7186a48ed
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```

- - -

### 10. Check praise (/article/encyclopedia/favnum/check) ###

 * Notes: Praise encyclopedia 
 * Path: $BASE_URI/article/encyclopedia/favnum/check?encyclopedia_id=:encyclopedia_id
 * Method: GET
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| encyclopedia_id | string(required) | encyclopedia unique id |   

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{"uid":1000001,"encyclopedia_id":""article:encyclopedia:1"}'
https://$BASE_URI/article/encyclopedia/favnum/check?encyclopedia_id=skin:encyclopedia:56fa7186a48ed
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!",
    "data":{"uid":1000001,"encyclopedia_id":"skin:encyclopedia:56fa7186a48ed","praise":0,"collect":1}
}
```

 * data

| Field | Type | Description|
|---|---|---|
| praise | integer | 1-->praised,0-->not praised yet. |
| collect|integer  | 1-->collected,0-->not collected yet. | 
- - -

### 11. Get todo list (/article/todolist) ###

 * Notes: Get index todo list
 * Path: $BASE_URI/article/todolist?city=:city
 * Method: GET
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| city | string(required) | user location city |   

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/todolist?city=深圳
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [
        {
            "doc_id": "skin:todo:57469e56d9db2",
            "title": "中度防晒",
            "content": "根据您的肌肤类型及紫外线强弱状况，今天您需要进行中度防晒哟，建议使用SPF15-20的防晒霜。",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/5799a97b0ab0c.png"
        },
        {
            "doc_id": "skin:todo:57456c7a29e09",
            "title": "控油",
            "content": "当气温高于25℃时，会导致皮脂分泌过旺，造成肌肤水油不均衡。",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/5799a970c558c.png"
        },
        {
            "doc_id": "skin:todo:57456c5263932",
            "title": "抗敏",
            "content": "根据您的肌肤状况及物理环境因素，建议进行抗敏护理哟。",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/5799a9670abee.png"
        },
        {
            "doc_id": "skin:cplan:57d6450046f32",   //c_plan id
            "title": "晚间升华护理(油性,敏感性)",
            "content": "周末给肌肤来个大呵护，控油、补水、修复一个都不能少。",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/57d615beabaac.png"
        }
    ]
}
```
   * data

| Field | Type | Description|
|---|---|---|
| doc_id| string | todo article id or c_plan id| 
| title | string| todo title ||
|thumb| string|  todo thumb|
- - -

### 12. Get todo detail and related plan list & product list(/article/todo) ###

 * Notes: Get todo article detail and related plan list & product list
 * Path: $BASE_URI/article/todo/:doc_id
 * Method: GET 

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/todo/skin:todo:57456c7a29e09
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "todo": {
            "doc_id": "skin:todo:57456c7a29e09",
            "title": "控油",
            "case": "人体舒适温度为15-25℃，当气温高于25℃时，人体水分蒸发快，会影响肌肤新陈代谢，油性肌肤皮脂分泌过旺，造成肌肤水油不均衡。",
            "key_point": "早晚注意清洁肌肤去油，上午及下午时段可用喷雾进行补水。",
            "suggestion": "选择补水、无油类型的喷雾型爽肤水。"
        },
        "products": [
            {
                "product_id": "skin:product:12520",
                "brand_title": "高夫",
                "brand_EN_title": "GF",
                "title": "净透控油爽肤水",
                "description": "",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/57708e5f1ba00.jpg",
                "tags": [],
                "pageView": 0,
                "favnum": 0,
                "tearnum": 0,
                "recommend_type": 1,
                "safety": 1
            },
            {
                "product_id": "skin:product:109241",
                "brand_title": "曼秀雷敦",
                "brand_EN_title": "MENTHOLATUM",
                "title": "控油水份保湿啫喱",
                "description": "",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/576e510c42517.jpg",
                "tags": [],
                "pageView": 0,
                "favnum": 0,
                "tearnum": 0,
                "recommend_type": 1,
                "safety": 1
            },
            {
                "product_id": "skin:product:109243",
                "brand_title": "曼秀雷敦",
                "brand_EN_title": "MENTHOLATUM",
                "title": "控油抗痘洁面乳",
                "description": "",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/576e51229b539.jpg",
                "tags": [],
                "pageView": 0,
                "favnum": 0,
                "tearnum": 0,
                "recommend_type": 1,
                "safety": 1
            },
            {
                "product_id": "skin:product:183643",
                "brand_title": "珂润",
                "brand_EN_title": "Curel",
                "title": "珂润控油保湿化妆水",
                "description": "",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/5770ec7c3172c.jpg",
                "tags": [],
                "pageView": 0,
                "favnum": 0,
                "tearnum": 0,
                "recommend_type": 1,
                "safety": 1
            },
            {
                "product_id": "skin:product:109244",
                "brand_title": "曼秀雷敦",
                "brand_EN_title": "MENTHOLATUM",
                "title": "控油抗痘洁面泡沫",
                "description": "",
                "thumb": "http://oss-qiwo-dev.x1.com/skin/576e512dbc24c.jpg",
                "tags": [],
                "pageView": 0,
                "favnum": 0,
                "tearnum": 0,
                "recommend_type": 1,
                "safety": 1
            }
        ]
    }
}
```

 * products 

| Field | Type | Description|
|---|---|---|
|product_id|string| product id | 
| title | string | product title|
|brand_title| string | brand title|
|brand_EN_title| string | brand English  title|
| description| string | product description|
| thumb| string | product thumb path|
|tags | string | product tags |
|pageView | integer  | page view |
|favnum | integer | favor number |
| tearnum | integer | heart broken  number |
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,-1-->no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label
- - -

### 13. Collect encyclopedia(/article/encyclopedia/collect) ###

 * Notes: collect product 
 * Path: $BASE_URI/article/encyclopedia/collect/:encyclopedia_id
 * Method: POST
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| encyclopedia_id| string(required) |encyclopedia unique id |   

 * Example :
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/encyclopedia/collect/skin:encyclopedia:5760f24d4fb69
```
> Success Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```
> Error Response
```
{
    "errorCode": 450013,
    "errorMessage": "Collect faill! This user collected this article already! "
}
```

- - -

### 14. Cancel collection (/article/encyclopedia/collect) ###

 * Notes: Praise product 
 * Path: $BASE_URI/article/encyclopedia/collect/:encyclopedia_id
 * Method: DELETE
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| encyclopedida_id| string(required) |product encyclopedia  id |   

 * Example :
> Request
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/encyclopedida/collect/skin:encyclopedia:5760f24d4fb69
```
> Success Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```
> Error Response
```
{
    "errorCode": 450014,
    "errorMessage": "Cancel collection fail! This user hasn't collected this article yet! "
}
```
- - -

### 15. get collection  list (article/encyclopedia/collect/list) ###

 * Notes:  get collection  list 
 * Path: $BASE_URI/article/encyclopedia/collect/list
 * Method: GET

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/article/encyclopedia/collect/list
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [
        {
            "encyclopedia_id": "skin:encyclopedia:5760f24d4fb69",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f23ab5cdc.jpg",
            "title": "痘印分类",
            "content": "痘痕也称痘痕，是因为感染发炎或外力挤压所形成，往往是因为在青春痘发作时没有得到及时适当的治疗，皮肤细胞的发炎反应..."
        },
        {
            "encyclopedia_id": "skin:encyclopedia:5760f3d42a7fe",
            "thumb": "http://oss-qiwo-dev.x1.com/skin/5760f399cb1f0.png",
            "title": "哪些护肤成分能有效抗痘？",
            "content": "痘痘主要因为皮脂分泌过多、毛囊堵塞，导致皮肤受细菌感染，引发炎症。痘痘不严重的情况下，可以通过日常护理得到调理改..."
        }
    ]
}
```

   * data

| Field | Type | Description|
|---|---|---|
|encyclopedia_id|string| encyclopedia id | 
| title | string | product title|
| thumb| string | product thumb path|
|content| string | content substring|

- - -

### 16. Get complex plan detail and related plan list and step_related product list(/article/cplan) ###

 * Notes: Get c_plan article detail and related plan list and  step_related  product list
 * Path: $BASE_URI/article/cplan/:doc_id
 * Method: GET 

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/cplan/skin:cplan:57d6453d5bda3
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "doc_id": "skin:cplan:57d644d35fe96",
        "title": "晚间护理(油性,敏感性)",
        "tips": "晚安心语",
        "description": "晚间护肤的重点是清洁和补水! 同时，要做按摩、舒缓放松。",
        "steps": [
            {
                "id": "skin:cplan:step:57d64ef8a9735",
                "step": 1,
                "title": "卸妆乳",
                "type_id": "skin:product:type:57280a66c878a",
                "type_title": "卸妆",
                "description": "选用控油抗敏类型。晚间要彻底清洁肌肤，将卸妆乳五点式涂抹在脸上，轻轻打圈清洗肌肤。特别注意T区部位，要重点清洗。",
                "products": [
                    {
                        "product_id": "skin:product:185242",
                        "brand_title": "伊夫圣罗兰",
                        "brand_EN_title": "Yves Saint Laurent",
                        "title": "亮颜三合一卸妆调理水",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/5770edc20a257.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    },
                    {
                        "product_id": "skin:product:183283",
                        "brand_title": "谜尚",
                        "brand_EN_title": "MISSHA",
                        "title": "水清颜舒润卸妆水",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/5770ed5a9171a.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    }
                ]
            },
            {
                "id": "skin:cplan:step:57d64ef8a9783",
                "step": 2,
                "title": "爽肤水",
                "type_id": "skin:product:type:57280a5ea48c8",
                "type_title": "爽肤水/化妆水",
                "description": "选用控油抗敏类型类型。将爽肤水倒入掌心，用双手掌心从额头轻拍脸颊、下巴至脖子，轻拍至吸收。",
                "products": [
                    {
                        "product_id": "skin:product:8360",
                        "brand_title": "蝶翠诗",
                        "brand_EN_title": "DHC",
                        "title": "樱桃果明美白化妆水",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/57711d8d2bcd7.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    },
                    {
                        "product_id": "skin:product:10680",
                        "brand_title": "芙丽芳丝",
                        "brand_EN_title": "freeplus",
                        "title": "保湿修护水润美容液",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/576d8b5fb653d.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    }
                ]
            },
            {
                "id": "skin:cplan:step:57d64ef8a97f6",
                "step": 3,
                "title": "精华液",
                "type_id": "skin:product:type:57280a9dd5fd2",
                "type_title": "精华",
                "description": "选用抗敏无油修复类型。将精华五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                "products": [
                    {
                        "product_id": "skin:product:184360",
                        "brand_title": "奥蜜思",
                        "brand_EN_title": "ORBIS",
                        "title": "悠漾肌底液",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/5770ecf65ef80.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    },
                    {
                        "product_id": "skin:product:187920",
                        "brand_title": "菲乐",
                        "brand_EN_title": "la flutose",
                        "title": "植物绿洲新生焕颜精华油",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/5770f0dc5823c.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    }
                ]
            },
            {
                "id": "skin:cplan:step:57d64ef8a985a",
                "step": 4,
                "title": "乳液",
                "type_id": "skin:product:type:57280a8dd80d6",
                "type_title": "乳液",
                "description": "选用抗敏无油补水类型。将乳液五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                "products": [
                    {
                        "product_id": "skin:product:76080",
                        "brand_title": "依泉",
                        "brand_EN_title": "URIAGE",
                        "title": "水漾保湿乳液",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/577118be71167.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    },
                    {
                        "product_id": "skin:product:26201",
                        "brand_title": "娜丽丝",
                        "brand_EN_title": "Naris",
                        "title": "优物语佑露娅透明质酸保湿乳液",
                        "description": "",
                        "thumb": "http://oss-qiwo-dev.x1.com/skin/5770f90397fb7.jpg",
                        "tags": [],
                        "pageView": 0,
                        "favnum": 0,
                        "tearnum": 0,
                        "recommend_type": 1,
                        "safety": 1
                    }
                ]
            }
        ],
        "plans": [
            {
                "plan_id": "skin:plan:577ddbe8f3cd8",
                "title": "6步促进精华吸收",
                "image": "http://oss-qiwo-dev.x1.com/skin/577ddbbc4628a.png",
                "take": 1,
                "done": 0,
                "circle": 1,
                "days": [
                    {
                        "doc_id": "skin:day:577ddca02ee86",
                        "step": 1,
                        "title": "6步促进精华涂抹",
                        "time": 28,
                        "steps": [
                            {
                                "doc_id": "skin:step:577dddf9b6f71",
                                "title": "精华涂抹",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577dddba6b53b.jpg",
                                "image": "http://oss-qiwo-dev.x1.com/skin/577dddf7e3488.jpg",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de9ca7bd19.mp4",
                                "video_size": 341502,
                                "time": 7,
                                "description": "将精华五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                                "difficulty_level": 2,
                                "tools": "",
                                "body_part": "脸",
                                "tips": "精华涂抹均匀",
                                "step": 1
                            },
                            {
                                "doc_id": "skin:step:577de5ece033a",
                                "title": "精华按压法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de5deab31a.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de5eb6a4da.mp4",
                                "video_size": 341502,
                                "time": 7,
                                "description": "双手美容指（中指+无名指）指腹以眉心为基点，划大圈按摩至太阳穴。重复5次。",
                                "difficulty_level": 0,
                                "tools": "",
                                "body_part": "脸部",
                                "tips": "按压力度以轻按为准",
                                "step": 2
                            },
                            {
                                "doc_id": "skin:step:577de6bf31937",
                                "title": "额部圈画法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de6b649a3b.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de6bdf1377.mp4",
                                "video_size": 194331,
                                "time": 4,
                                "description": "双手美容指（中指+无名指）指腹以眉心为基点，划大圈按摩至太阳穴。重复5次。",
                                "difficulty_level": 2,
                                "tools": "无",
                                "body_part": "额头",
                                "tips": "圈按力度不宜过重，轻按为佳",
                                "step": 3
                            },
                            {
                                "doc_id": "skin:step:577de7b866618",
                                "title": "眼部U型推拉法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de79f99fa0.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de7b1e88f4.mp4",
                                "video_size": 356654,
                                "time": 7,
                                "description": "双手无名指指腹从眼尾按U型绕过眼角到达太阳穴位置轻轻按压，重复5次。",
                                "difficulty_level": 2,
                                "tools": "无",
                                "body_part": "眼部",
                                "tips": "U型按摩力度以轻按为佳，指腹停留太阳穴进行按压",
                                "step": 4
                            },
                            {
                                "doc_id": "skin:step:577de81bccb0e",
                                "title": "鼻部按压法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de80cdd331.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de817e5407.mp4",
                                "video_size": 253931,
                                "time": 5,
                                "description": "双手中指指腹紧贴鼻沟，一点一点上下移动并轻轻按压，重复5次。",
                                "difficulty_level": 2,
                                "tools": "无",
                                "body_part": "鼻部",
                                "tips": "按压力度以轻按为佳,指腹紧贴鼻沟",
                                "step": 5
                            },
                            {
                                "doc_id": "skin:step:577de8a64d465",
                                "title": "脸部刮提法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de898ec699.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de8a3a8d4a.mp4",
                                "video_size": 190333,
                                "time": 4,
                                "description": "双手食指弯曲后，指关节从鼻翼轻轻刮提至耳前，重复5次。",
                                "difficulty_level": 2,
                                "tools": "无",
                                "body_part": "脸部",
                                "tips": "刮拉力度适中为佳,按肌肤纹理向上拉提",
                                "step": 6
                            },
                            {
                                "doc_id": "skin:step:577de8fc080f7",
                                "title": "下巴拉提法",
                                "thumb": "http://oss-qiwo-dev.x1.com/skin/577de8ea1e799.jpg",
                                "image": "",
                                "video": "http://oss-qiwo-dev.x1.com/skin/577de8f440067.mp4",
                                "video_size": 268288,
                                "time": 5,
                                "description": "双手拇指指腹按住下颚中央，按脸部轮廓轻轻提拉至耳垂，重复5次。",
                                "difficulty_level": 2,
                                "tools": "无",
                                "body_part": "下巴",
                                "tips": "提拉力度轻推为佳,指腹从下颚提拉至耳垂后方",
                                "step": 7
                            }
                        ]
                    }
                ]
            }
        ]
    }
}
```

 * products 

| Field | Type | Description|
|---|---|---|
|product_id|string| product id | 
| title | string | product title|
|brand_title| string | brand title|
|brand_EN_title| string | brand English  title|
| description| string | product description|
| thumb| string | product thumb path|
|tags | string | product tags |
|pageView | integer  | page view |
|favnum | integer | favor number |
| tearnum | integer | heart broken  number |
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,-1-->no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label


- - -


### 17. punch the clock(/article/cplan) ###

 * Notes: punch c_plan clock  
 * Path: $BASE_URI/article/cplan/clock/:doc_id
 * Method: POST

 * Example :
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/cplan/clock/skin:cplan:57d625a5855bd
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!"
}
```
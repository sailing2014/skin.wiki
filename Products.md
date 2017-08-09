Products API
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
   * 2016/5/27     add tags return field image
   * 2016/6/1        modify filter list param filed_id to doc_id
   * 2016/6/16     add  product praise or tear api
   * 2016/6/17      unify list return data format as list api, recommend_type and safety param added
   * 2016/6/18     -1 means label won't be displayed as user didn't take any or complete test
   * 2016/6/22     add favnumCheck api
   * 2016/7/4       add collect api
   * 2016/8/31     add collectCheck in favnumCheck api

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
|  Product | https://skin.x1.com/v1/| |
|  Test | https://test.skin.x1.com/v1/| |
|  Dev | https://dev.skin.x1.com/v1/|Only for SDCP team |
 
- - -

### 1. Get product tags by uid(product/tags) ###

 * Notes: Get product  tags according users
 * Path: $BASE_URI/product/tags/:uid
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| uid |int  (required) |User Id|
| token |string  (required) |Access Token|

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/tags/1000001
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [
        {
            "tag_id": "skin:product:type:57280911b7f50",
            "title": "防晒",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747ef81d108f.jpg"
        },
        {
            "tag_id": "skin:product:type:57280a87c0485",
            "title": "隔离/遮瑕",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:5736d3471ab42",
            "title": "护手霜",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:572809319468a",
            "title": "洁面",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:57280a9dd5fd2",
            "title": "精华",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:57280a8058b3b",
            "title": "精油",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:57280a7045c9a",
            "title": "面膜",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:57280940930b8",
            "title": "面霜",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f07beca3d.jpg"
        },
        {
            "tag_id": "skin:product:type:5736d3231773e",
            "title": "凝胶/啫喱",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        },
        {
            "tag_id": "skin:product:type:57280a8dd80d6",
            "title": "乳液",
            "image": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5747f06757ebc.jpg"
        }
    ]
}
```

   * data

| Field | Type | Description|
|---|---|---|
| tag_id| string| tag unique id| 
| title | string | tag title|
| image | string | image path|
- - -


### 2. Get default or hot or latest product list by uid(product/list) ###

 * Notes: Get hot or latest product list according users
 * Path: $BASE_URI/product/list?list_type=:list_type&page=:page&size=:size
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| token |string  (required) |Access Token|
| list_type | int (required)| list type. 1-->default,2-->hot,3-->latest|
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,0-->all.default is 0.-1---> no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/list?list_type=1&recommend_type=1
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 1000018,
        "list_type": 1,
       "recommend_type": 1,
        "safety": 0,
        "page": 1,
        "size": 10,
        "total": 267,
        "list": [            
            {
                "product_id": "skin:product:5718aff5565d1",
                "title": "肌肤之钥精华肌底液",
                "brand_title": "宝蕴",
                 "brand_EN_title": "born",
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718aff499122.jpg",
                "tags": ["保湿"],
                "pageView": 1,
                "favnum":1,
               "tearnum":0,
               "recommend_type": 1,
               "safety": 2
            },
            {
                "product_id": "skin:product:5718afea2e081",
                "title": "ORIGINS韦博士灵芝焕能精华素",
                "brand_title": "宝蕴",
                 "brand_EN_title": "born",
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718afe9e69d2.jpg",
                "tags": ["美白"],
                "pageView": 0,
                 "favnum":0,
                "tearnum":0,
                 "recommend_type": 1,
                 "safety": 2
            }
        ]
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
|uid|integer|user id |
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
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,0-->all.default is 0.-1---> no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label

- - -

### 3. Get all product types, usage, brand, or price (product/filters) ###

 * Notes: Get  all product types, usage, brand, or price
 * Path: $BASE_URI/product/filters/:filter_type
 * Method: GET
 * Param :
 
| name | datatype | description |
|---|---|---|
| filter_type | int(required) | filter type. 1-->types,2-->usage,3-->brand,4-->price|


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
https://$BASE_URI/products/filters/3
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "filter_type": 3,
        "brands": {
            "A": [
                {
                    "section": "A",
                    "brand_id": "skin:product:brand:123456",
                    "title": "奥比虹",
                    "EN_title": "ALBION"
                },
                {
                    "section": "A",
                    "brand_id": "skin:product:brand:123455",                
                    "title": "奥利",
                    "EN_title": "COVERMARK"
                }
            ],
            "B": [
                {
                    "section": "B",
                    "brand_id": "skin:product:brand:123416",                    
                    "title": "芭比波浪",
                    "EN_title": "BOBBI BROWN"
                },
                {
                    "section": "B",
                    "brand_id": "skin:product:brand:113416",                  
                    "title": "巴黎欧莱雅",
                    "EN_title": "L'OREAL PARIS"
                }
            ]
        }
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
| brand_id| string| brands unique id | 
| title | string | brand title|
| EN_title| string | English brand title|

- - -

### 4. Search product list by keywords (product/search) ###

 * Notes: Search product list by keywords
 * Path: $BASE_URI/product/search?keywords=:keywords&page=:page&size=:size
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| keywords | string(required)| keyword |
| page| int | default is 1|
| size| int | default is 10|
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,0-->all.default is 0.-1---> no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/products/search?keywords=美白&recommend_type=1
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "keywords": "美白",
       "recommend_type": 1,
        "safety": 0, 
        "page": 1,
        "size": 10,
        "total": 267,
        "list": [           
              {
                "product_id": "skin:product:5718aff5565d1",
                "title": "肌肤之钥精华肌底液",
               "brand_title": "宝蕴",
               "brand_EN_title": "born", 
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718aff499122.jpg",
                "tags": ["保湿"],
                "pageView": 1,
                "favnum":1,
               "tearnum":0,
               "recommend_type": 1,
               "safety": 0
            },
            {
                "product_id": "skin:product:5718afea2e081",
                "title": "ORIGINS韦博士灵芝焕能精华素",
                "brand_title": "宝蕴",
                "brand_EN_title": "born",
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718afe9e69d2.jpg",
                "tags": ["美白"],
                "pageView": 0,
                 "favnum":0,
                "tearnum":0,
                "recommend_type": 1,
                "safety": 0
            }
        ]
    }
}
```

   * data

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


### 5. Search product list by filter condition(product/filter_list) ###

 * Notes: Search product list by condition,at least one of the four parameters type_id,usage_id,brand_id and price_id is not empty 
 * Path: $BASE_URI/product/filter_list?doc_id=:type_id,:usage_id,:brand_id,:price_id&page=:page&size=:size
 * Method: GET
 * Param :
 
| Name | Data Type | Description |
|---|---|---|
| type_id | string | filter type id |
| usage_id | string | filter usage id |
| brand_id | string | filter brand id |
| price_id | string | filter price id |
|page | int | page |
|size| int |size |
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,0-->all.default is 0
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/product/filter_list?doc_id=skin:product:type:57280911b7f50,skin:product:usage:5720369077320&recommend_type=1&safety=0
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "type_id": "skin:product:type:57280911b7f50",
       "usage_id": "skin:product:usage:5720369077320",
       "recommend_type": 1,
        "safety": 0,
        "page": 1,
        "size": 10,
        "total": 267,
         "list": [           
            {
                "product_id": "skin:product:5718aff5565d1",
                "title": "肌肤之钥精华肌底液",
                 "brand_title": "宝蕴",
                  "brand_EN_title": "born",
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718aff499122.jpg",
                "tags": ["保湿"],
                "pageView": 1,
                "favnum":1,
               "tearnum":0,
                 "recommend_type": 1,
                "safety": 0
            },
            {
                "product_id": "skin:product:5718afea2e081",
                "title": "ORIGINS韦博士灵芝焕能精华素",
                 "brand_title": "宝蕴",
                 "brand_EN_title": "born",
                "description": "",
                "thumb": "http://x-dev.oss-cn-hangzhou.aliyuncs.com/skin/5718afe9e69d2.jpg",
                "tags": ["美白"],
                "pageView": 0,
                 "favnum":0,
                "tearnum":0,
                 "recommend_type": 1,
                "safety": 0
            }
        ]
    }
}
```

   * data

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
|recommend_type | integer |  recommend type.1-->fit 适用,2-->unfit慎用,-1 ---> no label
| safety | integer | total number of  pregnant  risky component. 1--->孕妇哺乳期可用, 2 -->孕妇哺乳期慎用,0-->all.default is 0.-1---> no label
- - -


### 6. Get product detail (product/detail) ###

 * Notes: Get product detail
 * Path: $BASE_URI/product/detail/:product_id
 * Method: GET


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
https://$BASE_URI/product/detail/skin:product:123456
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "product_id": "skin:product:123456",
        "title": "梦妆",
        "EN_title": "Mamonde",
        "img": "image_path",
        "description": "清莲净澈温和洁面乳",
        "price": "￥100/170ml",
        "sys_description": "含有莲花提取物，皮肤净化",
        "tags": [
            "美白",
            "保湿"
        ],
        "how_to_use": "在洁面后...",
        "pageview": 258,
         "favnum":100,
         "tearnum":10,
        "comments": 3,
        "total_component": 13
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
| product_id| string| product unique id| 
| title | string| product title |
| EN_title| string | English brand title|
| description | string | |
| img |　string | image path |
| price | string | |
| sys_description | string | |
|tags| string | | 
| how_to_use | stirng | |
| comments| integer | |
| total_component | integer | |

- - -

### 7. Get product component (product/components) ###

 * Notes: Get product component  list
 * Path: $BASE_URI/product/components/:product_id
 * Method: GET


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
https://$BASE_URI/product/components/skin:product:123456
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "product_id": "skin:product:123456",
        "total_component": 13,
        "component": [
            {
                "component_id": "skin:product:component:1456976338",
                "title": "水"
            },
            {
               "component_id": "skin:product:component:1456976138",
                "title": "甘油"
            }
        ]
    }
}
```

   * data

| Field | Type | Description|
|---|---|---|
|product_id | string| product unique id|
|total_component | integer | product total component | 
| component_id| string | component unique id| 
| title | string| component title |

- - -

### 8. Get component  detail(product/component_detail) ###

 * Notes: Get product detail
 * Path: $BASE_URI/product/component_detail/:component_id
 * Method: GET


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
https://$BASE_URI/product/component_detail/skin:product:component:1456976138
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!",
    "component": {"component_id":"skin:product:component:1456976138","title":"水","chemical_formula":"H2O","detail":"水(化学式:H2O)是由氢、氧两种元素组成的无机物,无毒。..."}
}
```

   * data

| Field | Type | Description|
|---|---|---|
| component_id| integer | component unique id| 
| title | string| component title |
| chemical_formula | string | |
| detail | string | |

- - -

### 9. Praise or tear product (product/favnum) ###

 * Notes: Praise product 
 * Path: $BASE_URI/product/favnum
 * Method: PUT
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| product_id | string(required) |product unique id |   
| type | int(required) | -1 or 1. 1 -->praise,-1--> tear |

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
-d '{"uid":1000001,"product_id":""skin:product:8001","type":1}'
https://$BASE_URI/product/favnum
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```

- - -

### 10. Cancel praise or tear (/product/favnum/cancel) ###

 * Notes: Praise product 
 * Path: $BASE_URI/product/favnum?product_id=:product_id&type=:type
 * Method: DELETE
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| product_id | string(required) |product unique id |   
| type | int(required) | -1 or 1. 1 -->praise,-1--> tear |

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/favnum?product_id=skin:product:8005&type=1
```
> Response
```
{
    "errorCode": 0,
    "errorMessage":"Request successful!"
}
```

- - -


### 11. Query  praise or tear  by product id (/product/favnum/:product_id) ###

 * Notes: Query  user whether praise ,tear, and collect   this  product 
 * Path: $BASE_URI/product/favnum/:product_id
 * Method: GET
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| product_id | string(required) |product unique id |   

 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/favnum/skin:product:8005
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "fav": 0,
        "tear": 0,
       "collect":1
    }
}
```

 * data

| Field | Type | Description|
|---|---|---|
| fav| integer | 1-->praise this product,0-->user hasn't praise this product. | 
| tear | integer| 1-->tear this product,0-->user hasn't torn this product. |
| collect | integer| 1-->collected this product,0-->user hasn't collected this product. |
- - -

### 12. Collect product (product/collect) ###

 * Notes: collect product 
 * Path: $BASE_URI/product/collect/:product_id
 * Method: POST
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| product_id | string(required) |product unique id |   

 * Example :
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/collect/skin:product:8370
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
    "errorCode": 490003,
    "errorMessage": "Collect faill! This user collected this product already! "
}
```

- - -

### 13. Cancel collection (/product/collect/cancel) ###

 * Notes: Praise product 
 * Path: $BASE_URI/product/collect/:product_id
 * Method: DELETE
 * Parameters:

| Field | Type | Description|
|---|---|---|
| token | string(required) | user token |
| product_id | string(required) |product unique id |   

 * Example :
> Request
```
curl -X DELETE\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/product/collect/skin:product:8365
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
    "errorCode": 490004,
    "errorMessage": "Cancel collection fail! This user hasn't collected this product yet! "
}
```
- - -

### 14. get collection  list (product/collect/list) ###

 * Notes:  get collection  list 
 * Path: $BASE_URI/product/collect/list
 * Method: GET

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/product/collect/list
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": [
        {
            "product_id": "skin:product:8370",
            "thumb": "http://oss-x-dev.x1.com/skin/57711d8edb038.jpg",
            "title": "红粉玫瑰妆前乳#淡肤",
            "brand_title": "蝶翠诗",
            "brand_EN_title": "DHC"
        },
        {
            "product_id": "skin:product:8365",
            "thumb": "http://oss-x-dev.x1.com/skin/5771202aa40e0.jpg",
            "title": "红粉玫瑰妆前乳#粉红",
            "brand_title": "蝶翠诗",
            "brand_EN_title": "DHC"
        },
        {
            "product_id": "skin:product:22338",
            "thumb": "http://oss-x-dev.x1.com/skin/5770f530c4267.jpg",
            "title": "多维果萃水活嫩白滋养面膜",
            "brand_title": "兰亭",
            "brand_EN_title": "LANTERN"
        },
        {
            "product_id": "skin:product:8368",
            "thumb": "http://oss-x-dev.x1.com/skin/57711d62d61cc.jpg",
            "title": "樱桃果明凝露",
            "brand_title": "蝶翠诗",
            "brand_EN_title": "DHC"
        }
    ]
}
```

   * data

| Field | Type | Description|
|---|---|---|
|product_id|string| product id | 
| title | string | product title|
| thumb| string | product thumb path|
|brand_title| string | brand title|
|brand_EN_title| string | brand English  title|
- - -
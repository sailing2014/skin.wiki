Plan API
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
   * 2016/5/24 plan data structure modified from actions to days
   * 2016/5/24 plan process modifed from total time to training finished days
   * 2016/6/3    plan detail day and step data included
   * 2016/8/9    add video_size field in plan detail api
   * 2016/8/17    add take field in plan detail api when token is sent
   * 2016/11/30    add get plan training record api.
   * 2016/11/30    modify update plan process return param, field ```data``` added.
   * 2016/11/30   modify  plan list return,fields ```circle```,```take```,```today_done``` added
   * 2016/11/30   modify  get plan detail return,plan fields ```circle```,```participant_num```,plan day field ```description``` added
   * 2016/11/30   modify  get user takenplan  list return,field ```take```,```today_done```  added, api param ```list_type``` added
   * 2016/11/30   add get plan taken reason api
   * 2016/12/6      Plan list fields  ```take``` means user has not taken this plan when it equals 0, and it means natural process when it is more than 0
   * 2016/12/6      modify take a plan api return, no process returned.
   * 2016/12/7       modify  plan list return,fields ```image``` added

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


##  API list of Plan 

- - -


### 1. Get tags by uid(plan/tags) ###

 * Notes: Get plan tags according users
 * Path: $BASE_URI/plan/tags
 * Method: GET
 * Parameters :
 
| Name | Data Type | Description |
|---|---|---|
| token |string  (required) |Access Token|

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \
https://$BASE_URI/article/tags
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 10000002,
        "tags": [
            {
                "tag_id": "skin:plan:tag:5742a9b87edc8",
                "title": "防晒"
            },
            {
                "tag_id": "skin:plan:tag:5742a9fbb5556",
                "title": "补水"
            },
            {
                "tag_id": "skin:plan:tag:5742aa0c28529",
                "title": "抗敏"
            },
            {
                "tag_id": "skin:plan:tag:5742aa151f9f2",
                "title": "深度补水"
            },
            {
                "tag_id": "skin:plan:tag:5742aa1d92f21",
                "title": "深层清洁"
            },
            {
                "tag_id": "skin:plan:tag:5742aa3262733",
                "title": "控油"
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


### 2. Get default or hot or latest or default plans  (plan/list) ###

 * Notes: Get recommended plans according user skin test result
 * Path: $BASE_URI/plan/list?list_type=:list_type&page=:page&size=:size
 * Method: GET
 * Parameters:
 
| Name | Data Type | Description |
|---|---|---|
| list_type | int(required) | list type. 1-->default,2-->hot,3-->latest|
| token |string (required) | Access Token |
|page | int | page,default is 1|
|size| int| size, default is 10|

 * Example:
> Request
```shell
curl -X GET \
  -H "Content-Type: application/json" \
  -H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
  https://$BASE_URI/plan/list?list_type=1
```
> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 10000002,
        "list_type": 1,
        "total": 4,
        "page": 1,
        "size": 10,
        "list": [
            {
                "plan_id": "skin:plan:5742bfc102761",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "title": "深度补水计划",
                "body_part": "脸",
                "participant_num": 0,
               "circle":28,
               "take":1,
               "today_done":1
            },
            {
                "plan_id": "skin:plan:5742bd39a2507",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                 "image":"http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "title": "深层清洁计划",
                "body_part": "脸",
                "participant_num": 0,
                 "circle":2,
               "take":0,
               "today_done":1
            },
            {
                "plan_id": "skin:plan:5742bcf2eec98",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                 "image":"http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "title": "天鹅美颈养成记",
                "body_part": "脸",
                "participant_num": 0,
                 "circle":1,
                "take":0,
               "today_done":0
            },
            {
                "plan_id": "skin:plan:573edec43c26d",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                  "image":"http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "title": "护眼计划",
                "body_part": "眼",
                "participant_num": 0,
                "circle":2,
                "take":0,
               "today_done":0
            }
        ]
    }
}
```

  * plans

| Field | Type | Value |
|---|---|---|
| plan_id | string | plan unique id |
| title | string | plan title | 
|body_part| string | plan body part |
| thumb | string | plan thumb path |
| image| string | plan image path |
| participant_num  | integer | number of participant |
| circle| integer |plan total days|
| take| integer |0-->has not taken this plan,1-->has taken the plan, and its value means natural process when its value is more than 0|
| today_done| integer |0-->today's training has not been done,1-->today's training has been done|
--- 

### 3. Search plan list by keywords (plan/search) ###

 * Notes: Search plan list by keywords
 * Path: $BASE_URI/plan/search?keywords=:keywords&page=:page&size=:size
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| keywords | string(required)| keyword |
|page | int | page,default is 1|
|size| int| size, default is 10|

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/search?keywords=美白
```
> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "keywords": "美白",
        "plans": {
            "total": 4,
            "page": 1,
            "size": 10,
            "list": [
                {
                    "plan_id": "skin:plan:5742bfc102761",
                    "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                    "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                    "title": "深度补水计划",
                    "body_part": "脸",
                    "participant_num": 0,
                   "circle":28,
                   "take":1,
                   "today_done":0
                },
                {
                    "plan_id": "skin:plan:5742bd39a2507",
                    "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                     "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                    "title": "深层清洁计划",
                    "body_part": "脸",
                    "participant_num": 0,
                   "circle":2,
                    "take":1,
                     "today_done":1
                },
                {
                    "plan_id": "skin:plan:5742bcf2eec98",
                    "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                   "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                    "title": "天鹅美颈养成记",
                    "body_part": "脸",
                    "participant_num": 0,
                    "circle":1,
                    "take":0,
                    "today_done":0
                },
                {
                    "plan_id": "skin:plan:573edec43c26d",
                    "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                   "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                    "title": "护眼计划",
                    "body_part": "眼",
                    "participant_num": 0,
                    "circle":1,
                   "take":0,
                    "today_done":0
                }
            ]
        }
    }
}
```

 * plans

| Field | Type | Value |
|---|---|---|
| plan_id | string | plan unique id |
| title | string | plan title | 
|body_part| string |　plan body part |
| thumb | string | plan thumb path |
| image| string | plan image path |
| participant_num  | integer | number of participant |
| circle| integer |plan total days|
| take| integer |0-->has not taken this plan,1-->has taken the plan, and its value means natural process when its value is more than 0|
| today_done| integer |0-->today's training has not been done,1-->today's training has been done|
---

### 4. Take a plan (plan) ###

 * Notes: User take a plan
 * Path: $BASE_URI/plan/:plan_id
 * Method: POST
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 

 * Example :
> Request
```
curl -X POST\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/skin:plan:5742bfc102761
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!"    
}
```

---

### 5. Cancel a plan (plan) ###

 * Notes: User cancel a plan
 * Path: $BASE_URI/plan/:plan_id
 * Method: DELETE
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
| plan_id | string(required)| plan id|

 * Example :
> Request
```
curl -X DELETE \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/skin:plan:5742bfc102761
```
> Response
```
  {
    "errorCode": 0,
    "errorMessage": "Request successful!"
  }
```

---

### 6. Plan list that user take (plan/take_list) ###

 * Notes: Plan list that user take
 * Path: $BASE_URI/plan/take_list?list_type=0
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| list_type | int | list type. 0-->ongoing plan,1-->plan circle time passed.Default is 0|
| token | string(required) | access token | 


 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/take_list
```
> Response
```
  {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "uid": 10000002,
        "plans": [
            {
                "plan_id": "skin:plan:5742bfc102761",
                "title": "深度补水计划",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573edd01afc2a.jpg",
                "body_part": "脸",
                "participant_num": 1,
               "circle":1,
               "take":1,
                "today_done":0
            }
        ]
    }
}
```

  * plans

| Field | Type | Value |
|---|---|---|
| plan_id | string | plan unique id |
| title | string | plan title | 
| thumb | string | plan thumb path |
|body_part | string |　plan body part |
| participant_num  | integer | number of participant |
| circle| integer |plan total days|
| take| integer |0-->has not taken this plan,1-->has taken the plan, and its value means natural process when its value is more than 0|
| today_done| integer |0-->today's training has not been done,1-->today's training has been done|
---

###  7. Get a plan detail (plan) ###

 * Notes: Get  plan detail
 * Path: $BASE_URI/plan/:plan_id
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
| plan_id | string(required)| plan id|

 * Example :
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/skin:plan:5742bfc102761
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "plan": {
        "plan_id": "skin:plan:577f543b9f4da",
        "title": "零基础晚间护肤",
        "image": "",
        "take":1,
        "participant_num": 243424234,
        "circle":1,
        "days": [
            {
                "doc_id": "skin:day:577f548ead05f",
                "step": 1,
                "title": "零基础晚间护肤",
                "description":"零基础晚间护肤简介"
                "time": 160,
                "steps": [
                    {
                        "doc_id": "skin:step:577f5d7ea780e",
                        "title": "眼霜涂抹",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f5d72dfa52.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f5d7b9fc79.mp4",
                        "video_size": 514443,
                        "time": 6,
                        "description": "将眼霜均匀涂抹打开",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "眼部",
                        "tips": "眼霜涂抹均匀",
                        "step": 0
                    },
                    {
                        "doc_id": "skin:step:577f55224e619",
                        "title": "洁面后续",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f5516e9937.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f5520ab52f.mp4",
                        "video_size": 469118,
                        "time": 8,
                        "description": "用毛巾（或纸巾）轻轻从额头至脸颊至下巴将水份吸干。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "全脸",
                        "tips": "动作轻揉，以按压方式吸干水分",
                        "step": 1
                    },
                    {
                        "doc_id": "skin:step:577f59bb24645",
                        "title": "化妆水拍打法",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f59ad59ded.jpg",
                        "image": "",
                        "video": "",
                        "video_size": 0,
                        "time": 14,
                        "description": "将爽肤水倒入掌心，用双手掌心从额头轻拍脸颊、下巴至脖子，轻拍至吸收。（因眼部肌肤较薄，不建议将爽肤水拍至眼部）重复5次。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "因眼部肌肤较薄，不建议将爽肤水拍至眼部 ,力度不易过重，轻拍至吸收",
                        "step": 2
                    },
                    {
                        "doc_id": "skin:step:577f5e21e23d0",
                        "title": "眼霜圈画法",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f5e132f30f.jpg",
                        "image": "",
                        "video": "",
                        "video_size": 0,
                        "time": 4,
                        "description": "双手无名指指腹从眼角打圈至眼尾至眼角，重复5次。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "眼部",
                        "tips": "力度不宜过重，轻轻打圈为佳",
                        "step": 4
                    },
                    {
                        "doc_id": "skin:step:577f5fe3132b2",
                        "title": "精华涂抹",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f5fd491e2a.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f5fe0c8696.mp4",
                        "video_size": 574797,
                        "time": 9,
                        "description": "将精华五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "精华涂抹均匀",
                        "step": 5
                    },
                    {
                        "doc_id": "skin:step:577f601e6a754",
                        "title": "精华按压法",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f600d9b806.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f601ddfc57.mp4",
                        "video_size": 483464,
                        "time": 5,
                        "description": "用双手掌心从额头按压至脸颊、下巴，重复5次。",
                        "difficulty_level": 1,
                        "tools": "",
                        "body_part": "脸部",
                        "tips": "按压力度以轻按为准",
                        "step": 6
                    },
                    {
                        "doc_id": "skin:step:577f605edca41",
                        "title": "乳液涂抹",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f60524a49a.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f605e23953.mp4",
                        "video_size": 377405,
                        "time": 12,
                        "description": "将乳液五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "乳液涂抹均匀",
                        "step": 7
                    },
                    {
                        "doc_id": "skin:step:577f609a7d9cc",
                        "title": "乳液拍打法",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f608d34f10.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f60990aca7.mp4",
                        "video_size": 913236,
                        "time": 5,
                        "description": "双手指腹从额头轻拍至脸颊至脖子，重复5次",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "拍打力度不宜过重，轻拍为佳",
                        "step": 8
                    },
                    {
                        "doc_id": "skin:step:577f60d9d1ccc",
                        "title": "面霜涂抹",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f60ca443cb.jpg",
                        "image": "",
                        "video": "",
                        "video_size": 0,
                        "time": 11,
                        "description": "将面霜五点式（额头、鼻子、脸颊、下巴）抹开，双手掌心从额头涂抹至脸颊、下巴至脖子。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "面霜涂抹均匀",
                        "step": 9
                    },
                    {
                        "doc_id": "skin:step:577f610ec757f",
                        "title": "面霜提拉法",
                        "thumb": "http://oss-x-dev.x1.com/skin/577f610550d38.jpg",
                        "image": "",
                        "video": "http://oss-x-dev.x1.com/skin/577f610da8421.mp4",
                        "video_size": 424464,
                        "time": 6,
                        "description": "双手指腹分别从下巴提拉至发际线，从脸颊提拉至发际线，额头从下往上提拉至发际线，重复5次。",
                        "difficulty_level": 1,
                        "tools": "无",
                        "body_part": "脸部",
                        "tips": "按肌肤纹理轻轻提拉至发际线",
                        "step": 10
                    }
                ]
            }
        ]
    }
}
```
   * plan

| Field | Type | Value |
|---|---|---|
| plan_id | string | plan id |
| title | string | plan title |
| image| string | plan image path|
| take| integer |0-->has not taken this plan,1-->has taken the plan, and its value means natural process when its value is more than 0|

    * days

    | Field | Type | Value |
|---|---|---|
| step| integer | day sequence |
| title| string| day title|
|time| int | day video total time,unit is second | 
|doc_id| string | day id|
 
    * steps

| Field | Type | Value |
|---|---|---|
|doc_id| string | step id|
| title| string| step title|
|thumb| string | step thumb uri|
|image| string | step image uri|
|video|string | step vide uri|
|video_size|string | step video content length, unit is BYTE|
|time| int | day video total time,unit is second | 
|description|string | step description|
|difficulty_level|integer| step difficulty level|
|tools|string | step tools|
|body_part|string | step body part|
|tips|string | step tips|
| step| integer | step sequence |
---
### 8. Get a plan detail tips(plan/tips) ###

 * Notes: Get  plan detail
 * Path: $BASE_URI/plan/tips/:plan_id
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| plan_id | string(required)| plan id|

 * Example :
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
https://$BASE_URI/plan/tips/skin:plan:5742bfc102761
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "plan_id": "skin:plan:5742bfc102761",
        "title": "深度补水计划",
        "description": "熬夜情绪波动大。。。。。",
        "difficulty_level": 3,
        "tools": "",
        "circle": 5,
        "principle": "赶走颈部皱纹",
        "fit": "颈部有细纹这",
        "tips": "强度中等,不适应调整或停止"
    }
}
```
   * data

| Field | Type | Value |
|---|---|---|
| plan_id | string | plan id |
| title | string | plan title |
| description | string | plan description |
| difficulty_level | integer | difficulty level |
| tools| string| plan tools|
|circle| int | plan total days | 
|principle | string | |
|fit | string | people fit this plan |
| tips | string | plan tips |

---


### 9. Get a plan day(plan/day) ###

 * Notes: Get  plan detail
 * Path: $BASE_URI/plan/day/:doc_id
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| doc_id | string(required)| plan days id|

 * Example :
> Request
```
curl -X GET \
-H "Content-Type: application/json" \
https://$BASE_URI/plan/day/skin:day:573eda187daa6
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "doc_id": "skin:day:573eda187daa6",
        "title": "排毒护理",
        "time": 90,
        "steps": [
            {
                "step": 1,
                "title": "眼霜涂抹",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecd5243b43.png",
                "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecd5243b43.png",
                "video": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecbd286239.mp4",
                "time": 50,
                "description": "将眼霜涂抹均匀",
                "difficulty_level": 1,
                "tools": "",
                "body_part": "眼睛",
                "tips": "将眼霜涂抹均匀"
            },
            {
                "step": 2,
                "title": "颈部护理",
                "thumb": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecd5243b43.png",
                "image": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecd5243b43.png",
                "video": "http://qiwo-dev.oss-cn-hangzhou.aliyuncs.com/skin/573ecbd286239.mp4",
                "time": 40,
                "description": "将眼霜涂抹均匀",
                "difficulty_level": 3,
                "tools": "",
                "body_part": "眼睛",
                "tips": "将眼霜涂抹均匀"
            }
        ]
    }
}
```
   * data

| Field | Type | Value |
|---|---|---|
| doc_id | string | plan day id |
| title | string | day title |
| time| int| day video total time,unit is second |

  * steps

| Field | Type | Value |
|---|---|---|
| step| integer | day action step|
| title| string| day action title|
| thumb | string| day action thumb path | 
| image| string| day action image path | 
| video | string| day action video path | 
| time| string| day action thumb path | 
| description| string |day action description |
difficulty_level| int |  | 
|tools | string | |
|body_part | string | action body part |
|tips |　string | action tips|
---

 ### 10. ~~Get user plan process (plan/process)~~ ### 

 * Notes: query user plan process
 * Path: $BASE_URI/plan/process/:plan_id
 * Method: GET
 * Parameters :
 
    | Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
|plan_id | string(required) | plan id | 

 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/process/skin:plan:5742bfc102761
```
> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "process": {
        "uid": 10000002,
        "plan_id": "skin:plan:5742bfc102761",
        "done": 0
    }
}
```
   * process

| Field | Type | Value |
|---|---|---|
| plan_id| string| plan id|
| done| integer | number of training finished days| 

---

### 11. Update user plan process (plan/process) ###

 * Notes: update user learn process
 * Path: $BASE_URI/plan/process/:plan_id
 * Method: PUT
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
|plan_id | string(required) | plan id | 

 
 * Example :
> Request
```
curl -X PUT\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/process/skin:plan:5742bfc102761
```
> Response
```
 {
    "errorCode": 0,
    "errorMessage": "Request successful!",
   "data":"今天的护肤计划已完成,护肤需要您每天不断的坚持哦~"
}
``` 
---

### 12. Get user plan record(plan/record) ###

 * Notes: Get user plan record
 * Path: $BASE_URI/plan/record/:plan_id
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
|plan_id | string(required) | plan id | 

 
 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/plan/skin:plan:5742bfc102761
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "plan_id": "skin:plan:577f543b9f4da",
        "days": [
            {
                "doc_id": "skin:day:577f548ead05f",
                "step": 1,
                "status": 1
            },
            {
                "doc_id": "skin:day:577f548ead15f",
                "step": 2,
                "status": -1
            },
            {
                "doc_id": "skin:day:577f548eadw5f",
                "step": 3,
                "status": 0
            }
        ]
    }
}
```

 * status

|  Value | Description |
|---|---|
| 1| finished on time |
| 0| to be done.|
| -1| skip over this day|
---

### 13. Get why this plan shoud be taken(plan/) ###

 * Notes: Get user plan record
 * Path: $BASE_URI/plan/reason/:plan_id
 * Method: GET
 * Parameters :
 
| Name| Data Type | Description |
|---|---|---|
| token | string(required) | access token | 
|plan_id | string(required) | plan id | 

 
 * Example :
> Request
```
curl -X GET\
-H "Content-Type: application/json" \
-H "TOKEN: sess::a4dc3cdc9745b0cbaa7e9706f1459cf7" \ 
https://$BASE_URI/plan/plan/skin:plan:5742bfc102761
```
> Response
```
{
    "errorCode": 0,
    "errorMessage": "Request successful!",
    "data": {
        "plan_id": "skin:plan:577f543b9f4da",       
        "title":"零基础晚间护肤课程为什么值得您参加",
        "content":"爱惜自己，遇见更美好的自己"
    }
}
```
---
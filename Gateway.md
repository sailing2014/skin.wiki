### Gateway API ###

## Overview ##

 * Domain
   * skin.x.com

 * Protocol
   * https

 * Version
    * Current: v0.1
 * Change log
    * 2016/6/10 modify binding way  bluetooth
    * 2016/6/16 modify device upload param
    * 2016/8/19  modify device login return,p2pUid and p2pPwd deleted
    * 2016/8/22 add device reset api
    * 2016/10/25  add skin water analytics value

 * Base URI
 
 
|ENV | Base URI | Comment |
| ---|---|---|
| Product | [https://skin.x.com/v1/] | request Certificate |
| Test | [https://test-skin.x.com/v1/]| request Certificate |
| Dev | [https://dev-skin.x.com/v1/] |Only for cloud team |


## API List ##

### 1.1 Gateway Register (gateway) ###

 * Notes: Device register.
 * Path: $BASE_URI/gateway/register
 * Method: POST
 * Parameters :
 
| Name | Data Type    | Value or Limited | Description   |
| ---|---|---|---|
| mac  |string(required) |           | device mac address |
| uid |int(required) | \S{8,64}| user id for binding |
| bta  |string(required) |           | device bluetooth address |

* Example:  

> Request:
```
curl -X POST -H "Content-Type: application/json" -d '{
    "bta":"001a7db1b737",
    "mac":"8C18D99FFD76",
    "uid":10000008
}' "https://dev-skin.x.com/v1/gateway/"
```

>  Return   
```
{    
    "errorCode": 0,
    "errorMessage": "Request successful!",    
    "data": {       
       "uid": 10000008,
       "bta":"001a7db1b737",
       "mac": "8C18D99FFD76"
    }
}
```

### 1.2 Gateway Reset  ###

 * Notes: Device reset.
 * Path: $BASE_URI/gateway/:bta
 * Method: DELETE
 * Parameters :
 
| Name | Data Type    | Value or Limited | Description   |
| ---|---|---|---|
| bta  |string(required) |           | device bluetooth address |

* Example:  

> Request:
```
curl -X DELETE  "https://dev-skin.x.com/v1/gateway/001a7db1b737"
```

>  Return   
```
{    
    "errorCode": 0,
    "errorMessage": "Request successful!"
}
```

### 1.3 Upload image (gateway/upload/image) ###

 * Notes: Device upload image.
 * Path: $BASE_URI/gateway/upload/image
 * Method: POST
 * Parameters :
 
| Name | Data Type    | Value or Limited | Description   |
| ---|---|---|---|
| bta  |string(required) |         | device bluetooth address |
| file | image(required) |        | image from device |
| type | int(required) | [1,2,3] | light type. 1-->white light(白光),2-->polarized light(偏振光),3--> ultraviolet light(紫外光)|
| body_part | int(required) | [1,2,3,4] | body_part .1 is forehead(额头), 2 is canthus(眼角),3 is cheek(脸颊),4 is nose(鼻翼)|
| auto | int | [0,1] | photograph way,default is 0. 0 is manual way(手动),1 is automatic way(全自动). | 
|  time| int(required) |  | unix  timestamp, this is used to flag a image with 3 light types.(同一部位的的3种光下的照片同一时间戳值,同理,全自动拍摄下的3*4张图片传同一时间戳)  | 
|water| float | 0-100 |water value uploaded when light type is 3.|

  * Example

> Request

```
curl -X POST -H "Content-Type: multipart/form-data"  -F "file=@2016010222220.png"  -F "bta=001a7db1b737"  -F "type=1"  -F "body_part=1" -F "auto=0" -F "time=1465874883"   "https://dev-skin.x.com/v1/gateway/upload/image"

```

> Return

```
{
  "errorCode": 0,
  "errorMessage": "Request successful!"
}
```
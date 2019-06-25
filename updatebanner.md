# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/banner/update
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|id|banner id|
|desc|描述信息|
|img| 图片地址|
|url| 跳转地址|
|pos| 展示位置，首页固定为home|


#### 返回值 json
```javascript
 {
    "code": 1000,
    "msg": "success",
    "data": {
        "id": 2,
        "desc": "aaaaaaa",
        "img": "https://wx3.sinaimg.cn/mw690/62c49aa6gy1g2dtdp7tmjj20td11etgu.jpg",
           
        "url": "http://baidu.com",
        "created_at": "2019-04-28 10:46:11",
        "updated_at": "2019-04-28 10:46:11"
    }
}
```
# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/banner/list
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|pos|可传，可不传，首页为home|

#### 返回值 json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": {
        "pos": "home",
        "desc": "home",
        "images": [
            {
                "id": 2,
                "desc": "bannerandwulin",
                "img": "https://sfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com/AnticipateGloryV2/Banner/img/banner2.jpg",
                "url": "https://weixueservice-welearning.synapse-ai.cn/frontend/app/index.html#/pages/image?image=https%3A%2F%2Fsfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com%2FAnticipateGloryV2%2FBanner%2Fimg%2Fdetail.png&title=%E8%AF%A6%E6%83%85%E9%A1%B5"
            },
            {
                "id": 3,
                "desc": "cccccccccccccc",
                "img": "aaaaaaaaaaaaaaa",
                "url": "bbbbbbbbbbbbbb"
            }
        ]
    }
}
```
# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/banner/update
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|id|固定：2|
|desc|描述信息|
|images|banner内容，urlencode之后的json串，[{"img":"https:\/\/sfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com\/AnticipateGloryV2\/Banner\/img\/banner-Superman.png","url":"https:\/\/weixueservice-welearning.synapse-ai.cn\/frontend\/DoubleSuperman\/index.html","desc":""},{"img":"https:\/\/sfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com\/AnticipateGloryV2\/Banner\/img\/banner2.jpg","url":" https:\/\/weixueservice-welearning.synapse-ai.cn\/frontend\/app\/index.html#\/pages\/image?image=https%3A%2F%2Fsfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com%2FAnticipateGloryV2%2FBanner%2Fimg%2Fdetail.png&title=%E8%AF%A6%E6%83%85%E9%A1%B5","desc":""},{"img":"https:\/\/sfa-tenant-novowxy.oss-cn-beijing.aliyuncs.com\/AnticipateGloryV2\/Banner\/img\/banner-%CE%B2.png","url":"https:\/\/weixueservice-welearning.synapse-ai.cn\/frontend\/BetaDefend\/index.html#\/pages\/BetaDefend\/index","desc":""}] json串中包含多个图片信息，每个图片信息包含img，desc，url字段|

#### 返回值 json
```javascript
 {
    "code": 1000,
    "msg": "success",
    "data": {
        "id": 2,
        "desc": "aaaaaaa",
        "images": [
            "https://wx3.sinaimg.cn/mw690/62c49aa6gy1g2dtdp7tmjj20td11etgu.jpg",
            "https://wx1.sinaimg.cn/mw690/62c49aa6gy1g2dtdpaeb2j20td11ejxy.jpg"
        ],
        "url": "http://baidu.com",
        "created_at": "2019-04-28 10:46:11",
        "updated_at": "2019-04-28 10:46:11"
    }
}
```
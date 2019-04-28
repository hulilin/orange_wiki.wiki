# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/task/add
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|title | 标题 |
|desc|描述|
|images|图片，逗号分隔多个|
|files|文件，json格式"files": {
                "type": "pdf",
                "url": "https://wx3.sinaimg.cn/mw690/858ea3b0ly1g2cui4qw34j22bc1jke83.jpg"
            },|
|type|任务类型|
|step|任务期数|

#### 返回值 json
```javascript
 {
    "code": 1000,
    "msg": "success",
    "data":[]
}
```
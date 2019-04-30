# 获取任务列表
    https://weixueservice-welearning.synapse-ai.cn/api/doc/infolist
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| type | 任务类型： |


#### 返回值json
```javascript
   {
    "code": 1000,
    "msg": "success",
    "data": [
        {
            "id": 1,
            "title": "aaaaaa",
            "desc": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
            "images": [
                "https://wx1.sinaimg.cn/mw690/858ea3b0ly1g2cui10m8tj22bc1jkx6q.jpg",
                "https://wx3.sinaimg.cn/mw690/858ea3b0ly1g2cui4qw34j22bc1jke83.jpg"
            ],
            "files": {
                "type": "pdf",
                "url": "https://wx3.sinaimg.cn/mw690/858ea3b0ly1g2cui4qw34j22bc1jke83.jpg"
            },
            "type": 1,
            "step": 1,
            "created_at": "2019-04-23 22:44:25",
            "updated_at": "2019-04-23 22:50:47"
        }
    ]
}
```

# 首页引导
    https://weixueservice-welearning.synapse-ai.cn/api/task/homeguide

#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，此次固定位1002|
#### 返回值json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": {
        "show_lottery": 0, //等于1 先展示抽奖，等于0，直接展示广告
        "ads": { //广告内容
            "id": 33,
            "image": "https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1556032594241&di=9615b985733546ba53a02c984b20e764&imgtype=0&",
            "url": "http://baidu.com",
            "created_at": "2019-04-23 20:29:24",
            "updated_at": "0000-00-00 00:00:00",
            "start_time": "0000-00-00 00:00:00",
            "end_time": "0000-00-00 00:00:00",
            "status": 1,
            "desc": "aaaaaaa"
        }
    }
}
```


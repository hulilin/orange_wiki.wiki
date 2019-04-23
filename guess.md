# 获取分组
    https://weixueservice-welearning.synapse-ai.cn/api/task/guess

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
        "result": "true",
        "lottery": {
            "title": "幸运",
            "score": 2
        }
    }
}
```


# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/daily/monthsign
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| year | 年，不传默认当年 |
|month | 月，不传默认当月|

#### 返回值 json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": [
        {
            "id": 9,
            "uid": 1,
            "date": "2019-04-23",
            "state": 0,
            "created_at": "2019-04-23 20:25:15",
            "updated_at": "2019-04-24 11:26:54"
        },
        {
            "id": 10,
            "uid": 1,
            "date": "2019-04-24",
            "state": 0,
            "created_at": "2019-04-24 11:27:04",
            "updated_at": "2019-04-24 11:27:04"
        }
    ]
}
```
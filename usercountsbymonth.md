# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/daily/usercountsbymonth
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
    "data": {
        "region": {
            "id": 35,
            "name": "DBD-华北大区-北京1-01",
            "parent_region": {
                "id": 29,
                "name": "华北大区",
                "parent_region": 0
            }
        },
        "users": [
            {
                "info": {
                    "id": 1,
                    "initial": "V_CHENHAO",
                    "figure_id": 1,
                    "name": "chenhao",
                    "gender": 1,
                    "role": 0,
                    "team_id": 1,
                    "region_id": 35,
                    "type": 0,
                    "created_at": "2019-04-09 20:07:40",
                    "updated_at": "2019-04-19 18:55:24",
                    "score": 75,
                    "initial_tolower": "v_chenhao",
                    "avatar": "http://p.qlogo.cn/bizmail/icMpzQqNgDfoxcwPWHXS04xxhgibNhBvKHN13sbricoEnwEy6gFDvoe4g/0"
                },
                "count": 3
            }
        ]
    }
}
```
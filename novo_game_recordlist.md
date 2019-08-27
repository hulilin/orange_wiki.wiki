# 答题
    https://weixueservice-welearning.synapse-ai.cn/novo/game/recordlist
#### 参数（POST）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，这里固定1003|

#### 返回值json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": [
        {
            "id": 1,
            "uid": 1,
            "event_id": 1003,
            "created_at": "2019-08-27 20:01:31",
            "updated_at": "2019-08-27 20:01:31",
            "status": 0,
            "user": {
                "id": 1,
                "initial": "V_CHENHAO",
                "figure_id": 1,
                "name": "chenhao",
                "gender": 1,
                "role": 0,
                "team_id": 1,
                "region_id": 72,
                "type": 0,
                "created_at": "2019-04-09 20:07:40",
                "updated_at": "2019-06-28 10:39:35",
                "score": 75,
                "initial_tolower": "v_chenhao",
                "powers": "1,2"
            }
        },
        {
            "id": 2,
            "uid": 1,
            "event_id": 1003,
            "created_at": "2019-08-27 20:02:25",
            "updated_at": "2019-08-27 20:02:25",
            "status": 1,
            "user": {
                "id": 1,
                "initial": "V_CHENHAO",
                "figure_id": 1,
                "name": "chenhao",
                "gender": 1,
                "role": 0,
                "team_id": 1,
                "region_id": 72,
                "type": 0,
                "created_at": "2019-04-09 20:07:40",
                "updated_at": "2019-06-28 10:39:35",
                "score": 75,
                "initial_tolower": "v_chenhao",
                "powers": "1,2"
            }
        }
    ]
}
```

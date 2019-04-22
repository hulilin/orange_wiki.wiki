# 获取分组
    https://weixueservice-welearning.synapse-ai.cn/api/activity/getteam

#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|uid|用户id|
|event_id|活动id，此次固定位1001|
#### 返回值json
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": [
        {
            "id": 1,
            "initial": "V_CHENHAO",
            "figure_id": 1,
            "name": "chenhao",
            "gender": 1,
            "role": 0,
            "team_id": 1,
            "region_id": 0,
            "type": 0,
            "created_at": "2019-04-09 20:07:40",
            "updated_at": "-0001-11-30 00:00:00",
            "team": {
                "id": 1,
                "name": "team11111",
                "created_at": "2019-04-09 20:10:18",
                "score": null,
                "beta_score": null
            },
            "figure": {
                "id": 1,
                "image_str": "https://ss1.bdstatic.com/70cFuXSh_Q1YnxGkpoWK1HF6hhy/it/u=1294535311,271902196&fm=26&gp=0.jpg",
                "name": "33"
            }
        }
    ]
}
```


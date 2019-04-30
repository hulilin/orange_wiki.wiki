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
            "id": 3,
            "title": "aaaaaaa",
            "desc": "",
            "content": "",
            "files": "[\"\"]",
            "ext": "",
            "uid": 1,
            "created_at": "2019-04-30 10:46:55",
            "updated_at": "2019-04-30 10:46:55",
            "type": 4,
            "url": "",
            "images": "[\"\"]",
            "user": {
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
                "initial_tolower": "v_chenhao"
            }
        }
    ]
}
```

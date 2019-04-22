
# 获取问题列表
    https://weixueservice-welearning.synapse-ai.cn/api/activity/question/1001
#### 参数（GET）
    无
##### 返回值
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": [
        {
            "id": 5,
            "type": 1,
            "content": {
                "question": "测试问题1",
                "options": {
                    "1": "选项1",
                    "2": "选项2",
                    "3": "选项3"
                }
            },
            "created_at": "2019-04-08 17:16:59",
            "updated_at": "2019-04-08 17:16:59",
            "event_id": 1001,
            "answer": {
                "id": 1,
                "uid": 1,
                "team_id": 0,
                "question_id": 5,
                "type": 0,
                "content": {
                    "options": 1
                },
                "created_at": "2019-04-08 19:01:24",
                "updated_at": "-0001-11-30 00:00:00",
                "event_id": 1001
            }
        },
        {
            "id": 6,
            "type": 1,
            "content": {
                "question": "测试问题2",
                "options": {
                    "1": "选项1",
                    "2": "选项2",
                    "3": "选项3"
                }
            },
            "created_at": "2019-04-08 17:17:17",
            "updated_at": "2019-04-08 17:17:17",
            "event_id": 1001,
            "answer": []
        }
    ]
}
```
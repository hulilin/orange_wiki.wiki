
# 获取问题列表
    https://weixueservice-welearning.synapse-ai.cn/novo/question/doc
#### 参数（GET）
    |参数|说明|
     |---|---|
     |event_id|题库id，从绝佳攻略详细信息中获取 event_id字段|
##### 返回值
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": [
        {
            "id": 5,
            "type": 1,  // 1单选  2多选
            "content": {
                "question": "测试问题1",
                "options": {
                    "1": "选项1",
                    "2": "选项2",
                    "3": "选项3"
                }
            },
           
            "event_id": 1001,
            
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
           
        }
    ]
}
```
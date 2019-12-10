
# 获取问题列表
    https://weixueservice-welearning.synapse-ai.cn/novo/question/game
#### 参数（GET）
    |event_id|1301|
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
           "answer" : "A",
            "event_id": 1001,
            
        },
       
    ]
}
```
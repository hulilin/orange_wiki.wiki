# 录入题目
    https://weixueservice-welearning.synapse-ai.cn/novo/question/create
#### 参数（POST）
| 参数名 | 描述 |
|----|----|
|question_id|修改某道题时传此参数|
|event_id|活动id,自定义累加不重复，从1300开始即可|
|question|问题|
|options| 选项，json串,{"A":"\u7b54\u68481","B":"\u7b54\u68482","C":"\u7b54\u68483","D":"\u7b54\u68484"}
|answer| 正确答案，如单选A，多选A,B（英文逗号分隔)
|type| 1单选，2多选|
#### 返回值json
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
       
    ]
}
```

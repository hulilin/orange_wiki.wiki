# 答题
    https://weixueservice-welearning.synapse-ai.cn/novo/question/answer
#### 参数（POST）
| 参数名 | 描述 |
|----|----|
|event_id|活动id|
|data|答题内容，json格式{{"question_id":1,"answer":1}} question_id为问题id，answer为问题用户选项，所有题目全部答完后做一次提交
#### 返回值json
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": {
        "1064": {
            "state": 1,  // 1成功，0 失败
            "answer": "1,2,3,4", //正确答案
            "user_selected": "1,2,3,4" // 用户选择的答案
        }
    }
}
```

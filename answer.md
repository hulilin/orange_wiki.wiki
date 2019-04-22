# 答题
    https://weixueservice-welearning.synapse-ai.cn/api/activity/answer
#### 参数（POST）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，此次固定位1001|
|data|答题内容，json格式{{"question_id":1,"answer":1}} question_id为问题id，answer为问题用户选项，所有题目全部答完后做一次提交
#### 返回值json
```javascript
{
    "code": 1001,
    "msg": "The given data was invalid.",
    "data": []
}
```

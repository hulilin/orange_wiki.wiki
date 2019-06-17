# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/log/addexporttask
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|type|1：预混总列表|
|其他字段自定义|如预混总表，需要传start_time, end_time， chaobai_id, renwu_id,分别代表起始时间，截止时间，本期超拜的id，预见任务的id|
#### 返回值 json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": []
}

```
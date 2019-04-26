# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/log/add
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|loc|页面地址，页面地址如task/list = task_list 把斜杠转成下划线|
|param|参数，用参数名:参数值,参数名:参数值的方式|
|time|记录时长|
|action|具体行为：read，click，等自定义|
|ext|其他自定义，字符串即可|

#### 返回值 json
```javascript
{
    "code": 1000,
    "msg": "success",
    "data": []
}

```
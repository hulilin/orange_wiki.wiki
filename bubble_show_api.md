# 气泡提醒 
    http://weixueservice-welearning.synapse-ai.cn/api/bubble/show

- 每调用一次，展示次数减1，展示次数后端代码写死，1003展示次数为1

#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| type | 1003 |


```json
{
    code: 1000,
    msg: "success",
    data: {
        display: 0 // 0不展示，1展示
    }
}
```
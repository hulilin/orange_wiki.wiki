### feed列表下载

#### API
    https://weixueservice-welearning.synapse-ai.cn/feed/download


#### 参数（GET)
| 参数名 | 描述 |
|----|----|
| task_id | 任务id，不传返回全部 |
| start | 开始时间(格式:2019-06-19)，必填 |
| end | 结束时间(格式:2019-06-19)，不包括当前天，结果集区间 [start, end)，如果不传，默认当天 |



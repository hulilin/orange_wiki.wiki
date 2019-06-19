### feed列表

#### API
    https://weixueservice-welearning.synapse-ai.cn/feed/list


#### 参数（GET)
| 参数名 | 描述 |
|----|----|
| type | 1任务，2为访问， 不传返回全部 |
| task_id | 任务id，不传返回全部 |
| state | 0 普通 1 为精选 不传返回全部 |
| uid | 用户id: 不传默认所有用户的feed |
| region_id | 区域id: 不传默认所有区域的feed | 
| start | 开始时间(格式:2019-06-19) |
| end | 结束时间(格式:2019-06-19)，不包括当前天，结果集区间 [start, end) |



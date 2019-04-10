# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/user/loginuser
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| code | 微信oauth code |


# 获取问题列表
    https://weixueservice-welearning.synapse-ai.cn/api/activity/question/1001
#### 参数（GET）
    无

# 答题
    https://weixueservice-welearning.synapse-ai.cn/api/activity/answer
#### 参数（POST）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，此次固定位1001|
|data|答题内容，json格式{{"question_id":1,"answer":1}} question_id为问题id，answer为问题用户选项，所有题目全部答完后做一次提交


# 获取答题状态
    https://weixueservice-welearning.synapse-ai.cn/api/activity/answerstatus
#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，此次固定位1001|
|uid|用户id|


# 获取分组
    https://weixueservice-welearning.synapse-ai.cn/api/activity/getteam

#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|uid|用户id|

# 设置分组名
    https://weixueservice-welearning.synapse-ai.cn/api/activity/setteamname
   
#### 参数（POST）
| 参数名 | 描述 |
|----|----|   
|team_id|组id|
|name|组名|

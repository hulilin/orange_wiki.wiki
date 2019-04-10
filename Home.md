# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/user/loginuser
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| code | 微信oauth code |

#### 返回值json
```javascript
   {
    "code": 1000,
    "msg": "success",
    "data": {
        "errcode": 0,
        "errmsg": "ok",
        "userid": "V_CHENHAO",
        "name": "陈昊",
        "department": [
            1351
        ],
        "position": "",
        "mobile": "18911207197",
        "gender": "1",
        "email": "",
        "avatar": "http://p.qlogo.cn/bizmail/icMpzQqNgDfoxcwPWHXS04xxhgibNhBvKHcL0Vd3Oeck4n5RTKpRLEpA/",
        "status": 1,
        "isleader": 0,
        "english_name": "",
        "telephone": "",
        "enable": 1,
        "hide_mobile": 0,
        "order": [
            0
        ],
        "external_profile": {
            "external_attr": [],
            "external_corp_name": ""
        },
        "qr_code": "https://open.work.weixin.qq.com/wwopen/userQRCode?vcode=vca78a67e1fd947aae",
        "alias": "",
        "is_leader_in_dept": [
            0
        ],
        "address": "",
        "region": 1
    }
}
```


# 获取问题列表
    https://weixueservice-welearning.synapse-ai.cn/api/activity/question/1001
#### 参数（GET）
    无
##### 返回值
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": [
        {
            "id": 5,
            "type": 1,
            "content": {
                "question": "测试问题1",
                "options": {
                    "1": "选项1",
                    "2": "选项2",
                    "3": "选项3"
                }
            },
            "created_at": "2019-04-08 17:16:59",
            "updated_at": "2019-04-08 17:16:59",
            "event_id": 1001,
            "answer": {
                "id": 1,
                "uid": 1,
                "team_id": 0,
                "question_id": 5,
                "type": 0,
                "content": {
                    "options": 1
                },
                "created_at": "2019-04-08 19:01:24",
                "updated_at": "-0001-11-30 00:00:00",
                "event_id": 1001
            }
        },
        {
            "id": 6,
            "type": 1,
            "content": {
                "question": "测试问题2",
                "options": {
                    "1": "选项1",
                    "2": "选项2",
                    "3": "选项3"
                }
            },
            "created_at": "2019-04-08 17:17:17",
            "updated_at": "2019-04-08 17:17:17",
            "event_id": 1001,
            "answer": []
        }
    ]
}
```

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

# 获取答题状态
    https://weixueservice-welearning.synapse-ai.cn/api/activity/answerstatus
#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|event_id|活动id，此次固定位1001|
|uid|用户id|
#### 返回值
```javascript
{
    "code": 1000,
    "msg": "success.",
    "data": true
}
```


# 获取分组
    https://weixueservice-welearning.synapse-ai.cn/api/activity/getteam

#### 参数（GET）
| 参数名 | 描述 |
|----|----|
|uid|用户id|
#### 返回值json
```javascript
{
    "code": 1000,
    "msg": "sucess",
    "data": [
        {
            "id": 1,
            "initial": "V_CHENHAO",
            "figure_id": 1,
            "name": "chenhao",
            "gender": 1,
            "role": 0,
            "team_id": 1,
            "region_id": 0,
            "type": 0,
            "created_at": "2019-04-09 20:07:40",
            "updated_at": "-0001-11-30 00:00:00",
            "team": {
                "id": 1,
                "name": "team11111",
                "created_at": "2019-04-09 20:10:18",
                "score": null,
                "beta_score": null
            },
            "figure": {
                "id": 1,
                "image_str": "https://ss1.bdstatic.com/70cFuXSh_Q1YnxGkpoWK1HF6hhy/it/u=1294535311,271902196&fm=26&gp=0.jpg",
                "name": "33"
            }
        }
    ]
}
```

# 设置分组名
    https://weixueservice-welearning.synapse-ai.cn/api/activity/setteamname
   
#### 参数（POST）
| 参数名 | 描述 |
|----|----|   
|team_id|组id|
|name|组名|

```javascript
{
    "code": 1001,
    "msg": "The given data was invalid.",
    "data": []
}
```
# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/task/readusers
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|task_id | 任务id |

#### 返回值 json
```javascript
 {
    "code": 1000,
    "msg": "success",
    "data": {
        "list": [
            {
                "id": 4,
                "task_id": 1,
                "uid": 1,
                "date": "2019-04-23 23:13:57",
                "user": {
                    "id": 1,
                    "initial": "V_CHENHAO",
                    "figure_id": 1,
                    "name": "chenhao",
                    "gender": 1,
                    "role": 0,
                    "team_id": 1,
                    "region_id": 35,
                    "type": 0,
                    "created_at": "2019-04-09 20:07:40",
                    "updated_at": "2019-04-19 18:55:24",
                    "score": 75,
                    "initial_tolower": "v_chenhao",
                    "avatar": "http://p.qlogo.cn/bizmail/icMpzQqNgDfoxcwPWHXS04xxhgibNhBvKHN13sbricoEnwEy6gFDvoe4g/0"
                },
                "task": {
                    "id": 1,
                    "title": "aaaaaa",
                    "desc": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
                    "images": "[\"https://wx1.sinaimg.cn/mw690/858ea3b0ly1g2cui10m8tj22bc1jkx6q.jpg\",\"https://wx3.sinaimg.cn/mw690/858ea3b0ly1g2cui4qw34j22bc1jke83.jpg\"]",
                    "files": "{\"type\": \"pdf\",\"url\":\"https://wx3.sinaimg.cn/mw690/858ea3b0ly1g2cui4qw34j22bc1jke83.jpg\"}",
                    "type": 1,
                    "step": 1,
                    "created_at": "2019-04-23 22:44:25",
                    "updated_at": "2019-04-23 22:50:47"
                }
            }
        ],
        "total_number": 1
    }
}
```
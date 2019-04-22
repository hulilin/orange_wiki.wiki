# 登录
    https://weixueservice-welearning.synapse-ai.cn/api/user/loginuser
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| code | 微信oauth code，仅第一次用，浏览器种下cookie之后则不需要该参数 |
| cookie | WX-USERID|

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

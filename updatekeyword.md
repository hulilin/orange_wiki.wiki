# 录入关键词
    https://weixueservice-welearning.synapse-ai.cn/api/keyword/update
#### 参数(GET)
| 参数名 | 描述 |
|----|----|
|keyword_id|关键词id|
|keyword | 关键词 |
|desc|描述|
|image|图片，逗号分隔多个|
|en_keyword|关键词英文缩写等|
|ext|其他自定义扩展信息|

#### 返回值 json
```javascript
 {
    "code": 1000,
    "msg": "success",
    "data":[]
}
```
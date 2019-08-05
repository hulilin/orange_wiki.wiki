# 将wx的音频转移到阿里云
    https://weixueservice-welearning.synapse-ai.cn/api/audio/transfer

#### 参数(GET)
| 参数名 | 描述 |
|----|----|
| media_id | 微信speex id |
| access_token | wx 访问接口token |

```json
{
  "code": 1000,
  "msg": "上传成功",
  "data": {
    "url": "https://wx-audio-huabei.oss-cn-zhangjiakou.aliyuncs.com/test1.speex"
  }
}
```
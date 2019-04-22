### 微信授权登录

#### API
    https://weixueservice-welearning.synapse-ai.cn/?state=/frontend/index.html

#### 访问方式：浏览器跳转

#### 参数（GET)
| 参数名 | 描述 |
|----|----|
| state | 登陆完重定向地址,重定向后地址为： https://weixueservice-welearning.synapse-ai.cn/frontend/index.html?code=asdfasodasdfa. code参数用于[loginuser](loginuser)接口获取当前登录用户，仅第一次用，浏览器种下cookie之后则不需要该参数|

    特殊说明：浏览器要支持cookie


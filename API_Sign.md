运用REST API进行交易、查询资产等操作，需要先申请apikey。

限速策略：api请求 6次/秒。

### 申请apikey ###
* 登陆 https://www.coinpark.com/
* 账户信息 -> API
* 根据提示生成 apikey 和 secret，请秘密保存

### 设置apikey操作权限 ###

* 登陆 https://www.coinpark.com/
* 账户信息 -> API -> 编辑
* 设置 apikey 权限

### 应用apikey ###
* 构建请求参数
```
PATH: apipath
METHOD: POST
PARAMS:
{
	"cmds": "[{\"cmd\":\"user/userInfo\",\"body\":{}}]",
	"apikey":"52135958969bedca0809ac10b9caba758022b0a6",
	"sign":"6a21e39e3f68b6fc2227c4074c7e6a6c"
}
```
```
说明：
	apipath: api请求路径。如：https://api.coinpark.com/v1/user
	cmds: 请求的 api 参数信息, 数组类型, 调用时先序列化
		cmd: 请求具体的api路径参数，请参考API_Reference
		body: cmd 对应的参数，请参考API_Reference
	apikey: 系统生成的 apikey
	sign: 通过 secret 对 cmds 的签名结果
```

* 生成 sign 方法

```
// node.js
	var CryptoJS = require("crypto-js");
	var secret = '7b58254791ada6c0194e6341953f862aff9a91b5';
	var cmds = JSON.stringify([{"cmd":"user/userInfo","body":{}}]);
	var sign = CryptoJS.HmacMD5(cmds, secret).toString();//6a21e39e3f68b6fc2227c4074c7e6a6c
```
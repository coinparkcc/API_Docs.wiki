POST API支持批量请求，参数规范如下。
### 参数规范
* 请求格式

```
{
    cmds: [
        {
            cmd: 'v1/user',
            body: {
                "name": "xxxx"
            }
        },
        {
            cmd: 'path2',
            body: {
                //params2
            }
        }
    ],
    apikey: "**************",
    sign: "**************"
}
```
```
说明：
	cmds: 请求的 api 参数信息, 数组类型, 调用时先序列化
		cmd: 请求具体的api路径参数，请参考API_Reference
		body: cmd 对应的参数，请参考API_Reference
	apikey: 系统生成的 apikey
	sign: 通过 secret 对 cmds 的签名结果
```

* 请求失败返回格式
```
{
	error: {
		code: '1000',
		msg: 'something error'
	}
}
```
```
说明：
	code: 错误码
	msg: 错误描述
```

* 请求成功返回格式

```
{
	result: [
		{
			cmd: 'name2',//like user/userInfo
			result: result2 //any type data
		},
		{
			cmd: 'name1',//like user/userInfo
			result: result1 //any type data
		},
		......
	]
}
```

```
说明：
	result: 数组里的数据对应请求的数组 cmds，不保证顺序一致性
	数组中的每一项单独有对应的 result，数据类型是对应 cmd 请求的返回类型
```
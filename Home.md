# API Doc

舰娘百科API文档

## Error Response

API调用出现错误时的返回格式：

	{
		"result": "error",
		"reason": "xxx"
	}

**注：如果调用成功，返回结果并不一定带有result:success键值对**

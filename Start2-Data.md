# Start2 API

返回`api_start2.json`的原始数据

	http://api.kcwiki.moe/start2

## Upload

通过 [poi-plugin-dev-helper](https://github.com/grzhan/poi-plugin-dev-helper) 上传`api_start2.json`数据

对应的服务器API接口为 `http://api.kcwiki.moe/start/upload` ，请求类型为 POST ， 请求体为：

	{
		'pasword': 'somepassword',       // 管理员密钥，对应 env('ADMIN_PASSWORD')
		'data': ...                      // start2数据
	}

由于是内部使用接口，基本不考虑开放。

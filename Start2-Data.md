# Start2 API

返回`api_start2.json`的最新原始数据

	http://api.kcwiki.moe/start2

## Archives

返回服务器中保存的 start2 数据列表（以版本号标识，即如`20160623`的日期）

	http://api.kcwiki.moe/start2/archives

返回格式：

	['20160523', ...]

## Version

可以根据版本号（其实就是上传该start2数据更新的日期）来获得不同时间的start2数据，例如`http://api.kcwiki.moe/start2/20160623`

	http://api.kcwiki.moe/start2/{version}

返回格式就是对应版本的 start2 原始数据

## Prev

返回最新版本的上一个版本的 start2 数据（用以diff）

	http://api.kcwiki.moe/start2/prev

返回格式就是对应版本的 start2 原始数据

## Upload

通过 [poi-plugin-dev-helper](https://github.com/grzhan/poi-plugin-dev-helper) 上传`api_start2.json`数据

对应的服务器API接口为 `http://api.kcwiki.moe/start/upload` ，请求类型为 POST ， 请求体为：

	{
		'pasword': 'somepassword',       // 管理员密钥，对应 env('ADMIN_PASSWORD')
		'data': ...                      // start2数据
	}

由于是内部使用接口，基本不考虑开放。

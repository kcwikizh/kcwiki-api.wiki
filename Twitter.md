# Twitter API

返回舰娘官推数据（带翻译）

	http://api.kcwiki.moe/tweet/{count}

+ count: 请求的官推条数，例如20

返回格式：

	[
		{
			"id"  "xxx",					// 推特ID
			"zh": "xxx",					// 推特内容（HTML, 中文）
			"jp": "xxx",					// 推特内容（HTML, 日文）
			"img": "xxx",					// 推特附图地址
			"date": "2016-05-06 08:55:30"	// 日期
		}
		...
	]

> 注：当前接口将图片元素提取出来作为`img`，而如果想要原生html，请调用接口：`/tweet/html/{count}`

## Plain Text

默认官推的输出格式为HTML，如果想要提取后的纯文本，可以请求：

	http://api.kcwiki.moe/tweet/plain/{count}

返回格式:

	[
		{
			"id"  "xxx",					// 推特ID
			"zh": "xxx",					// 推特内容（TEXT, 中文）
			"jp": "xxx",					// 推特内容（TEXT, 日文）
			"img": "xxx",					// 推特附图地址
			"date": "2016-05-06 08:55:30"	// 日期
		}
		...
	]

## Until

为友好支持移动端 App 对推文进行下拉读取，接口 `tweet/{count}`、`tweet/plain/{count}`、`tweet/html/{count}` 可支持 `until` 参数，用于获取后续推文。

形如：

	http://api.kcwiki.moe/tweet/{count}?until={until}
	http://api.kcwiki.moe/tweet/html/{count}?until={until}
	http://api.kcwiki.moe/tweet/plain/{count}?until={until}

请求将返回**截至 ID `until` 最大的 `count` 个推文**，内容返回格式同上。

## Avatar Url

返回官推头像图片 URL

	http://api.kcwiki.moe/avatar/latest

返回格式：

	{
		'latest': 'xxx'			// 最新的图片URL
	}

返回官推头像归档列表（即本服务器抓取的所有头像存档）

	http://api.kcwiki.moe/avatars
返回格式：

	{
		'base': 'xxx',			// URL 根目录（例如：`http://static.kcwiki.moe/Avatar/`）
		'archives': [...]		// 归档的图片文件名
	}

## Info

返回舰娘 Twitter 的名称、历史头像等有关信息。

	http://api.kcwiki.moe/tweet/info

返回格式：

	{
		'name': 'xxx',			// 官方舰娘推特名称，如【「艦これ」開発/運営】
		'avatars': [...]		// 归档头像 URL
	}
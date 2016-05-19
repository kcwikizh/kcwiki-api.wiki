# Twitter API

返回舰娘官推数据（带翻译）

	http://api.kcwiki.moe/tweet/{count}

+ count: 请求的官推条数，例如20

返回格式：

	{
		{
			"zh": "xxx",					// 推特内容（中文）
			"jp": "xxx",					// 推特内容（日文）
			"date": "2016-05-06 08:55:30"	// 日期
		}
		...
	}

## Plain Text

默认官推的输出格式为HTML，如果想要提取后的纯文本，可以请求：

	http://api.kcwiki.moe/tweet/plain/{count}

返回格式与之前相同


# Subtitle API

	http://api.kcwiki.moe/subtitles

数据默认是简体中文，返回格式：  

	{
		"1": {									// 舰娘ID（非sortno）
			"1": "我是睦月！一鼓作气向前冲吧！", // 键值为voiceId
			...
		},
		...
		"version": "2016050905"				// 数据版本号
	}

## Version

	http://api.kcwiki.moe/subtitles/version

返回最新的字幕数据版本号（数字对应字幕数据生成的年月日时），返回格式：

	{ "version": "2016050905" }
	
## ShipID

根据舰娘编号(`api_id`)来获取字幕数据
	
	http://api.kcwiki.moe/subtitles/{shipID}

+ shipID: 舰娘编号ID（例如`1`返回睦月的语音）

返回格式：

## Diff

返回目标版本与最新版本的差分结果（POI字幕插件更新数据用）

	http://api.kcwiki.moe/subtitles/diff/{version}

+ version: 字幕数据版本号

返回格式同`/subtitles`

## I18n

字幕数据支持多语言，其接口如下（每个接口含义参考前述）：

	http://api.kcwiki.moe/subtitles/{lang}
	http://api.kcwiki.moe/subtitles/{lang}/{shipID}
	http://api.kcwiki.moe/subtitles/{lang}/diff/{version}

+ lang: 语言，目前暂时仅支持日语，值为`jp`

返回格式与简体中文的返回格式相同

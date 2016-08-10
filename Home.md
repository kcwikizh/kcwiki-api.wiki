# Kcwiki API Doc

舰娘百科API文档

如果需要新的接口或者发现返回数据有误，请邮件联系开发者或在 issues 里提出

若需要调用 [http://api.kcwiki.moe](http://api.kcwiki.moe) 的 API ，请事先联系舰娘百科负责人，以免造成可能的屏蔽。

## Category

+ [Ship](https://github.com/kcwikizh/kcwiki-api/wiki/Ship) 舰娘
+ [Slotitem](https://github.com/kcwikizh/kcwiki-api/wiki/Slotitem) 装备
+ [Map](https://github.com/kcwikizh/kcwiki-api/wiki/Map) 地图
+ [Subtitle](https://github.com/kcwikizh/kcwiki-api/wiki/Subtitle) 语音字幕
+ [Twitter](https://github.com/kcwikizh/kcwiki-api/wiki/Twitter) 官推（文字数据以及头像图片 Url ）
+ [Init Equip](https://github.com/kcwikizh/kcwiki-api/wiki/Init-Equip) 初始装备信息
+ [Start2](https://github.com/kcwikizh/kcwiki-api/wiki/Start2-Data) `api_start2.json`源数据
+ [Mission](https://github.com/kcwikizh/kcwiki-api/wiki/Mission) 远征
+ [Bgm](https://github.com/kcwikizh/kcwiki-api/wiki/Bgm) 背景音乐
+ [Furniture/Useitem/Payitem](https://github.com/kcwikizh/kcwiki-api/wiki/Furniture-Useitem-Payitem) 家具、道具、商品
+ [Other](https://github.com/kcwikizh/kcwiki-api/wiki/Other) 其他相关(Server, Report, Maintenance Mode, 服务器维护&抢号时间)

## Error Response

API调用出现错误时的返回格式：

	{
		"result": "error",
		"reason": "xxx"
	}

**注：如果调用成功，返回结果并不一定带有result:success键值对**
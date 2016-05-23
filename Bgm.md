# Bgm API

+ [Common](#common)
+ [Map Bgm](#map-bgm)

## Common

返回游戏BGM数据

	http://api.kcwiki.moe/bgm

数据格式：

	[
		{
			"id": 1,			// BGM ID
			"name": "xxx"		// BGM 名称
		}
	]

## Map Bgm

返回出击时海域 BGM

	http://api.kcwiki.moe/mapbgm

数据格式：

	[
		{
			"id": 11,				// 海域 ID
			"maparea_id": 1,		// 海域分类 ID
			"no": 1,				// 分类内海域编号 
			"map_bgm": [1, 2],		// 战斗 BGM [0]=昼战, [1]=夜战
			"boss_bgm": [2, 2]		// Boss 战 BGM
		},
		...
	]
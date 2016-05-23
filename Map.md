# Map API

+ [Common](#common) 基本数据接口
+ [Area](#area) 根据海域查询
+ [All](#all) 返回数据地图数据

## Common

基本的数据接口根据地图内编号（ mapNo ）来返回地图信息：

	http://api.kcwiki.moe/map/{mapId}

+ `mapId` - 海域Id（参考 `api_mst_mapinfo.api_id` ）

或者可以通过海域编号+地图编号来查询：

	http://api.kcwiki.moe/map/{areaId}/{mapNo}

+ `areaId` - 海域分类ID
+ `mapNo` - 海域分类内海域编号（对应 `api_mst_mapinfo.api_no` )

例如要查 "1-1 鎮守府正面海域" 只要调用 `map/1/1` 即可

返回格式：

	{
		"id": 11,							// 海域ID
		"maparea_id": 1,					// 海域分类ID
		"no": 1,							// 分类内海域编号No
		"name": "鎮守府正面海域",				// 海域名
		"level": 1,							// 难易度
		"ope_text": "xxx",					// 作战名
		"info_text": "xxx",					// 作战内容
		"item": [0, 0, 0, 0],				// 获得资源
		"max_maxhp": null,					// 海域HP最大值（没有HP则为null）
		"required_defeat_count": null,		// 攻略必要次数（无则为null）
		"sally_flag": [0, 0],				// 出击编队编程标记位(...)
		"mapcell": [						// 地图点信息
			{
				'id': 1,					// 地图点统一编号
				'no': 0,					// 地图点海域内编号
				'map_no': 11,				// 海域ID
				'maparea_id': 1,			// 海域分类ID
				'mapinfo_no': 1,			// 分类内海域编号No
				'color_no': 0 				// 地图点状态（...)
			},
			...
		]
	}

## Area

查询特定海域分类内的数据：

	http://api.kcwiki.moe/map/area/{areaId}

返回格式：

	{
		"id": 1,					// 海域分类ID
		"name": "xxx",				// 海域分类名称
		"type": 0,					// 类型， 0=通常海域，1=活动海域
		"mapinfo": [...]			// 数据格式同`/map/{id}`，为该分类下的海域数据
	}

## All

如果要一次性返回所有地图信息数据：

	http://api.kcwiki.moe/maps

将返回一个数组，其元素的数据格式与 `/map/area` 返回的相同
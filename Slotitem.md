# Slotitem

+ [Common](#common) 基本接口
+ [Type](#type) 装备类型
+ [Detail](#detail) 装备详细信息

## Common

返回所有装备的基本信息

	http://api.kcwiki.moe/slotitems

返回格式：

	[
		{
			"id": 1,					// 装备 ID
			"sort_no": 1,				// 装备图鉴 ID
			"name": "xxx",				// 装备名称（日文）
			"chinese_name": "xxx",		// 装备名称（中文）
			"type": 1,					// 装备类型（为原先`api_mst_slotitem.api_type`第三个）
			"type_name": "xxx",			// 装备类型名称
			"rare": 0,					// 稀有度
			"info": "xxx",				// 装备说明
			"use_bull": "0"
		},
		...
	]

同时支持基于装备 ID 来查询数据：

	http://api.kcwiki.moe/slotitem/{id}

## Type

返回装备类型信息（基于`api_mst_slotitem_equiptype`）

	http://api.kcwiki.moe/slotitems/type

返回格式：

	[
		{
			"id": 1,					// 装备类型 ID
			"name": "xxx",				// 装备类型名称（日文）
			"show_flg": 1,				
			"chinese_name": "xxx"		// 装备类型名称（中文）
		},
		...
	]

## Detail

返回装备的详细信息

	http://api.kcwiki.moe/slotitems/detail

返回格式：

	[
		{
			"id": 1,					// 装备 ID
			"sort_no": 1,				// 装备图鉴 ID
			"name": "xxx",				// 装备名称（日文）
			"chinese_name": "xxx",		// 装备名称（中文）
			"type": [1,1,1,1],			// 装备类型（[大分类,图鉴表示,`api_mst_slotitem.api_type`,图标ID]）
			"rare": 0,					// 稀有度
			"info": "xxx",				// 装备说明
			"broken": [1,1,1,1],		// 废弃资材（油弹钢铝）
			"stats": {					// 装备属性
				"taik": 0,				// 耐久(0)
				"souk": 0,				// 装甲
				"houg": 0,				// 火力
				"raig": 0,				// 雷装
				"soku": 0,				// 速力
				"baku": 0,				// 爆装
				"tyku": 0,				// 对空
				"tais": 0,				// 对潜
				"atap": 0,
				"houm": 0,				// 命中
				"raim": 0,				// 雷击命中
				"houk": 0,				// 回避
				"raik": 0,				// 雷击回避
				"bakk": 0,				// 爆击回避
				"saku": 0,				// 索敌
				"sakb": 0,				// 索敌妨害
				"luck": 0,				// 运
				"leng": 0,				// 射程
			},
			"image": {					// 装备图片素材地址（可配合`/servers`接口一起使用）
				"card": "xxx.png",
				"up": "xxx.png",
				"on": "xxx.png",
				"character": "xxx.png"
			},
			"use_bull": "0"
		},
		...
	]

同时支持基于装备 ID 来查询数据：

	http://api.kcwiki.moe/slotitem/detail/{id}
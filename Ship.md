# Ship API

+ [Common](#common) 基本接口
+ [Query](#query) 特定舰娘查询


## Common

	http://api.kcwiki.moe/ships

返回格式：

	[
		{
			'id': 1,									// 舰娘 Ship ID
			'name': 'xxx',								// 舰娘名（日文）
			'sort_no': 31,								// 舰娘图鉴ID（Sort No）
			'stype': 2,									// 舰娘类型编号
			'after_ship_id': '254',						// 舰娘改造后的 Ship ID
			'filename': 'snohitatusbk',					// 舰娘文件名
			'wiki_id': '031',							// 舰娘百科的 Wiki ID
			'chinese_name': '睦月',						// 舰娘名（中文）
			'stype_name': '駆逐艦',						// 舰娘类型名（日文）
			'stype_name_chinese': '驱逐舰'				// 舰娘类型名（中文）
		},
		...
	]


## Query

	http://api.kcwiki.moe/ship/{id}
	http://api.kcwiki.moe/ship/{sortno}
	http://api.kcwiki.moe/ship/{name}


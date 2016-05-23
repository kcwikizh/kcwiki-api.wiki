# Mission API

远征数据

	http://api.kcwiki.moe/missions

返回格式：

	[
		{
			"id": 1,				// 远征 ID
			"maparea_id": 1,		// 海域分类 ID
			"name": "xxx",			// 远征名称
			"details": "xxx",		// 远征描述
			"time": 15,				// 远征耗时
			"difficulty": 1,		// 难度
			"use_fuel": 0,			// 燃料消耗百分比
			"use_bull": 0,			// 子弹消耗百分比
			"win_item1": [0, 0],	// 获得资源1 [0]=Item ID, [1]=数量
			"win_item2": [0, 0],	// 获得资源2
			"return_flag": 1 		// 远征是否可以终止
		},
		...
	]

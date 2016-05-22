# Init Equip API

基于报告插件统计的初始装备数据API

+ [Common](#common) 基本数据接口
+ [Enemy](#enemy) 深海数据
+ [Missing](#missing) 暂无的数据（报告插件尚未搜集到的一些结果）

## Common

返回舰娘的初始装备基本信息

（**由于报告插件存在Bug，暂时不支持改后舰娘的初始装备数据**）

	http://api.kcwiki.moe/init/equips

返回格式为：

	[
		{
			"id": 1,								// 舰娘 Ship ID
			"name": "xxx",							// 舰娘名称
			"slots": ["1", "1", "1", "1"],			// 初始装备编号（Slotitem ID）
			"slot_name": ["xxx", ...]				// 初始装备名称
		},
		...
	]

同时支持基于舰娘 ID 来查询数据

	http://api.kcwiki.moe/init/equip/{id}

## Enemy

返回深海舰娘的初始装备信息

	http://api.kcwiki.moe/init/equip/enemy

返回数据格式与InitEquip的基本接口一致

## Missing

返回暂未收集到的舰娘

	http://api.kcwiki.moe/init/equip/missing
	http://api.kcwiki.moe/init/equip/enemy/missing

返回格式：

	[
		{
			"id": 1,								// 舰娘 Ship ID
			"name": "xxx"							// 舰娘名称
		},
		...
	]


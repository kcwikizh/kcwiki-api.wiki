# Furniture/Useitem/Payitem API

+ [Furniture](#furniture) 家具信息
+ [Useitem](#useitem) 道具物品信息
+ [Payitem](#payitem) 商品信息

## Furniture

返回当前start2数据中的家具信息：

	http://api.kcwiki.moe/furnitures

返回格式：

	[
		{
			"id": 1,								// 家具 ID
			"type": 1,								// 分类，0=床, 1=壁紙, 2=窓, 3=壁掛け, 4=家具, 5=机
			"type_name": "xxx",						// 分类名称
			"no": 0,								// 分类内部使用编号，从0开始
			"title": "xxx",							// 家具名称
			"rarity": 0,							// 稀有度
			"price": 0,								// 贩卖中(?)
			"season": 0								// 季节(?)
		},
		...
	]

### Furniture Graph

家具图鉴数据：

	http://api.kcwiki.moe/furniture/graphs

返回格式：

	[
		{
			"id": 1,								// 家具 ID
			"type": 1,								// 分类，0=床, 1=壁紙, 2=窓, 3=壁掛け, 4=家具, 5=机
			"no": 0,								// 分类内部使用编号，从0开始
			"filename": "xxx",						// 文件名称
			"version": "1",							// 版本号
		},
		...
	]

## Useitem

返回start2中的道具物品信息：

	http://api.kcwiki.moe/useitems

返回格式：

	[
		{
			"id": 1,								// 道具 ID
			"usetype": 1,							// 使用形态(?) 0=使用不可, 1=高速修复材, 2=高速建造材, 3=开发资材, 4=使用可能, etc.
			"category": 1,							// 分类
			"name": "xxx",							// 道具名称
			"description": [
				"xxx",								// 道具介绍
				"0"									// 若为家具箱，这里有该家具箱带有的家具币数量
			],
			price: 0
		},
		...
	]

## Payitem

返回当前start2数据中的商品信息：

	http://api.kcwiki.moe/payitems

返回格式如下：

	[
		{
			"id": 1,							// 商品 ID
			"type": 1,							// 商品类型(?)
			"name": "xxx",						// 商品名
			"description": "xxx",				// 商品说明
			"item": [0, ...],					// 购买后可获得资源数量：[0]=燃料, [1]=弹药, [2]=钢材, 
												// [3]=铝, [4]=高速建造材, [5]=高速修复材, [6]=开发资材, [7]=开放建造渠？
			price: 0							// 价格
		},
		...
	]

### Shop

除了商品信息外，API也提供购买界面的展示情况：

	http://api.kcwiki.moe/shop

返回格式：

	[
		0: [		// 对应 'api_cabinet_1'
			1,		// 商品（ PayItem ）的ID
			...
		],
		1: [		// 对应 'api_cabinet_2'
			...
		]
	]
# Other API

## Servers

	http://api.kcwiki.moe/servers

返回一组舰娘角川服务器的IP地址列表：

	[
		"203.104.209.71",
		...
	]

## Report

Kcwiki的poi报告插件的上传数据API，[详情见](https://github.com/kcwikizh/kcwiki-report)

## Maintenance Mode

开启/关闭维护模式，若开启，则字幕差分更新（`/subtitles/diff`）接口返回空值

	http://api.kcwiki.moe/maintenance/on/{password}
	http://api.kcwiki.moe/maintenance/off/{password}

+ `password`：对应.env配置文件中的`ADMIN_PASSWORD`
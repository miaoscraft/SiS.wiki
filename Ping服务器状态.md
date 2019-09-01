用`ping`指令查询服务器状态，该指令有三种用法：  

- 不指定IP、不指定端口：  
`@robot ping` 以在`conf.toml`中Ping.DefaultServer配置的默认地址及端口为目标。
- 指定IP、不指定端口：  
`@robot ping play.miaoscraft.cn` 目标为指定的IP以及默认端口(25565)。
- 指定IP、指定端口：  
IP和端口之间可以以空格或冒号分割：  
`@robot ping play.miaoscraft.cn:25565`或  
`@robot ping play.miaoscraft.cn 25565`均可。  

确认目标IP以及端口之后，插件会从本机向目标发送[SLP](https://wiki.vg/Server_List_Ping)请求，
获取目标服务器的如下信息：

- 每日消息(MOTD)
- 在线玩家数(player count) 
- 最大玩家数(max players) 
- 服务器版本(server version)
- ~~还有一些我懒得列出来了~~

> 从本机发请求的意思就是说不会因为第三方的API网络问题而导致插件异常，而且获取到的延迟就是酷Q服务器到游戏服务器的准确延迟。

并通过这些信息渲染回复模版：
```
喵哈喽～
服务器版本: [498] Spigot 1.14.4
Motd: Miaoscraft!
延迟: 2.8301ms
在线人数: 10/10
玩家列表:
にゃ～
```
另外，所有回复都可以找我们定制哦～
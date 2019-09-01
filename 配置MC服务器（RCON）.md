SiS插件是怎么做到添加白名单和执行自定义指令的呢？

### RCON
嗯就是这么个玩意，但是如果你不按我说的把它配置好，SiS就没法帮你管理白名单了呢。

首先要请服主您修改服务端的server.properties文件以启用服务端的RCON功能：
```properties
enable-rcon=true            # 把这一项的false改为true以启用RCON
rcon.port=25575             # 这一项为设置端口，这个端口要能被酷Q访问到才行，默认为25575
rcon.password=YOUR_PASSWORD # 这一项为设置rcon密码，设置个复杂的密码然后不要告诉别人哦
```
然后重启MC服务端，然后你就会看到一行`RCON running on 0.0.0.0:25575`，这样就算配置好啦。

然后在插件的conf.toml文件里面配置：  
```toml
[RCON] # RCON配置
Address = "127.0.0.1:25575" # 游戏服务器地址:端口，必须写上端口，端口为server.properties文件里填写的rcon.port
Password = "rcon_password" # 服务器RCON密码，server.properties文件里的rcon.password
```
然后重载SiS插件，若MC服务器输出`Rcon connection from: /127.0.0.1`就说明SiS已经成功连接上啦～

> 安全须知：RCON功能允许外部程序在MC服务器上直接执行命令，具有一定的危险性（比安装插件的危险性小得多），却是自动白名单系统之必须。   
请妥善保管好RCON的密码，防止泄漏。
还请善用防火墙功能，防止外网设备连接至MC服务器的RCON端口，若酷Q与MC搭设在不同的服务器上，最好能够搭建加密通道，至少应该在防火墙设置IP白名单。


由于历史原因，大多数 IRC 客户端在连接服务器时使用的是明文连接，这意味着任何一个位于你和服务器之间的人，都可以监控聊天室中的所有内容。而且，由于许多 IRC 提供昵称注册功能，你的密码也处于危险之中。此外，某些防火墙还会在特定关键词出现时，掐断 IRC 连接。非加密的连接是对安全、自由和隐私的威胁，有必要启用加密连接。

本文介绍如何加密连接到 Freenode。

## HexChat ##

首先打开 HexChat 的服务器连接设置，编辑 Freenode 的配置。

![HexChat 的服务器选择窗口](https://orz.chat/imgs/tls/hexchat/tls1.png)

将最上方的服务器列表清空，修改为 `irc.freenode.net/+7000`。同时勾选 **Use SSL for all the servers on this network**。`7000` 的意思是，使用端口 `7000` 连接到 IRC，IRC 的默认端口常常会被各种防火墙屏蔽，`7000` 端口则好用得多。而 `+7000` 的 `+` 则表示使用 SSL/TLS 连接。

![HexChat 的服务器编辑窗口](https://orz.chat/imgs/tls/hexchat/tls2.png)

关闭设置窗口，重启 HexChat 客户端，再次连接时，如果配置正确就可以聊天了。连接时会看到 TLS 的握手信息。

![HexChat 加密连接服务器的握手信息](https://orz.chat/imgs/tls/hexchat/tls3.png)

## Konversation ##

首先打开 Konversation 的服务器连接窗口，编辑 Freenode 的配置。

![Konversation 的服务器选择窗口](https://orz.chat/imgs/tls/konversation/tls1.png)

在弹出的连接设置中，编辑服务器列表。

![Konversation 的服务器选择窗口](https://orz.chat/imgs/tls/konversation/tls2.png)

将服务器域名修改为 `irc.freenode.net`，端口修改为 7000，同时勾选 **Secure Connection (SSL)**。IRC 的默认端口常常会被各种防火墙屏蔽，`7000` 端口则好用得多。

![Konversation 的服务器选择窗口](https://orz.chat/imgs/tls/konversation/tls3.png)

修改设置后，点击 **Ok** 按钮并关闭所有窗口。随后退出 Konversation 客户端，并重新开启。这一步很重要，否则新设置并不会生效。重启后连接服务器即可。

## irssi ##

添加一个新的服务器配置即可。`-tls` 表示启用 TLS 连接，`-tls_verify` 表示验证服务器的证书。

    /server add -auto -tls -tls_verify -network freenode -port 7000 irc.freenode.net

## WeeChat ##

假如你的 IRC 服务器配置名叫 `freenode`，那么设置：

    /set irc.server.freenode.addresses irc.freenode.net/7000
    /set irc.server.freenode.ssl on
    /set irc.server.freenode.ssl_verify on

然后即可 `/connect freenode` 连接服务器。

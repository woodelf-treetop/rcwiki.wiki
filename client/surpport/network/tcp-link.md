## 概述

​	tcp连接，我们使用了 luaframework 框架自带的方案：TcpClient。

​	关于它的详解介绍，请参考ms官网：https://docs.microsoft.com/en-us/dotnet/api/system.net.sockets.tcpclient?view=netframework-4.8

- ### 协议规则

  协议使用了OctetsStream，博哥提供的，来自完美的稳定方案。

- ### 网络层主框架

  [网络层主框架](client/surpport/network/tcp/netframe)，以及多线程相关的注意事项。

- ### 断线重连策略

  策划可配置参数：

  ​	1、客户端收不到服务器反馈的等待时长：4秒

  [断线重连代码逻辑](client/surpport/network/tcp/reconnect)


# Nmap 7.70发布！更好的服务和操作系统检测，9个新的NSE脚本，新的Npcap等等。

```日期：2017年3月20日，星期二10:58:05 
Nmap社区，我们很高兴能够制作2018年的第一张Nmap版本 - 版本7.70！
它包括数百个新的操作系统和服务指纹，9个新的NSE脚本（总共588个），
这是我们的Npcap windows数据包的一个大大改进的版本捕获库/驱动程序，
以及服务检测改进，以使-sV更快，更准确。而这些只是几十个之中的几个改进如下。

适用于Linux，Windows和Mac的Nmap 7.70源代码和二进制包是可以从平常的地方免费下载：
https://nmap.org/download.html

如果您在此版本中发现任何错误，请通过Nmap Dev联系我们列表或错误跟踪器，如https://nmap.org/book/man-bugs.html所述
```

#### 以下是重要更改的完整列表：
```
--------[Windows]对Npcap Windows数据包进行了大量改进捕获库（https://nmap.org/npcap/）
以获得更好的性能和稳定性，以及更平滑的安装程序和更好的802.11原始帧获取支持。
Nmap 7.70将捆绑的Npcap从版本0.93更新到0.99-r2，
包括来自最近七次Npcap发布的所有这些变化：https://nmap.org/npcap/changelog

--------集成提交的所有服务/版本检测指纹从2017年3月到2017年8月（其中728人）。
签名数量增加了1.02％至11,672，其中包括26个新的软匹配。
我们现在检测到1224从filenet-pch，lscp和netassistant到sharp-remote的协议，
urbackup和守卫。我们将尝试整合剩下的部分在下一个版本中提交。

--------从9月开始整合所有IPv4操作系统指纹提交2016年8月至2017年8月（其中667人）。增加了298个指纹，带来新的
总计为5,652。补充包括iOS 11，macOS Sierra，Linux 4.14，Android7，等等。

--------从9月份开始整合所有33个您的IPv6操作系统指纹提交，2016年8月至2017年8月。
新组的OpenBSD 6.0和FreeBSD 11.0，并增加了Linux和OS X的强化组。

--------添加了--resolve-all选项来解析和扫描a。的所有IP地址主办。这基本上取代了所有NSE脚本。[丹尼尔米勒]
```
### [NSE]增加了8位作者的9个NSE脚本，总数达到588！他们全部列在https://nmap.org/nsedoc/上，
### 并且摘要是下面：

### 1.deluge-rpc-brute 执行蛮力证书测试
使用新的zlib库淹没BitTorrent RPC服务。[Claudiu Perta]
```
C:\nmap-7.70\scripts>dir /s /b .\*deluge-rpc-brute*
C:\nmap-7.70\scripts\deluge-rpc-brute.nse
```

### 2.通过查询Google的证书，hostmap-crtsh列出子域名
透明度日志。[Paulino Calderon]
```
C:\nmap-7.70\scripts\hostmap-crtsh.nse
```

### 3.http-bigip-cookie解码未加密的F5 BIG-IP cookie和
报告背后的实际服务器的IP地址和端口,负载均衡。[塞斯杰克逊]
```
C:\nmap-7.70\scripts\http-bigip-cookie.nse
```
   
### 4.http-jsonp-detection尝试在Web中发现JSONP端点
服务器。JSONP端点可用于绕过同源策略,网页浏览器的限制。[Vinamra Bhatia]
```
C:\nmap-7.70\scripts\http-jsonp-detection.nse
```
   
### 5.http-trane-info从Trane Tracer SC控制器获取信息
并连接HVAC设备。[佩德罗华金]
```
C:\nmap-7.70\scripts\http-trane-info.nse
```
 
### 6.nbd-info使用新的nbd.lua库来查询网络块
协议和文件导出信息的设备。[Mak Kolybabi]
```
C:\nmap-7.70\scripts\nbd-info.nse
```
   
### 7.rsa-vuln-roca检查由英飞凌TPM生成的RSA密钥
易受大铜匠攻击回收（ROCA）（CVE-2017-15361）的影响。检查SSH和TLS服务。[丹尼尔米勒]
```
C:\nmap-7.70\scripts\rsa-vuln-roca.nse
```
   
### 8.smb-enum-services检索运行在a上的服务列表
远程Windows机器。现代Windows系统需要一个特权域,帐户以列出服务。[Rewanth酷]
```
C:\nmap-7.70\scripts\smb-enum-services.nse
```
   
### 9.tls-alpn检查TLS服务器以进行应用层协议协商
（ALPN）支持和报告支持的协议。ALPN在很大程度上取代了NPN，其中tls-nextprotoneg是为之写的。[丹尼尔米勒]
```
C:\nmap-7.70\scripts\tls-alpn.nse
```


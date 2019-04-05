### tcpdump
<del>对所有网卡抓包</del>对tcpdump选择的一个默认网卡抓包:
```
tcpdump
```
显示端口、ip地址:
```
tcpdump -n 
tcpdump -nn
```
对指定网卡抓包:
```
tcpdump -i eth0
```
所有含有指定ip的包（不区分方向）：
```
tcpdump host x.x.x.x
```
从指定ip发出的包：
```
tcpdump src x.x.x.x
```
发往指定ip的包：
```
tcpdump dst x.x.x.x
```
含有指定端口的包
```
tcpdump port 23 
```
只抓tcp/udp:
```
tcpdump udp
tcpdump tcp
```
and or语法
```
tcpdump port 23 and \( src x.x.x.x or src y.y.y.y  \)
```

抓tcp包建议关掉相对序号的功能：
```
tcpdump -i eth0 port 9966 -S
```
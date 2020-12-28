要想实现完整的GB28181功能,需要配置好ZLM和wvp
# 基础配置
## ZLM配置
wvp对zlm要求的配置只有一个, 具体值随便设置,以9080为例
```
[http]
port=9080
```
## wvp配置
 
确保media->ip为zlm的IP, media->port为刚才配置的9080,  
其他wvp配置参考[配置说明](https://github.com/648540858/wvp-GB28181-pro/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)按需配置

# ZLM部署在物理机上
  参考基础配置即可.

# ZLM部署在docker容器上
由于ZLM部署在docker内,导致动态开启RTPserver监听会失效,所以在配置wvp时,需要media.rtp.enable设置为false, 如果使用了内外不一致的端口映射，那么建议自己根据返回的streamId拼接播放地址，否则前端页面可能无法播放。

# ZLM和wvp部署在同一台公网服务器上
```
[wvp]:   
sip.ip设置wvp所在服务器的网卡IP(win: cmd下使用ipconfig查看, Linux: shell下使用ifcongi或ip addr查看),  
media.ip 设置为127.0.0.1,   
media.wanIp 设置为ZLM所在服务器的公网IP,   
media.hookIp 设置为127.0.0.1.

[ZLM]:  
参考基础配置即可  
```

# ZLM和wvp部署在两台不同的公网服务器上
在基础配置的基础上  
```
[wvp]:   
sip.ip设置wvp所在服务器的网卡IP(win: cmd下使用ipconfig查看, Linux: shell下使用ifcongi或ip addr查看),  
media.ip 设置为ZLM所在服务器的公网IP,   
media.wanIp 设置为ZLM所在服务器的公网IP,   
media.hookIp 设置为wvp所在服务器的公网IP.

[ZLM]:  
参考基础配置即可  
```


## PS: wvp之所以不需要zlm配置这么多, 是因为wvp会在连接上zlm后,自动配置zlm. 尽量简化大家的配置.  

要想实现完整的GB28181功能,需要配置好ZLM和wvp,
## ZLM配置
wvp对zlm要求的配置只有一个, 具体值随便设置,以9080为例
```
[http]
port=9080
```
## wvp配置
 
确保media->ip为zlm的IP, media->port为刚才配置的9080,  
其他wvp配置参考[配置说明](https://github.com/648540858/wvp-GB28181-pro/wiki/%E9%85%8D%E7%BD%AE%E8%AF%B4%E6%98%8E)按需配置  

##@ wvp之所以不需要zlm配置这么多, 是因为wvp会在连接上zlm后,自动配置zlm. 尽量简化大家的配置.  

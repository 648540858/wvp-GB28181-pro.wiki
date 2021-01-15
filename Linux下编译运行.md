以ubuntu为例, 编译步骤如下:

1. 安装依赖环境
```shell script
apt-get install openjdk-11-jre git maven nodejs npm
```
如果安装等待时间长, 可以尝试切换软件源  

2. 检出代码
```shell script
cd ~
git clone https://gitee.com/18010473990/wvp-GB28181.git
```

3. 编译静态页面
```shell script
cd ~/wvp-GB28181/web_src
npm --registry=https://registry.npm.taobao.org install
npm run build
```
编译如果报错, 一般都是网络问题, 导致的依赖包下载失败  
编译完成后在src/main/resources下出现static目录  

4. 打包项目, 生成可执行jar
```shell script
cd ~/wvp-GB28181
mvn package
```
编译如果报错, 一般都是网络问题, 导致的依赖包下载失败  
编译完成后在target目录下出现wvp-2.3.5.RELEASE.jar  

5. 运行wvp
```shell script
cd ~/wvp-GB28181
cp ~/wvp-GB28181/src/main/resources/application-dev.yml ~/wvp-GB28181/target/application.yml
cd ~/wvp-GB28181/target
java -jar wvp-2.3.5.RELEASE.jar --spring.config.location=~/wvp-GB28181/target/application.yml
```
如果运行报错, 参考[一般错误处理](https://github.com/648540858/wvp-GB28181-pro/wiki/%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF)  


6. 访问管理页面  
```
http://{sip.ip}:{server.port}
```
比如我的部署的服务ip为192.168.1.44， server.port为18080， 那么访问地址为http://192.168.1.44:108080, 会自动跳转到登陆页

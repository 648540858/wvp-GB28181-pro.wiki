不区分win版本.
对于有经验的开发者, 建议使用idea.
1. 安装依赖环境
```shell script
安装nodejs依赖: [http://nodejs.cn/download/](http://nodejs.cn/download/)  
安装jdk依赖: 自行百度, 请确保环境变量配置正确
安装maven依赖: 自行百度, 请确保环境变量配置正确
安装git依赖: 自行百度, 请确保环境变量配置正确
```

2. 检出代码
cmd 运行: 
```shell script
d:
git clone https://gitee.com/18010473990/wvp-GB28181.git
```

3. 编译静态页面
cmd 运行: 
```shell script
d:
cd wvp-GB28181\web_src
npm install
npm run build
```
编译如果报错, 一般都是网络问题, 导致的依赖包下载失败  
编译完成后在src\main\resources下出现static目录  

4. 打包项目, 生成可执行jar
```shell script
d:
cd wvp-GB28181
mvn package
```
编译如果报错, 一般都是网络问题, 导致的依赖包下载失败  
编译完成后在target目录下出现wvp-2.3.5.RELEASE.jar  

5. 运行wvp
```shell script
d:
cd wvp-GB28181
cp src\main\resources\application.yml target
cd target
java -jar wvp-2.3.5.RELEASE.jar --spring.config.location=d:wvp-GB28181\target\application.yml
```
如果运行报错, 参考[一般错误处理](https://github.com/648540858/wvp-GB28181-pro/wiki/%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF)
# Tomcat的学习

## 1、Web服务器
1. 是开源免费的轻量级的Web服务器
2. 支持Servlet
3. 被称为Web容器 Servlet容器
4. 封装了对HTTP的协议解析
## 2、Tomcat的基本使用
1. 下载Tomcat的压缩包 解压到没有中文和特殊的字符的文件目录
2. 要把JAVA_HOME的环境变量配好要不然startup.bat文件打不开会双击闪一下
3. conf中的server 中的server port 的默认端口号是8080 可以自己手动改
4. 去conf中的logging.properties 改好成`java.util.logging.ConsoleHandler.encoding = GBK`
5. idea自带Tomcat 很少使用外部的Tomcat 多使用springboot内嵌的Tomcat
6. springboot自带两个起步依赖
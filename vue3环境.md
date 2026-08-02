##  vue3的环境配置

1. 下载nodejs 版本要高一点
2. 打开windons + r 输入 cmd 
3. 查看当前正在使用的源  npm config get registry  
4. 切换为阿里云镜像 npm config set registry https://registry.npmmirror.com
5. 恢复官方源（需要发布 npm 包时使用） npm config set registry https://registry.npmjs.org/
6. 找到创建的文件的地址 输入 npm create vue@latest 除了空包vue项目 其他都是no
7. 6的项目名不要带中文
8. 输入命名npm install  在输入 npm run dev
#    构建方法

[![](https://img.shields.io/badge/EN-英文传送门-blue?style=for-the-badge)](https://github.com/ShowFL/Toou-2D/wiki/build)

##    1. 构建动态库 (.dll, .so, .dylib)
1. 克隆项目到本地，并使用Qt Creator打开Toou-2D.pro 
2. 构建
3. 运行

> 此时静态库编译完成并自动安装到Qt Qml目录中。其它项目可以共同使用，无需其它多余配置。

##    2. 构建静态库 (.a)
1. 克隆项目到本地，并使用Qt Creator打开Toou-2D.pro
2. 修改src-toou2d/Toou2D.pro 第9行代码修改为 `CONFIG += staticlib`
3. 查看example/example.pro 并按步骤取消掉内部注释
4. 构建
5. 运行

> 静态库构建不能与其它项目共用。需要在每个项目pro文件配置静态库链接。其它项目使用，请参考步骤3


##    注意：
避免由于临时文件冗余产生冲突。
* 多次构建前请先清理项目。
* Release Debug 转换请先清理项目。
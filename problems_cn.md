# 常见问题

[![](https://img.shields.io/badge/EN-英文传送门-blue?style=for-the-badge)](https://github.com/ShowFL/Toou-2D/wiki/problems)

##  module "Toou2D" is not installed
解决办法：
1. 前往Toou2D项目构建目录/bin/复制所有文件
2. 拷贝到Qt安装目录的Qml/Toou2D/目录中。
例如：/Qt5.9.8/5.9.8/clang_64/qml/Toou2D

## Qt for ios error module is not installed
发布iOS应用时，如果遇到此问题，请按下面步骤解决。
1. QMAKE_MOC_OPTIONS += -Muri=$$uri
2. classname Toou2dQmlPlugin
3. *.pro file....

```
ios {
     QMAKE_BUNDLE_DATA += $$[QT_INSTALL_QML]/Toou2D/qmldir
}
```

##    Toou 技术交流QQ群 ：244808
如果您的问题依然没有得到有效解决，请加入QQ群进行咨询。
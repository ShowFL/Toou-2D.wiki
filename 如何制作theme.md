##  关于Toou2D 的Theme

Toou2D 放弃Qt control与control2 从新定义了几十种常用控件，这些控件除了更使用简单运行高效以外，它们天生就带有皮肤样式绑定的功能。随着Android与iOS Dark模式的流行，多皮肤样式对一个应用的重要性，作者在这里就不过多阐述。废话不说切入主题：

## 什么是ini文件

来自百度百科: [https://baike.baidu.com/item/ini文件](https://baike.baidu.com/item/ini文件)
> Toou2D通过简单的几行代码进行了对ini的解析，并没有使用QSetting。喜欢的小伙伴可以自行参考源码。

## main.ini
* 皮肤配置入口，可配置皮肤的名作者、版本、使用说明等等。
* 控件皮肤配置，避免管理混乱每个控件(组件)都有一个独立的皮肤ini文件来支持。这些ini皮肤配置类似于Html中的css

```
;信息配置
[CONFIG]
about       = 美女设计师新皮肤有点偏绿 ：）
version     = 1.0
author      = Toou

;控件皮肤配置
[CONTROLS]
TRectangle    = TRectangle.ini
UCustom       = UCustom.ini
```


## ini 支持的数据类型

在ini皮肤配置文件中，支持的数据类型有以下几种。
int, color, double, bool, string 与Qml数据类型相对应。
绑定控件属性与值相互对应。例如：
```
;绑定属性=值
color          = blue
bg.color       = #00ff00
border.color   = #f00
border.width   = 2
```

##  ini 特有语法规则

除了原有ini规则以后,Toou2D还融入一些新的特性。
* [GENERAL] 当前Theme 组件默认通用样式。
* [UserGroup] 为某一个组件对象或者某一群组件对象设置独立样式。
  假设软件界面中有一个按钮想与其它按钮呈现不同的样式。那么我们可以这样操作：
  
```
QML代码：
TButton{
    theme.groupName = "topbtn"
}
```


```
TButton.ini 文件中配置：

[GENERAL]
bg.color         = #2D2D2D

[topbtn]
bg.color         = red

```
* [:STATE] 节点中带有冒号代表此组件的一种状态。与QML中 states: []原理相同。只是在组件不同样式时触发出不同的效果。如果冒号前面没有名称，那么就代表适用当前组件的所有对象。


```
...
;所有按钮的通用样式，在按下时缩放大小为 0.95 呈现一种按下效果。
[:pressed]
scale = 0.95

;被指定topbar对象的按钮，在按下时不会产生任何效果与其它按钮是不同的。
[topbtn:pressed]
scale = 1.1
...
```

* “点” 属性绑定中有.即代表子对象。有一些复杂组件，是由多个组合拼合而成。例如一个TButton下就包含了背景、文本两个小组件。这些小组件的皮肤是继承了TButton皮肤特性。那么我们称之为TButton皮肤的子属性。当存在这些子属性时，就要用.来进行分割。

## 关于皮肤优先级

还是以TButton按钮为例：

```
//QML代码
TButton{
    theme.groupName = "topbtn";
    bg.color = "blue"
}
```


```
// Dark/TButton.ini 中配置的样式代码
[GENERAL]
bg.color         = red
```

在QML中我们创建了一个按钮，并给他定义了一个背景颜色。虽然这不算皮肤，但也带来了Ui视觉效果，好吧！这里我们称之为控件默认皮肤。
然后我们又制作了一个Dark皮肤，在这个皮肤中有TButton.ini皮肤配置。当应用切换到Dark皮肤时，按钮颜色会变为红色。假如我们没有TButton.ini或者没有 bg.color属性配置。那么按钮并不会发生任何改变。属性绑定是非常重要的，当然皮肤改变是不会打破原有属性绑定的，这一点很重要。


```
以上就是一些基础知识，未完待续不断完善中。
```
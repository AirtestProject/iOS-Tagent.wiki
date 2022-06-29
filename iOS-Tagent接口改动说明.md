# iOS-Tagent接口改动说明

简要说明：

当前使用的基础版本：appium/WebDriverAgent 4.1.4
基于上述版本，2022.3.30之后发布的iOS-Tagent版本，在/status接口中新增了一个Version参数，如果能检查到此参数，说明使用了新版本ios-Tagent
        

该版本基于Appium版的WDA做了一些改动，可以更快地进行点击和滑动，并优化了部分UI树的获取逻辑
但是**所有的坐标都为竖屏坐标**，需要自行根据方向做转换



- /status 新增Version参数，如果存在此参数，说明使用的是ios-tagent

以下接口内容发生了改变，速度更快：

- 点击相关的接口：
  - /wda/touchAndHold
  - /wda/tap
- 滑动接口：/wda/dragfromtoforduration


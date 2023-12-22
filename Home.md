---
encoding: UTF-8
---
# Honkai Star Rail - Auto Proxy
崩坏：星穹铁道自动代理器 - 基于图像识别的自动游戏脚本，欢迎使用！ 

如果喜欢本项目，可送作者一个```Star```~

![锄大地](https://github.com/DoctorReid/StarRailAutoProxy/blob/main/.github/wiki/app.png)

# 0.前置说明

- 脚本仅支持```16:9```系列的分辨率，理论上可在```1920*1080```及以上分辨率以及```非常低```画质下运行。游戏分辨率比显示器分辨率低时，请使用```窗口模式```。画质越好脚本出错概率越低。
- 目前仅支持```简体中文```，后续会增加其他语言支持。
- 建议使用```远程角色```带队，近战角色在攻击时发生的位移有小概率使人物偏离路线陷入障碍物或墙壁中卡死。
- 当前版本大多数内容都是在```1920*1080 窗口模式```下测试，所以有问题是难免的，欢迎试用和发现问题进行反馈。
- 如果脚本运行后无法自动切换到游戏窗口或者游戏内无动静，可尝试使用```管理员```权限运行脚本。
- 脚本所在目录必须```全部是英文```，不能包含中文或其他语言。

# 1.使用方式

## 1.1.使用源码运行
```git clone```或下载```source code```到本地后运行

### 安装依赖
运行 ```install.bat``` 进行安装环境。脚本会在项目根目录下创建 ```.env``` 文件夹，自动下载python 3.11和创建对应虚拟环境。

***安装过程需要梯子，请自行解决。***

如果你想使用自己的python环境，可以修改```run.bat```脚本中的local_python变量。

### 运行
运行 ```run.bat``` 即可

## 1.2.使用打包好的exe运行
在 [Release页面](https://github.com/DoctorReid/StarRailAutoProxy/releases) 下载最新的 ```StarRailAutoProxy-vX.Y.Z.zip```，解压后运行 ```StarRailAutoProxy.exe``` 即可。

## 1.3.校准
首次运行脚本时，需要先[校准](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E6%A0%A1%E5%87%86)一次，这样才能有效控制人物转向。后续如果修改了```鼠标灵敏度```相关设置，也需要再执行一次。

## 1.4.功能介绍

- [锄大地](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E9%94%84%E5%A4%A7%E5%9C%B0) - 线路更新至1.5版本。
- [锄地线路录制](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E9%94%84%E5%9C%B0%E8%B7%AF%E7%BA%BF%E5%BD%95%E5%88%B6) - 开发者使用，目前锄地线路参考自 [米游社](https://www.miyoushe.com/sr/article/41494380)，一般无需改动。
- [日常](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E6%97%A5%E5%B8%B8) - 支持清体力、委托、历战回响、忘却之庭等日常
- [一条龙](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E4%B8%80%E6%9D%A1%E9%BE%99) - 按一定顺序执行锄大地、日常，直接完成你的每日游戏目标。
- [设置](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E8%AE%BE%E7%BD%AE) - 按需更改你的脚本设置

功能运行后，需要结束才能切换到另一个功能使用。

## 1.5.快捷键

- ```F9``` - 暂停/继续。按键后，脚本会先完成当前最小的操作指令单元，所以可能会看到角色还在移动，正常情况下会在1秒内停止。再次按```F9```可让脚本恢复。
- ```F10``` - 停止。会结束当前功能。
- ```F11``` - 截图。对当前游戏窗口进行截图，开发、调试、提交问题时使用。
- ```F12``` - 日志输出鼠标位置。开发使用。

# 2.问题提交

如果你发现任何问题或者有任何优化建议，欢迎到 ISSUE 中积极提出。
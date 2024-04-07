# 常见Q&A

## bat脚本闪退
使用bat启动时，脚本闪退。有可能是bat的内容编码问题，可以尝试用记事本打开，复制后新建一个粘贴内容进去，然后覆盖保存原来的bat。

## 开始后脚本无反应
常见现象
- 没有自动切换到游戏窗口
- 游戏窗口中无任何动静

尝试使用 __管理员__ 权限运行脚本。

## 开始后角色只会往前走
第一次运行前需要[校准](功能_校准.md)，否则人物无法转向。

## 脚本报错 Error Code From Windows: 5

![需管理员启动](image/error_no_admin.png)

请使用 __管理员__ 权限启动脚本

## 脚本报错 Invalid \\escape

![UTF编码错误](image/error_utf_8.png)

参考 [本链接](https://blog.csdn.net/qq_37151416/article/details/110951127) 设置系统默认的编码格式。

## 脚本报错 feature_keypoints_from_np

![不能有中文路径](./image/chinese_path.png)

in feature_keypoints_from_np
TypeError: NoneType object is not iterable

脚本只能放在 __英文__ 目录下

## 一直在大地图上滑动无法选中传送点

打开地图后，下方有一个缩放条，脚本默认缩小5次。如果有人工缩放导致最后地图不是最小缩放的，就会出现这种情况。手动调整一下。

## 选择传送点后 不会点击传送按钮

全屏模式 + 未激活windows情况下，未激活水印会刚好覆盖到传送按钮的文本，导致识别失败。激活系统可解决。

## libpaddle: 动态链接库(DLL)初始化例程失败

这是文字识别PaddleOCR库的坑，是机器的CPU刚好无法支持脚本，目前没法解决，只能选择使用其他脚本。

## 反复打开菜单无其他动作

观察窗口模式左上角是否白色间隙，有的话尝试关闭HDR功能。
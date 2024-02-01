# 常见问题 Q&A

提问时，请尽量提供详细描述。运行日志在 __.log__ 文件夹中，对应异常截图保存在 __.debug/images__ 中。

## bat脚本闪退
可以在issue中反馈一下，通常是bat的内容编码问题，可以尝试用记事本打开，复制后新建一个粘贴内容进去，然后覆盖保存原来的bat。

## 开始后脚本无反应
常见现象
- 没有自动切换到游戏窗口
- 游戏窗口中无任何动静

尝试使用 __管理员__ 权限运行脚本。

## 开始后角色只会往前走
第一次运行前需要[校准](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E6%A0%A1%E5%87%86)，否则人物无法转向。

## 脚本报错 Error Code From Windows: 5

![需管理员启动](image/error_no_admin.png)

请使用 __管理员__ 权限启动脚本

## 脚本报错 Invalid \\escape

![UTF编码错误](image/error_utf_8.png)

参考 [本链接](https://blog.csdn.net/qq_37151416/article/details/110951127) 设置系统默认的编码格式。

## 脚本报错 feature_keypoints_from_np

File "basicvimg\cv2_utils.py", line 249, in feature_keypoints_from_np
TypeError: "NoneType" object is not iterable

脚本只能放在 __英文__ 目录下

## 一直在大地图上滑动无法选中传送点

打开地图后，下方有一个缩放条，脚本默认缩小5次。如果有人工缩放导致最后地图不是最小缩放的，就会出现这种情况。手动调整一下。

## 选择传送点后 不会点击传送按钮

全屏模式 + 未激活windows情况下，未激活水印会刚好覆盖到传送按钮的文本，导致识别失败。激活系统可解决。

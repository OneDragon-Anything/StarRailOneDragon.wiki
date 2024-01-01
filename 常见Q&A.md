# BUG提交
请尽量提供详细描述。运行日志在 __.log__ 文件夹中，对应异常截图保存在 __.debug/images__ 中。

# bat脚本闪退
可以在issue中反馈一下，通常是bat的内容编码问题，可以尝试用记事本打开，复制后新建一个粘贴内容进去，然后覆盖保存原来的bat。

# 开始后脚本无反应
常见现象
- 没有自动切换到游戏窗口
- 游戏窗口中无任何动静

尝试使用 __管理员__ 权限运行脚本。

# 开始后角色只会往前走
第一次运行前需要[校准](https://github.com/DoctorReid/StarRailAutoProxy/wiki/%E5%8A%9F%E8%83%BD_%E6%A0%A1%E5%87%86)，否则人物无法转向。

# 常见报错

## Error Code From Windows: 5

![需管理员启动](image/error_no_admin.png)

请使用 __管理员__ 权限启动脚本

## Invalid \escape

![UTF编码错误](image/error_utf_8.png)

参考 [本链接](https://blog.csdn.net/qq_37151416/article/details/110951127) 设置系统默认的编码格式。

## feature_keypoints_from_np

File "basicvimg\cv2_utils.py", line 249, in feature_keypoints_from_np
TypeError: "NoneType' object is not iterable

脚本只能放在 __英文__ 目录下
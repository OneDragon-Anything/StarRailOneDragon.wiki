# BUG提交
请尽量提供详细描述。运行日志在 ```.log``` 文件夹中，对应异常截图保存在 ```.debug/images```中。

# 点击开始后
可能需要试用管理员权限运行脚本。

# 脚本闪退
可以在issue中反馈一下，通常是bat的内容编码问题，可以尝试用记事本打开，复制后新建一个粘贴内容进去，然后覆盖保存原来的bat。

# 日志中错误汇总
搜索 ```[ERROR]: 指令执行出错``` 看下方报错提示，可以找到一些对应情况。

## pyautogui.FailSafeException
```pyautogui.FailSafeException: PyAutoGUI fail-safe triggered from mouse moving to a corner of the screen. To disable this fail-safe, set pyautogui.FAILSAFE to False. DISABLING FAIL-SAFE IS NOT RECOMMENDED```

原因：游戏窗口有部分不在屏幕范围内

## cv::matchTemplate
```cv2.error: OpenCV(4.8.0) D:\a\opencv-python\opencv-python\opencv\modules\imgproc\src\templmatch.cpp:1175: error: (-215:Assertion failed) _img.size().height <= _templ.size().height && _img.size().width <= _templ.size().width in function 'cv::matchTemplate'```

原因：匹配使用的模板高或宽比原图还大，需要调整模板图或者原图。
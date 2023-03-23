minicap原生是一张图片available之后，将图片通过socket发送的PC端，达到一种实时的效果。 前者是不会漏图片的，但socket图片传输速度有限，所以帧率不可能达到高刷比如120hz。 限制刷新率后，会舍弃一些图片，比如60hz取图，会出来隔一帧取一帧的效果，来达到实时流的效果。 如果按120hz 往pc转发，那么应该会出现速度不足，导致PC侧严重延迟的现象出现。 测试工具不是为了实时反馈界面变化，而是希望尽可能全地捕获数据，所以，方法是在端侧将所有图片都保存下来。 然后再发送到端侧进行分析处理。这样，截图结果就可以达到按高刷新率保存。

minicap分为两部分，
第一部分是共享库，闭源的，minicap.so 里面封装了核心的逻辑，不同安卓版本不一样。
第二部分是bin文件，是开源的。命令行工具，执行minicap的命令。

minicap与scrcpy的差别
Scrcpy 对比 minicap
1. 获取 frame 数据方式是一致的（sdk19以上）
2. Scrcpy 将 frame 编码h264
3. minicap 将 frame 编码jpeg
 
Scrcpy 处理方式看起来会更好，但是有一个问题，他的设计是将屏幕数据直接发给 PC，然后在 PC 上解码显示，这种方式在网页上却很不好展示。
解决方法：当前摸索出的解决方法，Scrcpy 将 frame 编码 jpeg 发给前端然后通过画布展示，浏览器兼容好，可行性高，minicap

当前已实现的功能
1. 使用 ImageReader 获取 frame 数据，通过 libjpeg-turbo 编码 jpeg
2. 控制帧率，压缩率，缩放比例，可以减少带宽占用，提高流畅性

如何提升到PC侧的整体时延？
https://github.com/openstf/minicap
1. For maximum FPS we recommend running minicap at half the real vertical and horizontal resolution. 
2. Decent and usable but non-zero latency. Depending on encoding performance and USB transfer speed it may be one to a few frames behind the physical screen.
3. On Android 4.2+, frames are only sent when something changes on the screen. On older versions frames are sent as a constant stream, whether there are changes or n
minicap本身的逻辑是：界面发生变化才会发一帧，不变不发。

过程：
1. 帧数据jpeg编码 （编码尺寸越大，可能耗时越长），依赖端侧本身的cpu性能。
2. 数据usb传输（一帧文件越大，耗时越长）

可能的方式：
1. 减少尺寸（编码时长跟尺寸是什么关系？如果是尺寸越小，编码越快，那可以直接减少尺寸就行。）
2. 降低图片质量 JPEG quality (0-100).  （minicap默认质量是80）

https://github.com/openstf/minicap/blob/master/jni/minicap/minicap.cpp
#define DEFAULT_JPG_QUALITY 80

minicap原生指令：
  "Usage: %s [-h] [-n <name>]\n"
    "  -d <id>:       Display ID. (%d)\n"
    "  -n <name>:     Change the name of the abtract unix domain socket. (%s)\n"
    "  -P <value>:    Display projection (<w>x<h>@<w>x<h>/{0|90|180|270}).\n"
    "  -Q <value>:    JPEG quality (0-100).\n"
    "  -s:            Take a screenshot and output it to stdout. Needs -P.\n"
    "  -S:            Skip frames when they cannot be consumed quickly enough.\n"
    "  -r <value>:    Frame rate (frames/s)"
    "  -t:            Attempt to get the capture method running, then exit.\n"
    "  -i:            Get display information in JSON format. May segfault.\n"
    "  -h:            Show help.\n",


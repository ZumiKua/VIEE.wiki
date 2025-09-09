0. **注意！** BizHawk关于存档的机制和其他模拟器不同，读取SaveState（快照）会同时覆盖你的游戏内存档（SaveRAM）！同时，它在存档时并不一定会将存档写入硬盘，而是在退出程序时才会写入。如果需要将存档立刻写入硬盘，请使用`Ctrl+S`或者通过菜单`File > Save RAM > Flush Save Ram`保存。  
鉴于上述机制，请尽量只使用一种存档方式，例如仅使用快照或仅使用游戏内存档。因为快照机制更加稳健，不会丢失，更建议使用快照。  
更多关于该机制的内容，请参考：[https://github.com/TASEmulators/BizHawk/issues/2175](https://github.com/TASEmulators/BizHawk/issues/2175)

1. 请先确保你的系统安装了.NET 8.0 Runtime，若没有安装，请前往下面贴出的地址安装（选择Run desktop apps）。若你没有安装.NET 8.0 Runtime，在之后运行VieeSubtitleGenerator时也会提醒你安装。  
[https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0/runtime)

2. 前往 [Release](https://github.com/ZumiKua/VIEE/releases) 界面下载最新版本的zip包。并解压到任意路径下。

3. 解压后可以看到两个文件夹，`BizHawk-2.10-win-x64`里放着的是模拟器，`VieeSubtitleGenerator`里放着的是字幕生成工具。

4. 打开`BizHawk-2.10-win-x64`文件夹，运行`EmuHawk.exe`。

5. 首先我们需要设定好PS1的BIOS。打开菜单`Config > Firmware...`，在弹出的对话框中选择`Open Firmware Folder`,会打开存放BIOS用的文件夹。将准备好的PS1 BIOS文件放到该文件夹内，然后回到对话框中点击`SCAN`，即可自动识别PS1的BIOS。  
因版权问题，这里无法提供PS1 BIOS的下载，需要各位自行准备，请注意BizHawk对BIOS的版本要求非常严格，只支持VERSION3.0的版本，还请注意。在Firmware对话框找到PSX对应的项后（共计3个，分别是U（USA），J（Japan）和E（Europe））右键菜单中选择Info可以查看BIOS相关的更多信息。  
目前本项目支持的游戏仅有日版，所以这里只需要日版的BIOS即可。BizHawk所需要的日版BIOS为机器SCPH-5500上附带的BIOS。

6. 将ROM的CUE文件拖到我们的模拟器窗口或者通过菜单`File > OpenROM...`打开受支持的ROM。

7. 此时`Tools > External Tool > VieeExtractor`应该不再是灰色禁用状态了，点击它，打开我们的插件。（这里可能会弹出对话框问我们是否确认，若您信任本项目，请点击是。）

![插件界面](images/viee_extractor.png)

8. 如图，这就是我们的模拟器界面以及插件界面。其中我们的插件界面分为四个部分：

    1. 是否在快进时也识别文字（默认的快进快捷键为SHIFT+TAB）

    2. 用于展示当前识别出来的文字

    3. 用于展示当前识别出来的选项

    4. 当前连接进来的客户端数量，当按照下文设置好`VieeSubtitleGenerator`后，这里的数字会变成1。  

9. 现在，打开OBS。若想捕获游戏界面，可以在OBS的来源界面创建`游戏采集`，然后选择仅采集特定窗口，在窗口中选择我们的模拟器窗口（注意不是插件的窗口，你选择的窗口应该是[EmuHawk.exe] 游戏标题）。

10. 打开OBS的菜单`工具 > WebSocket服务器设置`(若没有该选项说明你的OBS版本过老，OBS从`28.0.0`开始自带了WebSocket支持)，勾选`开启 WebSocket 服务器`，然后输入一个密码（或者也可以点击生成密码，生成的密码可以通过点击`显示连接信息`查看）。

![OBS配置](images/obs-websocket.png)

11. 打开zip解压出来的另一个文件夹`VieeSubtitleGenerator`，运行`VieeSubtitleGenerator.exe`。

![VieeSubtitleGenerator](images/viee_subtitle_generator.png)

12. 在①号区域填入刚刚在OBS中设置的密码。然后点击②`Connect to OBS`，如果没有发生意外的话区域⑤的内容应该会变成`OBS Not Recording`，它代表了当前OBS的状态——没有在录制。接下来点击③，它会与`VieeExtractor`建立连接，如果没有意外的话，区域⑥的文字会变成`Extractor Connected`。若这些步骤出现了意外，请参考⑦号区域，那里会显示连接失败的原因。  
④号区域的复选框是是否在生成的字幕中保留打字机效果的开关。部分游戏在显示文字时是按顺序一个一个字显示出来，若打开此开关，则我们最终生成的SRT文件中也会保留此效果，该开关会极大增加生成出来的SRT文件的条目数量，无特殊需求的话不建议打开。

13. 现在我们便可以在OBS中点击`开始录制`，然后去操作游戏，`VieeSubtitleGenerator`会将`VieeExtractor`识别出来的文字连同当前OBS录制的时间戳记录在内存中，当你在OBS中点击`结束录制`时，会在OBS生成的视频文件所在文件夹下生成和视频文件同名的`.srt`文件。如果此次游玩过程中还识别到了选项内容，会额外生成一个`.choices.srt`文件，里面是选项的字幕。

如果已经在其他模拟器中有了存档，希望导入到BizHawk中，请参考[这里](%E5%A6%82%E4%BD%95%E5%B0%86%E5%85%B6%E4%BB%96%E6%A8%A1%E6%8B%9F%E5%99%A8%E7%9A%84%E5%AD%98%E6%A1%A3%E8%BD%AC%E7%A7%BB%E5%88%B0-BizHawk-%E4%B8%AD)
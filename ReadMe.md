# Raw Accel 简体中文汉化版

本仓库基于 Raw Accel v1.7.1，提供 Windows 图形界面的简体中文汉化源码和安装包。此项目是社区汉化版，并非 Raw Accel 官方发行版本。原项目及官方发布请访问 [RawAccelOfficial/rawaccel](https://github.com/RawAccelOfficial/rawaccel)。

汉化范围包括主窗口、菜单、参数、图表、设备管理、提示、参数校验错误与关于窗口。驱动、协议、配置 JSON 字段、签名及安装逻辑未修改。修改清单见 [README_CN.txt](README_CN.txt)，对应补丁见 [chinese-ui.patch](chinese-ui.patch)。

下载汉化安装包请查看本仓库的 Releases。构建源码需要 Visual Studio/MSBuild、.NET Framework 4.7.2 Targeting Pack、Visual C++ 工具链和 Windows Driver Kit；GUI 项目还依赖 Newtonsoft.Json 13.0.1。原作者版权及 MIT 许可见 [LICENSE](LICENSE)。

## 上游项目说明

# Raw Accel

Raw Accel is a Windows 10 & Windows 11 x86-64 driver which allows for the acceleration of mouse input in the raw input stream. It started as a replacement for [InterAccel](https://github.com/KovaaK/InterAccel) and has been extended with more acceleration types, charts, and other features.

## Anti-Cheat Friendly

[Releases](https://github.com/a1xd/rawaccel/releases/latest) of the Raw Accel driver are signed and run in system space. Raw Accel only modifies mouse input by a constant set of formulas, and adds a one-second delay when changing settings in order to mitigate its abuse.

## Getting Help

For an overview of everything Raw Accel has to offer, please see the [guide](doc/Guide.md). For questions, see the [FAQ](doc/FAQ.md) first.

## Development

Development of Raw Accel is ongoing. See "User Interface 2.0" below for work on next release. Bug reports and pull requests are always welcome.  Join [our Discord server](https://discord.gg/7pQh8zH) if you want to stay updated with releases or say hello.

### User Interface 2.0
The next release of Raw Accel is planned to have a new User Interface. Work for this is ongoing at https://github.com/RawAccelOfficial/rawaccel/tree/userinterface. Check out the ReadMe in that branch if interested in contributing.

## External Websites
Raw Accel has moved from its old home at https://github.com/a1xd/rawaccel to https://github.com/RawAccelOfficial/rawaccel. (If you are unsure, you can check that the original link redirects to the new one.)  
The latest version of Raw Accel is always hosted [here on github](https://github.com/RawAccelOfficial/rawaccel). There is no other site or mirror where you can be sure get official versions of Raw Accel.   
Raw Accel is not affiliated with any external websites, such as rawaccel.net or rawaccel.com. If Raw Accel ever were to be affiliated with an external site, it would be mentioned here on github first.

## Credits
simon - Driver & Acceleration Logic  
\_m00se\_ - GUI, Gain features, Acceleration types  
Sidiouth  - Primary tester and sounding board  
TauntyArmordillo - Originator of the ideas behind Synchronous and Natural curve types
Kovaak - Brought us together

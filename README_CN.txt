Raw Accel 简体中文汉化源码

本目录是 Raw Accel v1.7.0 的源码副本，已将 GUI 可见文本翻译为简体中文。

源码中的 `grapher/Program.cs` 还会把未安装驱动时的启动错误翻译为中文；日志文件仍保留原始异常信息，便于排查。

主要改动
- 主窗口、菜单、按钮、标签、错误提示和关于窗口的中文显示。
- 加速模式、参数、图表标题、设备设置和主题菜单的中文显示。
- 主题菜单显示中文名称，但配置保存仍使用官方英文主题标识。
- 未修改驱动、协议、JSON 字段、枚举值、设备字段、驱动签名或安装逻辑。

构建要求
- Visual Studio / MSBuild
- .NET Framework 4.7.2 Targeting Pack
- Visual C++ 工具链与 Windows Driver Kit（完整解决方案还包含 C++/CLI wrapper）
- Newtonsoft.Json 13.0.1

构建 GUI 时应使用原始 grapher.csproj；完整解决方案仍需按官方项目要求构建 wrapper 和其他 C++ 项目。

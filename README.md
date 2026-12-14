# Panel Studio

面向淘晶驰（TJC）串口屏的 Windows 界面设计与仿真工具。本仓库提供客户端、MCP 接入说明和 AI Skill。

## 下载与启动

请在 [Releases](https://github.com/PlayerPencil/Panel-Studio/releases) 下载 **PanelStudio-版本号-win64.zip**，完整解压后运行 **PanelStudio.exe**。请保留同目录的运行依赖。需要 Microsoft Edge WebView2 Runtime。

第一次使用可从储能示例开始。按 F5 查看仿真，点击底栏查看 Flash、RAM 和刷新负载。生成 TFT 需自行安装匹配的官方 USART HMI 组件，在“设置与授权”选择 1.68.2.3038 或 1.68.3.3039 并保存。

## AI 接入

1. 打开 Panel Studio，在底栏确认 MCP 已开启。
2. 点击 MCP，复制本机配置到支持 MCP 的 AI 客户端。入口为 `PanelMCP/PanelMCP.exe`，同目录的运行依赖需保留。
3. 将 `Skills/tjc-panel-studio` 放入客户端的技能目录，或使用 `guide.read` 读取内置指南。先用 `project.inspect` 查询当前工程和权限。

## 版本和授权

未注册时，每个普通工程可编辑 1 至 3 页。含高级控件、滚动容器、自定义组件或超过 3 页的工程只读打开。需要注册时，在设置中导出申请文件，扫码联系发行方，再在原电脑上导入离线许可证。

本项目是独立开发工具。下载到实屏前，请核对设备型号、编译器版本与目标串口，并保留原工程备份。

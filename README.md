# Kimi 桌面伙伴 1.0.0 便携版（AstrBot 适配）

Windows 桌面宠物（Electron 便携版），在原项目基础上接入了 AstrBot 状态桥接。

## 来源与致谢（Credits）

本仓库是**衍生版本，并非原创**：

- **原项目**：[Ancientandmodern/kimi-desktop-pet](https://github.com/Ancientandmodern/kimi-desktop-pet) —— 独立桌面版 Electron 桌宠，包含动画序列、交互状态机、Kimi 会话联动、监控面板与额度查询。项目代码与美术资源版权归原作者 **Ancientandmodern** 所有。
- **原始角色形象**：由 B 站 UP 主 **ZipZipPipe** 创作设计。
- **Q 版化二创与逐帧动画设计**：由原作者使用 GPT 完成，共 17 组关键姿势的透明通道序列帧。
- 原项目 Release 页面：[v1.0.0](https://github.com/Ancientandmodern/kimi-desktop-pet/releases/tag/v1.0.0)

**本仓库相对上游的改动**（仅此而已）：

1. 新增 AstrBot 插件 `astrbot_plugin_pet_bridge`（见 `astrbot_plugin_pet_bridge.zip`）：把 AstrBot 的工作状态（working / idle / failed / cancelled）与脱敏监控指标同步给桌宠。只读取状态与统计，不读取聊天正文，也不写入 API Key。
2. 桌宠监控面板新增「AstrBot」数据来源：上下文长度、轮次 / 步数、Token 速度；Kimi 额度不可用时，剩余额度回退显示 AstrBot 当前供应商账户余额。
3. 用 electron-builder 把独立桌面版打包为 Windows 便携版 exe。
4. 对桌宠控制面板进入从实体摁键替换为右键桌宠本体。

除上述改动外，动画、美术素材、界面与结构均来自原项目。

## 内容

| 文件 | 说明 |
| --- | --- |
| `KimiDesktopPet-1.0.0-portable.exe` | 便携版桌宠本体，双击运行（约 97 MiB，超过网页上传限制，作为 [Releases v1.0.0](https://github.com/Sonetto1s2/kimibot/releases/tag/v1.0.0) 附件提供） |
| `astrbot_plugin_pet_bridge.zip` | AstrBot 桥接插件（可选） |
| `使用说明.txt` | 安装与使用说明 |

## 用法

1. 到 [Releases v1.0.0](https://github.com/Sonetto1s2/kimibot/releases/tag/v1.0.0) 下载 `KimiDesktopPet-1.0.0-portable.exe`，双击运行。首次启动会解压到系统临时目录，等几秒会出现桌宠。若 SmartScreen 提示未知发布者，点「更多信息 → 仍要运行」（未做数字签名）。
2. 想让桌宠显示 AstrBot 状态：在 AstrBot WebUI → 插件 → 从文件安装，选择 `astrbot_plugin_pet_bridge.zip`，启用即可。
3. AstrBot 处理消息时，桌宠会弹钢琴并冒一句台词；完成后收尾，失败或取消时退场。

更多说明见 `使用说明.txt`。

## 许可与版权

上游仓库目前**没有附带 LICENSE 文件**，其 README 表明项目「遵循开源与非商业学习交流目的」。因此：

- 本项目同样仅作学习、交流等非商业用途；
- 代码、美术素材与角色形象的版权归原作者 **Ancientandmodern** 与形象设计者 **ZipZipPipe** 所有；
- 转载请注明来源并保留原作者署名，不要用于商业用途。

如果原作者认为本衍生仓库的署名或分发方式有不妥之处，请提 Issue，我会尽快调整或移除。

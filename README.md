# 白色大肥龙 · WhiteDragon

一只常驻在 Windows 桌面上的小龙。平时趴着托腮发呆，鼠标靠近时会起身打招呼，双击还会向你挥手。拖到屏幕左、右或下边缘，她会悄悄探出半个身子；拖到上沿，她会单手挂住屏幕边缘。鼠标移过去会晃得更明显，快速双击两次还能触发掉落、晕眩和扇翅飞回原位的彩蛋。

**Windows 10/11（x64）原生桌宠。** 基于 Win32 API 开发，便携免安装，不内置浏览器内核，也不需要常驻语音模型。不修改 ChatGPT 客户端、聊天头像或内置桌宠。

## 下载与运行

最新版本 **v0.6.2**：[下载 WhiteDragon-v0.6.2.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.6.2/WhiteDragon-v0.6.2.zip) · [本版说明](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/tag/v0.6.2) · [历史版本](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases) · [更新日志](CHANGELOG.md)。

完整解压 ZIP，进入 `PetOnly/` 或 `QuickChat/` 运行 `WhiteDragon.exe`。发行包内附 `更新说明.md`。

> 请保持 `WhiteDragon.exe` 与同目录的 `dragon.frames` 放在一起，不要单独移动运行。

| 内容 | 说明 |
| --- | --- |
| `PetOnly/` | **纯桌宠版**。动作和气泡台词完全离线，点击气泡不会打开网页。 |
| `QuickChat/` | **快捷聊天版**。点击气泡或菜单「打开 ChatGPT」，优先启动官方 Windows 客户端；找不到或启动失败时由默认浏览器打开官网首页。也可通过右键菜单直接打开网页；网页链接可在 `ChatURL.txt` 配置，默认不绑定账号或对话。不要公开分享带有私人链接的配置。 |
| `SOURCE/` | 两个分支共用的源代码。只使用桌宠，无需自行编译。 |
| `GIF/` | 当版动作预览。基于当版素材生成，并非 Windows 实机录屏。 |

v0.6.2 的 `GIF/逐帧校色表/` 另附 129 张程序帧的前后对照和取色数据。该版本已完成交叉编译、离线渲染与解压校验，尚未在 Windows 实机验证。

早期未分支的版本保留单包结构。

## 操作指南

| 交互需求 | 操作方式 |
| --- | --- |
| 移动与缩放 | 左键拖拽移动；悬停时滚动滚轮，或通过右键菜单调整尺寸。 |
| 锁定大小 | 右键选择「锁定大小」，同时禁用滚轮和菜单缩放。 |
| 锁定位置 | 右键选择「锁定位置」；锁定后悬停，点小锁只解锁位置。 |
| 挂沿彩蛋 | 把角色拖到屏幕上沿。未锁定位置时，快速连续双击两次，肥龙会掉落，晕一下再飞回原挂点。 |
| 调节气泡 | 通过右键菜单调整空闲气泡的频率。台词是本地预设文本，不是 AI 实时生成。 |
| 开机自启动 | 默认关闭，按需从右键菜单开启。 |
| 与 ChatGPT 一起启动 | QuickChat 的 `ChatGPT-and-Dragon.cmd` 可同时启动客户端和桌宠，不修改原程序图标。 |

- **避让与免打扰：** 贴近屏幕顶部时，气泡优先显示在角色侧边；没有足够位置就不弹。检测到全屏应用时，不主动显示气泡。
- **签名：** 当前 EXE 未签名，Windows 可能显示未知发布者。不建议为此关闭系统安全保护。
- **升级：** 先从系统托盘退出旧版，再将新版整包解压到新目录。不要把旧版 `dragon.frames` 和新版 EXE 混用。
- **卸载：** 如果开启过自启动，先在菜单里关闭，再退出并删除解压目录。

## 来源、许可与反馈

白色大肥龙是独立制作的 Windows 桌宠，角色造型参考自[龙娘客厅 · GPT 小姐](https://whitedragonnest.com/studio/)。本项目与 OpenAI、ChatGPT 及参考作品作者无官方合作或背书。QuickChat 只负责启动官方客户端或打开网页，不接入 ChatGPT API，也不修改客户端。

**源代码与美术素材分别说明。** 发行包中的源码供查阅，项目尚未为自有代码声明开源许可证。角色立绘、运行时动画帧（`dragon.frames`）、程序图标与演示 GIF 不作为源码许可的一部分。[上游素材声明](https://github.com/MissGPT-DragonDen/gpt-miss-pet/blob/main/ASSET_RIGHTS.md)中的 CC0 仅涵盖上游发布者有权处置的贡献，不涵盖第三方角色设计、参考素材或商标。素材署名用于说明来源，不代表已取得再分发授权。

遇到问题或有改进建议，欢迎提交 [GitHub Issues](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/issues)。请附上桌宠版本、所用分支和复现步骤；涉及显示问题时，也请注明屏幕分辨率和系统缩放比例。

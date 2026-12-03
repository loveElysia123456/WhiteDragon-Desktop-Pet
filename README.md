# 白色大肥龙 · WhiteDragon

一只常驻在 Windows 桌面上的小龙。平时趴着托腮发呆，鼠标靠近时会起身打招呼，双击还会向你挥手。拖到屏幕左、右或下边缘，她会悄悄探出半个身子；拖到上沿，她则会单手挂在那里。

**Windows 10/11（x64）原生桌宠。** 基于 Win32 API 开发，便携免安装，不内置浏览器内核，也不需要常驻语音模型。不修改 ChatGPT 客户端、聊天头像或内置桌宠。

## 下载与运行

到 [Releases](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases) 查看全部 11 个版本。新用户推荐 [v0.3.4](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/tag/v0.3.4)：下载 [WhiteDragon-v0.3.4.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.3.4/WhiteDragon-v0.3.4.zip)，完整解压后进入对应分支运行 `WhiteDragon.exe`。各版本变更见 [CHANGELOG.md](CHANGELOG.md)。

> 请保持 `WhiteDragon.exe` 与同目录的 `dragon.frames` 放在一起，不要单独移动运行。

| 内容 | 说明 |
| --- | --- |
| `PetOnly/` | **纯桌宠版**。动作和气泡台词完全离线，点击气泡不会打开网页。 |
| `QuickChat/` | **快捷聊天版**。点击气泡或菜单「打开 ChatGPT」，默认使用系统浏览器打开官网首页，不绑定账号或预设对话。可自行在 `ChatURL.txt` 填入自己的 ChatGPT 对话链接；不要公开分享这个配置。 |
| `SOURCE/` | 两个分支共用的源代码。只使用桌宠，无需自行编译。 |
| 版本 GIF | 与三个目录同层的效果预览。基于当版素材生成，并非 Windows 实机录屏。 |

早期未分支的版本保留单包结构。

## 操作指南

| 交互需求 | 操作方式 |
| --- | --- |
| 移动与缩放 | 左键拖拽移动；悬停时滚动滚轮，或通过右键菜单调整尺寸。 |
| 锁定大小 | 右键选择「锁定大小」，同时禁用滚轮和菜单缩放。 |
| 锁定位置 | 右键选择「锁定位置」；锁定后悬停，点小锁只解锁位置。 |
| 调节气泡 | 通过右键菜单调整空闲气泡的频率。台词是本地预设文本，不是 AI 实时生成。 |
| 开机自启动 | 默认关闭，按需从右键菜单开启。 |
| 与 ChatGPT 一起启动 | QuickChat 的 `ChatGPT-and-Dragon.cmd` 可同时启动客户端和桌宠，不修改原程序图标。 |

- **避让与免打扰：** 贴近屏幕顶部时，气泡优先显示在角色侧边；没有足够位置就不弹。检测到全屏应用时，不主动显示气泡。
- **签名：** 当前 EXE 未签名，Windows 可能显示未知发布者。不建议为此关闭系统安全保护。
- **升级：** 先从系统托盘退出旧版。跨版本建议整包解压到新目录。从 v0.3.3 升级到 v0.3.4 可只替换同分支的 EXE；如果旧版带有私人入口，单独换 EXE 会保留 `ChatURL.txt`。删除该文件或用官网地址覆盖，才能恢复默认首页。分享时使用干净的发行包。
- **卸载：** 如果开启过自启动，先在菜单里关闭，再退出并删除解压目录。

## 来源、许可与反馈

本项目为非官方同人作品，与 OpenAI、ChatGPT 及角色作者没有官方合作或背书。造型参考：[龙娘客厅 · GPT 小姐](https://whitedragonnest.com/studio/)。

代码与角色素材分别核对许可。[上游素材声明](https://github.com/MissGPT-DragonDen/gpt-miss-pet/blob/main/ASSET_RIGHTS.md)只涵盖发布者有权处置的部分，不覆盖第三方角色、设计或参考图权利。

欢迎通过 GitHub Issues 反馈问题或建议。请注明 Windows 版本、肥龙版本及分支，并列出复现步骤。贴边或显示问题请补充屏幕分辨率和系统缩放比例；上传截图前请遮挡私人对话链接。

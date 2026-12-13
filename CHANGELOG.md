# 更新日志

按版本记录功能新增、优化、修复及归档差异。各版本 ZIP 可在 [Releases](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases) 下载。

## v0.6.3｜捉宠与起身动作补帧

- **优化：** 补齐挂沿彩蛋的坠落、撑起与起飞过渡，减少突然跳切。
- **优化：** 重做趴窝、撑起、站立及反向过渡，重新对齐头部、尾巴和着地位置，减轻衣服线条粗细跳变。
- **版本：** 采用原版 fix 2，保留原有关键帧，不包含后续两轮校色。Windows x64 双版已完成交叉编译与解压校验，未做 Windows 实机交互验证。
- **发行附件：** [WhiteDragon-v0.6.3.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.6.3/WhiteDragon-v0.6.3.zip)。

## v0.6.2｜全动作统一校色

- **优化：** 校准全部 129 张程序帧，分别处理白色亮面、淡紫阴影和肤色，减少动作切换时的跳色。保留轮廓、抓点和动作节奏。
- **验证：** Windows x64 双版已通过交叉编译、离线渲染和解压校验，本构建尚未在 Windows 实机验证。
- **发行附件：** [WhiteDragon-v0.6.2.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.6.2/WhiteDragon-v0.6.2.zip)，随附 6 张逐帧对照图和取色 CSV。

## v0.6.1｜高清悬挂与趴窝肤色

- **优化：** 悬挂与回挂使用同一套高清立绘，等比放大约 6%，保留上沿抓点。日常趴窝肤色向起身、站立对齐；起飞时的内层发束单独收淡。
- **发行附件：** [WhiteDragon-v0.6.1.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.6.1/WhiteDragon-v0.6.1.zip)。

## v0.6.0｜掉落连招与撑起过渡

- **新增：** 顶部彩蛋在眩晕与起飞之间加入侧身撑起；保留蚊香眼和环绕星星，并更新撑起、起飞表情。
- **优化：** R2 修正坠落偏灰和半透明换帧。R3 重绘高清坠落并逐段校正白紫配色。
- **发行附件：** [WhiteDragon-v0.6.0-R3.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.6.0/WhiteDragon-v0.6.0-R3.zip)。R2 / R3 不另立版本号。

## v0.5.0｜坠落重绘与快捷聊天客户端优先（预发布）

- **新增：** 后仰坠落和躺地眩晕动画。QuickChat 优先打开 Windows 客户端，无法打开时回退网页。
- **发行记录：** [v0.5.0 预发布](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/tag/v0.5.0)。

## v0.4｜挂沿掉落彩蛋

- **新增：** 悬挂时快速连续双击两次，触发掉落、眩晕与扇翅回挂。
- **调整：** 清理带用户名字或个人使用习惯的离线气泡台词。
- **发行记录：** [v0.4](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/tag/v0.4)。

## v0.3.4｜气泡避让，不再挡脸

- **优化：** 单手挂在上沿或贴顶趴卧时，气泡优先显示在角色侧边；没有空位就不弹。
- **修复：** 切换动作时重新检查气泡位置，避免遮挡角色。立绘与动作无变动。
- **发行附件：** [WhiteDragon-v0.3.4.zip](https://github.com/loveElysia123456/WhiteDragon-Desktop-Pet/releases/download/v0.3.4/WhiteDragon-v0.3.4.zip)。

## v0.3.3｜左侧探头与顶部单手悬挂

- **新增：** 左边缘支持探头、挥手和缩回，动作与右侧镜像对称。
- **新增：** 贴到顶部时单手抓住上沿，鼠标悬停时身体轻晃。
- **归档说明：** QuickChat 默认打开官网首页，不含私人对话绑定。

## v0.3.2｜恢复裙褶阴影，优化小尺寸清晰度

- **优化：** 恢复站姿的浅紫裙褶层次；缩小显示时单独强化衣服线条。
- **兼容性：** 动作与 `dragon.frames` 素材格式不变。

## v0.3.1｜调淡主色调

- **优化：** 调淡偏浓的紫色，让配色更接近参考原画。动作保持不变。

## v0.3｜新增屏幕边缘探头交互

- **新增：** 贴右边或底部时切换为半身姿势，悬停时探出挥手，移开后收回。
- **升级提示：** 需同时替换 `WhiteDragon.exe` 与 `dragon.frames`。

## v0.2.3｜独立锁定位置

- **新增：** 可锁定位置；悬停点击小锁只解锁位置，不影响大小锁。两种锁定状态均会保留。

## v0.2.2｜双击挥手，扩充离线台词

- **新增：** 双击挥手打招呼，离线台词扩充至 88 条。
- **新增：** 锁定大小后，滚轮和菜单都不能改变尺寸。

## v0.2.1｜拆分纯桌宠与快捷聊天版

- **调整：** 首次拆分为 PetOnly 和 QuickChat。PetOnly 点击气泡不打开网页。

## v0.2.0｜新增气泡与尺寸记忆

- **新增：** 悬停和空闲气泡、拖动限位、尺寸记忆，以及可选的开机自启动。
- **归档说明：** 历史单包，归档版气泡入口默认打开官网首页。

## v0.1.1｜小得意变成偷笑

- **优化：** 表情调整为自然睁眼、嘴角微翘的偷笑，主要变更是美术素材。
- **归档说明：** 历史单包。

## v0.1｜初代便携版

- **初始功能：** 便携运行、托腮待机、悬停起身打招呼、拖拽和菜单缩放。
- **归档说明：** 历史单包。

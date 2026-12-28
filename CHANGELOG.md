# Changelog

版本号跟随 `package.json`。日期为本地时间。

## 1.14.2

- **兼容 DSH 0.4.0-rc.1**
  - `engines.dsh` 改为 `^0.4.0-rc.1`，`peerDependencies.@deepseek-ai/dsh-tools` 改为 `>=0.4.0-rc.1`
  - **适配 `ctx.llm.listModels()` 改为异步**：DSH 0.4 返回 Promise，旧写法按同步数组读取会永远得到空目录。`translate.js` 的模型路由（`modelsOf / resolveRoute / routeInfo`）改为异步解析，并缓存同一轮路由查询的模型目录；`/state` 路由改为 `await routeInfo()`
  - 修复两个连带问题：配置的模型是否存在于宿主目录无法被正确校验；没有当前会话模型时无法自动选中目录里第一个可用模型
  - 回归测试把模型目录 mock 改为异步接口，新增「配置不存在的模型必须回退」与「`routeInfo` 等待异步目录」两条断言
  - README / 维护手册改为 DSH 0.4 的安装方式与 6 处兼容性检查点

## 1.14.1

- **兼容 DSH 0.3.0-rc.3**：`connection.requestRejection()` 已在 DSH 0.2.2-rc.2 之后移除（Cordis Connection 改为 `admit()`，WebServer 路由改由 `auth` 声明准入）。旧写法在 0.3.0-rc.3 上会抛异常被捕获成 503，导致所有 `/api/anima-studio/*` 接口不可用
  - 改为 `ctx.webServer.register({ kind: 'exact', auth: 'required', ... })`，由宿主统一做 Token / Origin / 准入校验（已适配新版的第三方插件 `dsh-image-gen` 0.13.0 也是这个写法）
  - `engines.dsh` 改为 `^0.3.0-rc.3`

## 1.14.0

- **转换结果缓存现在会过期**（10 分钟 TTL），并且 key 里带上实际使用的模型通道——换了模型或改了词库不用再重启 dsh 才能看到新结果
- **词库加了同义词表与更多颜色**：`黑丝 → black pantyhose`、`及腰长发 → very long hair`、`一丝不挂 → completely nude` 等 23 条口语句式；颜色表新增 `墨绿 / 湖蓝 / 靛蓝 / 酒红 / 桃红 / 咖啡色 / 玫瑰金…` 共 22 个词，配合「颜色 + 头发/眼睛/裙子」组合规则覆盖更多写法
- **新增配置 `appearanceBlocklist`**：角色自动补外观时跳过指定标签（逗号分隔，如 `huge breasts, ring`），解决「不想被自动补上某些外观标签」的问题
- **转换改为渐进回显**：点「中文 → 标签」先用内置词典立刻把结果写进输入框，模型返回后再替换并说明——长句不必干等一两秒的空窗

## 1.13.1

- **图库卡片按钮重排**：加上「打开」后四个按钮在窄卡片里被挤断行、删除被边框裁掉。现在元信息（★ / 尺寸 · 步数）独占一行，按钮作为一组右对齐、必要时整组换行，并收紧了内边距与字号

## 1.13.0

- **图库卡片新增「打开」**：用本机默认看图程序打开这张图（Windows `explorer.exe`、macOS `open`、Linux `xdg-open`）。路径由任务 ID 推导，不接受任意路径；文件不存在时给出明确提示
- `/action` 新增 `action: 'open'`，返回真正打开的文件路径，方便排查

## 1.12.1

- **修复：图生图 / 蒙版重绘在提示词为空时，画面内容会漂移**（典型现象：NSFW 参考图生成出 SFW 结果）。原因是空提示词让模型按「平均值」重建，内容标签全部丢失；现在提示词为空且参考图来自图库时，**自动沿用那张图的提示词**，并弹提示告知
- **修复：高级设置里选中的预设，切到对话再回来后显示成「未选择」**。原因是 `selectedPreset` 只存在组件状态里，插件卸载会丢失；现在写入本机存储（`anima-studio-preset-active-v1`），重新挂载时恢复，预设被删掉则自动清空
- 模式说明同步：图生图 / 蒙版重绘标注「留空会沿用参考图的提示词」
- **修复：生成中切到对话再回来，页面显示「没有在生成」**。任务只在组件状态里，卸载即丢；现在重新挂载后第一次拿到任务列表时，若还有 `queued / running` 的任务就直接接管（预览区继续显示进度），计时也改用任务真实开始时间
- **「词库全部负面」加了风险标注**：选项标红并注明「含 nsfw 类」，套用时改为警告提示——这批 134 条里包含 `nsfw / nude / explicit / suggestive / censored`，画成人内容时会把画面压成 SFW

## 1.12.0

- **中文转换的模型通道改为「跟随 DSH 当前模型」**。原来写死 `deepseek-account / deepseek-flash`，账号改名或换通道后会一直失败。现在按顺序解析：
  1. 配置里写的 `llmProvider / llmModel`——**但必须存在于宿主目录**（`ctx.llm.listProviders/listModels`）
  2. `agentDefaultModel.currentSelection()`，即 DSH 当前会话 / 默认模型
  3. 宿主目录里第一个可用的 provider + 它的第一个模型
  4. 目录接口缺失时退回旧默认（兼容老宿主）
  结果缓存 30 秒，不会每次转换都列一遍目录
- 「中文 → 标签」旁边的 `?` 现在会写明**实际用的是哪条通道**（配置 / 跟随当前模型 / 自动选中 / 不可用）
- `llmProvider`、`llmModel` 默认值改为空（= 跟随）；`/state` 新增 `llmProvider / llmRouteSource / llmRouteReason` 便于排查
- 只有「模型不接受 reasoningEffort」时才降档重试，其它错误直接报出来，不再吞掉失败原因
- 提示气泡的多行文字改为按行渲染（Hint / Tip），「中文 → 标签」旁那条带通道说明的长提示不再叠字

## 1.11.2

- **修复：图生图 / 蒙版重绘 / ControlNet 在提示词为空时无法生成**。此前进制条件写成了「任何模式都必须有画面描述」，导致只选参考图、不写提示词时按钮灰着、点了没反应。现在只有文生图强制要求描述，其余模式允许留空（画面由参考图决定）；服务端 `/generate` 与对话工具 `anima_generate_image` 的校验同步放宽
- 模式说明补上「提示词可留空」，空态提示也写明

## 1.11.1

- **安全加固**：所有 `/api/anima-studio/*` 路由接入宿主栅栏 `ctx.connection.requestRejection()`——Host/Origin 被伪造（DNS 重绑定）或未认证的请求直接 401/403/503，不再执行。此前一条外部页面也能调用这些路由（插件市场收录评论 #17961 指出）
- 仓库地址随 GitHub 账号改名从 `WenhuarenNB` 迁到 `WenWenttt`：README、徽章、issue 模板、发版脚本同步更新（旧地址由 GitHub 自动重定向）

## 1.11.0

- **LoRA 下拉支持搜索**：打开即可输入名称过滤（如 `night`、`illust`），↑↓ + Enter 选择；LoRA 很多时不用再靠滚动
- **提示气泡只留在需要解释的地方**
  - 保留：LoRA 名称（点开可搜索、↑↓ 选择）、权重（0–2 的常用区间）、应用位置（仅模型 vs 模型+CLIP）、尺寸被禁用的原因
  - 去掉：预设行内 ×、预设框箭头、参考图清除、图库星标、面板关闭、+ 添加 LoRA —— 这些一眼就懂，弹气泡只是噪音（`aria-label` 仍保留，读屏软件照常读）
- **气泡不再挡住下拉菜单**：下拉菜单与面板的层级提到气泡之上；点开控件时气泡立即收起，已有浮层时干脆不弹
- 全项目已无浏览器原生 `title` 方框；测试新增断言——渲染树里出现 `title` 属性即失败

## 1.10.0

- **修复：预设只能新增、无法更新**。现在「保存预设」按语义工作：
  - 选中某个预设后，输入框里就是它的名字，此时保存 = **覆盖该预设**（加了 / 删了 LoRA 再保存就存回去）
  - 把名字改成别的再保存 = **另存为新预设**
  - 按钮文案跟着变：`保存预设` / `更新「X」` / `保存为新预设`，下面还有一行说明当前语义
- **创作预设一栏合并为单个组合框**：输入框直接显示 / 编辑预设名，右侧箭头展开列表
  - 列表每行右侧的 **×** 删除该预设（原「管理」下拉已移除），「清空」保留为独立按钮
  - 点列表里的一行 = 套用该预设
- **按钮改名**：「中 → 标签」→「**中文 → 标签**」
- **下拉对齐**：预设列表按输入框宽度渲染，左右边缘与输入框一致（此前会缩成窄条、看起来没对齐）
- **下拉选项去掉 ✓**：当前值只用高亮 + 加粗表示，不再额外打勾，避免“已勾选 / 可多选”的误读
- **LoRA 区加列标题**：`LoRA 名称` / `权重` / `应用位置`；第三列文案改为「仅模型 / 模型+CLIP」并补了悬停说明
- 新增 `docs/MAINTENANCE.md`：长期维护手册（dsh 升级必查 5 处、issue SOP、回滚、退出方案）
- 新增 `scripts/release.ps1`：一条命令发版（检查 → 测试 → 升版本 → CHANGELOG → 提交 → tag → push，支持 `-DryRun` / `-NoPush`）
## 1.9.1

`install-comfyui.ps1` 实测后加固：

- **不再依赖 git**：没装 git 时自动下载 zip 解压（`-SourceZip` 支持本地包/直链）
- 新增 `-DryRun`（只打印路径规划）、`-SkipVenv`（venv 装不上时直接装进 base python）、`-SkipDeps`
- venv 失败时给出可操作提示（ensurepip / TEMP 只读 / 安全软件），不再只抛一句"创建失败"
- 坏 zip 给出明确报错（"源码包无法解压…"）而不是 .NET 堆栈
- README 补参数表

## 1.9.0

「下载即用」：

- 新增 `setup.js`：环境就绪检查（ComfyUI 在线 / 模型文件到位）+ **模型下载器**
  - 断点续传（HTTP Range）、`.part` 原子落盘、进度/速度/ETA、可取消
  - 官方源失败自动切 `hf-mirror.com`；可用 `modelSource` / `modelUrl` 覆盖
- 新增路由：`GET /setup`（计划）、`GET /setup?action=progress`（进度）、`POST /setup`（`download` / `cancel`）
- 页面顶部新增「环境未就绪」横幅：展开后能看到 ComfyUI 与模型状态、一键下载（带进度条）、复制 ComfyUI 安装命令
- 新增 `scripts/install-comfyui.ps1`：git + python venv 一键装 ComfyUI（CUDA 轮子/PyPI 镜像可选），生成 `launch-comfy.ps1`
- 配置项新增 `comfyRoot` / `setupRoot` / `modelSource` / `modelUrl`
- 测试新增 `test/setup.test.mjs`（25 项）；CI 增加一步
- 权重不进仓库的原因写进 README：GitHub 单文件 100 MB / Release 2 GB，且 Animagine 采用 FAIPL-1.0-SD

## 1.8.0

开源整理：

- 补 `LICENSE`（MIT）、`NOTICE.md`（`tagdata.js` 的数据来源与授权说明）、`.gitignore`、本 changelog
- 新增 `scripts/build-tagdata.mjs`：`tagdata.js` 改为可重跑生成，换数据源不用改代码
- 测试搬进仓库：`test/translate.test.mjs`（32 项）、`test/ui-smoke.test.mjs`（迷你 React 渲染冒烟），路径全部改成相对路径
- 新增 GitHub Actions：Node 22 / 24 上跑语法检查 + 两套测试
- 去掉个人机器痕迹：`startScript` 默认值从 `D:\anima-studio\launch-dsh.ps1` 改为空（不填就不负责拉起 ComfyUI），错误提示不再指向私有路径
- 清掉死代码：`.as-sel` / `.as-pop-add` / `.as-radio` / `.as-btn.sm.pri` 等无引用样式、`STATUS_TEXT` 常量
- `package.json` 补 `repository` / `homepage` / `bugs` / `keywords` / `scripts`，去掉 `private`

## 1.7.0

- 移除「转换引擎」整块：不再有 `自动 / 词典 / 模型` 选择、模型面板、`/models` 路由、`tagEngine/tagProvider/tagModel` 字段
- 转换固定为「词典优先，切不干净才叫模型」，模型仍用配置里的 `llmProvider / llmModel`
- 「角色自动补外观」从面板搬到创作页，和场景模板 / 画师风格同一行
- `/translate` 请求精简为 `{ text, mode, appearance }`

## 1.6.0

- 场景模板（26 个）、画师风格（106 个）、负面预设（含词库 134 条负面）三块 UI
- 新增 `GET /api/anima-studio/library`（静态数据，进页面拉一次）
- `tagdata.js` 增加 `PRESETS` / `ARTISTS` / `NEGATIVES` 导出

## 1.5.0

- 接入 Prompt Forge v3.0 的标签库：3706 条中文映射、507 个角色、382 条别名
- 角色命中可自动补外观标签（发色/瞳色/服装…）
- 词库清洗：单字键、纯拉丁键、整句描述、`wearing X` 全部剔除；多义按「手写 > 分类标签 > 别名 > 角色名」裁决

## 1.4.0

- 转换引擎面板：可选 / 新增 provider+model 通道（1.7.0 移除）

## 1.3.2

- 转换提示词按生成模式收敛（图生图只补改动、蒙版重绘只描述白区、ControlNet 不补视角/姿势）
- 非文生图模式剥离模型自作主张的质量标签
- 转换失败时：文生图拦住，其余模式按原文继续

## 1.3.1

- 创作页跟随生成模式：模式胶囊、参考图/蒙版/控制图控件、尺寸置灰、按钮文案
- 提交前校验缺参考图 / 缺蒙版 / 缺模型

## 1.3.0

- 中文 → 标签新增模型路线（`translate.js`，走 DSH `ctx.llm`），词典做兜底
- 「中 → 标签」按钮与转换引擎开关

## 1.2.1

- 修复浮层定位：`position: fixed` 在 transform 祖先里的坐标漂移
- 「中 → 标签」空提示词、纯英文、无匹配时给出明确反馈

## 1.2.0

- 「?」提示改为自绘气泡（悬停/聚焦、箭头、贴边翻转、Esc 关闭）

## 1.1.0

- 下拉菜单全部自绘（圆角浮层、选中打勾、危险项标红、上下翻转）
- 提示统一改成右下角 toast（5 秒自动消失）
- 参数草稿自动保存，LoRA 叠层随草稿恢复
- LoRA 列表自动加载 + 缓存 + 刷新按钮

## 1.0.0

- 首版：图像 / 图库两个页面、尺寸与比例预设、采样参数、LoRA 叠加、创作预设、星标/归档/删除
- 四个对话工具：`anima_generate_image` / `anima_image_status` / `anima_image_gallery` / `anima_controlnets`

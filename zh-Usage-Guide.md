# 使用指南

## 启动参数

```bash
# JAR 启动
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar

# Windows EXE 启动
PixivDownload.exe

# 通用参数
--no-gui    # 禁用桌面 GUI，纯命令行运行（适合服务器/Docker/headless）
--intro     # 启动时自动打开浏览器访问产品介绍页
--help, -h  # 打印命令行帮助并退出
```

> [!NOTE]
> 默认会启动桌面 GUI（Swing + FlatLaf），包含「首页」「状态」「配置」「工具」「关于」标签页。服务器场景才建议使用 `--no-gui`。

> [!IMPORTANT]
> **从 v1.10.0 起启动参数会做严格校验。** 遇到无法识别的参数（如拼写错误的 `--foobar`、漏写 `=` 的 `--username`、纯位置参数）不会进入正常启动，而是把出错参数和帮助一并打印到 stderr 后以退出码 64 结束。形如 `--key=value` 的参数仍会作为 Spring 属性覆盖（如 `--server.port=7000`），不受影响。需要查看完整选项时随时可用 `--help`。

### CLI 管理命令（v1.10.0+）

在没有桌面环境、`setup.html` 又只允许本机访问的服务器/Docker 场景下，可通过启动参数完成原本只能在 GUI/网页里做的管理操作。命令执行完成后进程会**直接退出**，不会启动 HTTP 服务；交互式输入时密码默认不回显。

| 命令 | 用途 |
|------|------|
| `--setup` | 首次初始化：管理员用户名 + 密码 + 运行模式（solo/multi）+ HTTP 代理（是否启用 / 主机 / 端口） |
| `--change-password` | 修改管理员密码（需要先输入当前密码） |
| `--reset-password` | 忘记密码时强制重置（不校验当前密码） |

可选 flag（用于自动化脚本，省略时进入交互式提示）：

| flag | 适用命令 | 说明 |
|------|---------|------|
| `--username=<name>` | `--setup` | 管理员用户名 |
| `--password=<pwd>` | `--setup` | 管理员密码（至少 6 位） |
| `--mode=<solo\|multi>` | `--setup` | 运行模式 |
| `--proxy-enabled=<true\|false>` | `--setup` | 是否启用 HTTP 代理；省略时交互式询问 |
| `--proxy-host=<host>` | `--setup` | 代理主机（默认 `127.0.0.1`） |
| `--proxy-port=<port>` | `--setup` | 代理端口（默认 `7890`） |
| `--old-password=<pwd>` | `--change-password` | 当前密码 |
| `--new-password=<pwd>` | `--change-password` / `--reset-password` | 新密码 |

> 代理用于后端的全部对外访问：访问 Pixiv 与下载作品、在线更新、下载内置 FFmpeg、在线 TTS。Docker 等无法连到宿主机代理的环境，可用 `--proxy-enabled=false` 关闭，或 `--proxy-host=host.docker.internal` 指向宿主网关。

示例：

```bash
# 交互式首次初始化（依次询问账号/模式/代理）
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup

# 一键完成首次初始化（密码会出现在 shell 历史/进程列表）
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup \
    --username=admin --password='YourPassword123' --mode=solo \
    --proxy-enabled=true --proxy-host=127.0.0.1 --proxy-port=7890

# 修改密码（交互式）
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --change-password

# 忘记密码 → 强制重置
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --reset-password
```

> [!WARNING]
> CLI 命令需要排他写入 `setup_config.json`，**必须先停止正在运行的 PixivDownloader 实例**。检测到已有运行实例时命令会以退出码 75 终止并提示。

> [!IMPORTANT]
> 无头 / `--no-gui` 模式下，若尚未完成首次初始化，常规启动会被中止并提示用 `--setup`（避免起一个本机外无法访问、也没有任何配置入口的实例）。GUI 模式不受影响——可直接在 GUI「首页」引导内完成初始化。

---

## 首次配置

> [!IMPORTANT]
> 完成配置前无法使用其他功能。

### GUI 模式

GUI 启动后停留在「首页」引导向导，按步骤完成：
1. **服务状态** — 确认后端启动完成（实时呼吸灯指示）
2. **首次配置** — 直接在 GUI 内设置管理员账号，选择 solo/multi 模式
3. **开始下载** — 引导打开浏览器下载页
4. **浏览画廊** — 引导进行画廊操作
5. **完成** — 总结与可选进阶说明（油猴脚本、ffmpeg 等）

### Headless 模式（`--no-gui`）

服务器/Docker 等没有桌面浏览器的环境下，请用 [CLI 管理命令](#cli-管理命令-v1100) 完成首次初始化：

```bash
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup
```

交互式向导会依次询问用户名、密码（输入不回显，至少 6 位）和运行模式。两种模式的区别：

| 模式 | 说明 |
|------|------|
| **自用模式 (Solo)** | 个人使用，需登录，服务端保存状态（Cookie、设置、队列），多设备共享同一状态 |
| **多人模式 (Multi)** | 多人共享服务器，访客无需登录，配置独立存浏览器端，可选启用每用户下载配额与限流 |

完成后再正常启动服务：

```bash
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --no-gui
```

如果本机有桌面环境，仍可保留旧用法：首次以 `--no-gui` 启动时浏览器会自动打开 `http://localhost:6999/setup.html` 完成初始化（仅限本地浏览器）。

> [!TIP]
> 配置保存在 `state/setup_config.json`。重新初始化只需停止服务、删除该文件后再次运行 `--setup` 即可（不影响已下载的作品和数据库）。

---

## 配置代理

后端的全部对外访问都经此 HTTP 代理：访问 Pixiv 与下载作品、在线更新（检查/下载新版本）、下载内置 FFmpeg、在线 TTS（听书的 Edge 神经语音）。首次安装向导（网页 `setup.html`、桌面 GUI 引导、CLI `--setup`）会引导配置代理；之后也可随时修改。

### GUI 方式

GUI →「配置」→「代理」区域，编辑：
- `proxy.enabled`：`true` / `false`
- `proxy.host`：代理地址（默认 `127.0.0.1`）
- `proxy.port`：代理端口（默认 `7890`）

修改后点击保存，代理配置**支持热重载**，保存后立即生效，无需重启服务。

### 配置文件方式

直接编辑 `config.yaml`：

```yaml
proxy.enabled: true
proxy.host: 127.0.0.1
proxy.port: 7890
```

---

## 获取 Cookie（可选，但推荐）

Search 模式、R-18/R-18G 作品下载、自动收藏需要 Pixiv Cookie。

### 步骤

1. 安装 [Cookie-Editor](https://chromewebstore.google.com/detail/cookie-editor/hlkenndednhfkekhgcdicdfddnkalmdm) 浏览器扩展
2. 登录 [Pixiv](https://www.pixiv.net/)
3. 点击 Cookie-Editor 扩展图标 → 右下角 **Export** → 选择 **Netscape** 格式
4. 复制全部内容
5. 在 `pixiv-batch.html` 页面切换格式为 **Netscape**，粘贴并保存

### 一键导入 Cookie（Solo 模式）

如果已安装「体验增强工具箱」油猴脚本：
1. 在 `pixiv-batch.html` 点击「一键导入 Cookie」
2. 自动打开 Pixiv 页面读取 Cookie
3. 自动回传服务器，无需手动复制粘贴

> ⚠️ **此功能需要油猴授予 HttpOnly Cookie 访问权限。** Pixiv 的登录凭证 `PHPSESSID` 是 HttpOnly Cookie，默认情况下油猴脚本读不到它，「一键导入」会失败并提示未检测到 PHPSESSID。
>
> 要让此功能可用，需在 **Tampermonkey → 设置 → 配置模式选择「高级」→ 安全 → 「允许脚本访问 Cookie」设为 `All`**。
>
> **但不建议长期开启此选项**：开启后代表你安装的**其它任意油猴脚本也能随意读取你的登录凭证**，存在账号被盗风险。除非你信任已安装的所有油猴脚本，否则建议**仅在使用「一键导入」时临时设为 `All`，获取成功后立即改回 `除了 HttpOnly`**。**推荐改用上面《步骤》中的第一种方法**（Cookie-Editor 手动导出粘贴）获取 Cookie，安全且一次设置长期有效。

---

## Web 端批量下载

访问 `http://localhost:6999/pixiv-batch.html`。

### 🎨 批量导入单作品

粘贴作品链接，每行一条，格式为 `url | title`：

```
https://www.pixiv.net/artworks/12345678 | 示例标题
https://www.pixiv.net/novel/show.php?id=12345679 | 小说标题
https://www.pixiv.net/artworks/87654321
```

- `title` 可留空，下载前自动获取真实标题
- 支持 `artworks/<id>` 和 `novel/show.php?id=<id>`
- 兼容 OneTab、N-Tab 等标签管理插件的导出格式
- 小说可选择格式：TXT / HTML / EPUB

### 👤 User 模式

输入 Pixiv 用户 ID，批量下载该用户所有作品。

支持切换下载范围：
- 插画 + 漫画 + 动图
- 小说

### 🔍 Search 模式

输入关键词搜索，预览缩略图后选择加入下载队列。

> [!IMPORTANT]
> Search 模式需要配置 Cookie。

### 📚 系列模式

粘贴漫画系列或小说系列链接，批量下载整个系列：
- 支持分页预览
- 当前页入队 / 全部分页补齐入队
- 小说系列支持合订本导出（推荐 EPUB）

---

## 下载监控

访问 `http://localhost:6999/monitor.html`，实时查看：

- **活跃下载**：当前正在下载的任务进度
- **历史记录**：已完成下载的作品列表
- **统计图表**：下载趋势可视化

历史记录的作者列支持：
- 模糊搜索作者名 / 作者 ID
- 按 tag 模糊搜索
- 按 AI 生成筛选
- 勾选式作者筛选
- 点击作者名快速切换过滤
- 按作者 ID 排序

---

## 作品画廊

访问 `http://localhost:6999/pixiv-gallery.html`。

### 搜索与筛选

| 搜索范围 | 说明 |
|----------|------|
| 综合 | 标题 + 作者名 |
| 标题 | 按作品标题搜索 |
| 作者名 | 按作者名称搜索 |
| 作品 ID | 按作品 ID 精确搜索 |
| 作者 ID | 按作者 ID 精确搜索 |
| 简介 | 按作品简介搜索 |
| 标签（模糊） | 标签模糊匹配 |
| 标签（精确） | 标签精确匹配 |

### 排序

按时间、作品 ID、图片数、状态、画师 ID、标签数排序，支持升序/降序。

### 组合筛选

- R-18 / R-18G / AI 生成 / 图片格式 / 收藏夹
- **标签/作者三态筛选**：必须有 / 不能有 / 或者有
- 正向条件取并集，再与排除条件取交集

### 作品详情

点击卡片进入 `pixiv-artwork.html?id=<artworkId>`：
- 查看标题、简介、标签、作者信息
- 相关作品和同作者其他作品
- 多图作品支持「展开全部」和灯箱预览
- 跳转 Pixiv 原站

### 收藏夹

- 新建/重命名/删除收藏夹
- 自定义图标（PNG/JPG/WEBP，最大 1MB）
- 自定义下载目录
- 快速建夹

### 作品赏析

从详情页可进入 `pixiv-showcase.html`，沉浸式浏览作品。

---

## 统计仪表盘

访问 `http://localhost:6999/pixiv-stats.html`（也可从侧边栏「统计」进入）。**仅管理员可访问**（`solo` / `multi` 两种模式下都需登录；访客与邀请访客均不可见）。

基于本地已下载数据做只读可视化：

- **总览卡片**：总作品数 / 总图片数 / 总小说数 / 作者数 / 标签数 / 系列数 / 已归档（移动）数
- **按月下载量**：以作品下载时间按月统计的折线图
- **下载量 Top 作者**：条形榜，点击可直达画廊并按该作者筛选
- **热门标签词云**：按使用量字号缩放，点击可直达画廊并按该标签筛选

支持中英文与暗色模式，侧边栏与画廊一致。

---

## 小说画廊

访问 `http://localhost:6999/pixiv-novel-gallery.html`。

支持搜索、筛选、排序，与作品画廊类似的交互模式。除作品画廊的搜索范围外，额外提供「**正文**」范围：对已下载小说的正文做全文检索（基于本地全文索引），可与年龄分级 / AI / 标签 / 作者 / 系列等筛选叠加。

### 小说阅读

- `pixiv-novel.html?id=<novelId>` — 查看正文、标签、作者
- 上一章/下一章导航
- 系列导航

### 听书（TTS 朗读）

在小说阅读页点击顶部「🎧 听书」按钮，逐段朗读正文，底部弹出播放控制条：

- **播放/暂停、上一段/下一段、停止**；当前朗读段落高亮并自动滚动跟随
- **进度条**：显示整本朗读进度（在线引擎还会显示当前段落的播放进度），点击进度条可跳转到对应段落
- **两种语音引擎可切换**（设置面板内有区别说明）：
  - **浏览器引擎（默认）**：浏览器内置语音，完全离线、即时、免费；音质与可用语言取决于操作系统已安装的语音包
  - **在线引擎（Edge 神经语音）**：微软 Edge 在线语音，音质自然、语言丰富、免费，需联网（经后端配置的代理访问）
- **按小说语言自动选择朗读语音**，也可手动选语音、调语速；引擎/语音/语速选择会被记住
- **进度本地记忆**：朗读进度按小说存在浏览器本地，下次打开同一本小说自动恢复到上次位置（按播放即从该段继续），读到结尾自动清除；最多记忆 100 本
- **音频本地缓存**：在线引擎合成的音频持久化缓存在浏览器本地（IndexedDB），跨刷新/重开浏览器仍可复用，暂停继续、停止重播、来回切段都不再重复请求；最多缓存 100 本

> [!NOTE]
> 通过邀请链接访问的访客也可使用在线引擎，但受 `guest-invite.tts-request-limit-minute` 频率限制（管理员与浏览器引擎不受限）。访客邀请独立于 solo/multi 运行模式，两种模式下都可用。浏览器引擎完全在前端运行，不消耗服务器资源、不联网。

### 系列合订

在小说系列页或下载时可生成 EPUB 合订本：
- 自动按章节排序合并
- EPUB3 规范：多级目录（系列 → 章节）
- 内嵌封面图片
- 携带书籍元数据（简介、标签、来源链接）

---

## GUI 桌面工具

### 状态页

- 实时服务状态监视
- Pixiv 连通性检测（使用当前代理配置从后端访问 Pixiv，显示 HTTP 状态与耗时）
- 管理后端启动/停止
- 页面快捷跳转（批量下载、监控、画廊）
- 开机自启动开关
- FFmpeg 状态与下载
- 在线更新检查与安装

### 配置页

- 可视化管理 `config.yaml`
- 分组展示：代理、多人模式、登录安全、维护、SSL、语言、在线更新
- 标注热重载 / 需重启
- 保留注释和格式

### 工具页

| 工具 | 说明 |
|------|------|
| **图片分类工具** | 独立的图片分类窗口，用于整理已下载图片 |
| **数据库目录有效检查工具** | 检查数据库中记录的文件目录是否仍可访问 |
| **数据库数据回填工具** | 补全因版本更新缺失的数据字段 |

> [!IMPORTANT]
> 数据库目录检查工具和数据回填工具需要独占 SQLite。GUI 会自动托管后端的停止与恢复，无需手动停服务。

---

## 油猴脚本使用

### 页面批量下载器 (Page Scrape)

在 Pixiv 搜索页、关注动态页、排行榜页等页面，自动标记可下载作品：
- 缩略图出现复选框
- 点击勾选加入下载队列
- 已入队作品显示边框标记
- 同时覆盖插画和小说卡片

### User 批量下载器 (User Batch)

在 Pixiv 用户主页，一键批量下载该用户全部作品。

### URL 批量导入单作品下载器 (URL Batch)

在任意 Pixiv 页面打开面板，粘贴作品链接列表批量下载。

### 单作品下载器 (Java 后端版)

在单个作品页面，一键通过后端下载。

### 单作品下载器 (Local Download)

在单个作品页面，浏览器本地下载，无需 Java 后端。

### 体验增强工具箱 (Toolbox)

可逐项开关的功能模块：
- **已下载作品加边框**：在服务器已下载过的作品缩略图上加自定义边框
- **一键获取 Cookie**：一键读取当前 Pixiv Cookie 并保存到服务器

---

## 访客邀请系统

> [!NOTE]
> 访客邀请独立于 solo/multi 运行模式，**两种模式下都可用**。

管理员可创建邀请码，分享画廊给访客。

### 创建邀请

`pixiv-gallery.html` →「邀请访客」按钮 → 设置：
- 过期时间
- 分级控制：SFW / R18 / R18G
- 标签/作者白名单

### 访客访问

访客通过邀请链接 `http://host:port/invite?code=xxx` 访问，仅能浏览白名单范围内的作品。

### 邀请管理

`pixiv-invite-manage.html` — 管理所有邀请码：
- 创建/编辑/暂停/恢复/删除
- 24 小时/7 天/30 天访问统计

---

## 常见操作说明

### 动图下载

Ugoira 动图会自动转换为 WebP 格式。需要 ffmpeg 支持。

### 自定义文件名

在批量下载设置中可自定义文件名模板，支持 11 个变量：

| 变量 | 说明 |
|------|------|
| `{artwork_id}` | 作品 ID |
| `{artwork_title}` | 经过 sanitize 的作品标题 |
| `{author_id}` | 作者 ID |
| `{author_name}` | 经过 sanitize 的作者名 |
| `{timestamp}` | Unix 时间戳（毫秒） |
| `{page}` | 当前页索引（从 0 开始） |
| `{count}` | 总页数 |
| `{ai}` | AI 生成时为 `AI`，否则为空 |
| `{ai+}` | `AI` 或 `Human` |
| `{R18}` | `R18` / `R18G` / 空 |
| `{R18+}` | `SFW` / `R18` / `R18G` |

### 自动收藏

下载时可勾选「自动收藏」，后端使用 Cookie 通过 Pixiv API 自动添加收藏。

### 收藏夹自动归档

下载时可选择收藏夹，下载完成后自动将作品加入指定收藏夹。

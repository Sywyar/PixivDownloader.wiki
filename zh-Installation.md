# 安装指南

## 环境要求

| 依赖 | 最低版本 | 说明 |
|------|----------|------|
| **Java** | 17+ | JAR 包运行必需；Windows 安装包已内置 JRE |
| **操作系统** | Windows / macOS / Linux | 跨平台支持 |
| **Tampermonkey** | 最新版 | 如需使用油猴脚本 |
| **ffmpeg** | 任意 | Ugoira 动图转 WebP 所需（可选） |

---

## 方式一：JAR 包（跨平台）

### 1. 安装 Java 17+

- **Windows**: 从 [Adoptium](https://adoptium.net/) 下载安装
- **macOS**: `brew install openjdk@17`
- **Linux**: `sudo apt install openjdk-17-jdk`（Debian/Ubuntu）或 `sudo dnf install java-17-openjdk`（Fedora）

验证安装：

```bash
java -version
# 应输出类似：openjdk version "17.0.x" ...
```

### 2. 下载 JAR

从 [Releases](https://github.com/Sywyar/PixivDownload/releases) 下载 `PixivDownload-vX.X.X.jar`。

### 3. 启动

```bash
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar
```

> [!IMPORTANT]
> 务必添加 `-Dfile.encoding=UTF-8` 参数，否则在中文 Windows 下可能出现乱码。

### 4. 后台运行（服务器/Docker）

```bash
# 无 GUI 模式（适合 headless 服务器）
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --no-gui

# 使用 nohup 后台运行
nohup java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --no-gui > app.log 2>&1 &
```

> [!IMPORTANT]
> **无头/`--no-gui` 模式下首次启动必须先完成 setup**：服务器上没有 GUI 引导、`setup.html` 又只允许本机访问，因此从 v1.10.0 起，未完成首次初始化时 `--no-gui` 启动会被中止并提示使用 CLI 命令。请先执行：
>
> ```bash
> # 交互式：依次输入用户名、密码、运行模式 (solo|multi)
> java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup
>
> # 或一行非交互（密码会出现在 shell 历史/进程列表，仅用于自动化脚本）
> java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup \
>     --username=admin --password='YourPassword123' --mode=solo
> ```
>
> 后续可用 `--change-password` 修改密码、`--reset-password` 在忘记密码时重置密码。详见 [使用指南 → 启动参数](zh-Usage-Guide)。

---

## 方式二：Windows 安装包（推荐 Windows 用户）

### 1. 下载并运行安装器

从 [Releases](https://github.com/Sywyar/PixivDownload/releases) 下载 `PixivDownload-x.x.x-win-x64-setup.exe`。

### 2. 安装过程

1. 选择安装语言（中文/English）
2. 选择安装目录
3. **可选安装任务**：勾选「下载并安装 FFmpeg」
   - FFmpeg 用于 Ugoira 动图转 WebP
   - 不勾选不影响普通图片下载
   - 安装后也可在 GUI 状态页重新下载

### 3. 维护模式

安装完成后再次运行安装器可进入维护模式，支持：
- **修复** — 重新安装程序文件
- **更改** — 修改安装组件
- **卸载** — 完整卸载程序

### 4. 启动

安装完成后自动启动，也可从开始菜单或桌面快捷方式启动。

> [!NOTE]
> 安装器支持语言选择，并在安装前会检测 `PixivDownload.exe` 是否仍在运行，提示关闭后重试。

---

## 安装油猴脚本（可选）

> [!TIP]
> 推荐优先使用 Web 端 `pixiv-batch.html`，无需安装脚本即可完成批量下载。

### 方式一：通过 Web 管理页一键安装（推荐）

1. 启动 PixivDownload 后端
2. 访问 `http://localhost:6999/pixiv-batch.html`
3. 点击页面顶部 「🧩 油猴脚本」卡片展开
4. 点击对应脚本的「⬇ 安装」按钮

> [!WARNING]
> 通过 Web 端安装时，脚本更新检查会指向当前后端。当后端地址变更时，需要重新安装或手动修改脚本头部的 `@connect`。

### 方式二：从 Release 下载

从 [Releases](https://github.com/Sywyar/PixivDownload/releases) 下载脚本文件，拖入 Tampermonkey 管理面板安装。

Release 附件中的脚本：

| 脚本文件 | 说明 |
|----------|------|
| `Pixiv All-in-One.user.js` | 整合包（推荐），包含页面批量、User 批量、URL 批量导入、单作品下载（Java 后端版）、体验增强工具箱 |
| `Pixiv 单作品图片下载器(Local Download).user.js` | 浏览器本地下载，无需 Java 后端 |

### 完整脚本列表

| 脚本名称 | 功能 | 获取方式 |
|----------|------|----------|
| 页面批量下载器 (Page Scrape) | 从 Pixiv 页面 DOM 抓取作品 | Web 端 / GitHub 代码区 |
| User 批量下载器 (User Batch) | 从用户主页批量下载 | Web 端 / GitHub 代码区 |
| URL 批量导入单作品下载器 (URL Batch) | 批量导入作品 URL | Web 端 / GitHub 代码区 |
| 单作品图片下载器 (Java后端版) | 单作品页通过后端下载 | Web 端 / GitHub 代码区 |
| 单作品图片下载器 (Local Download) | 浏览器本地下载，无需后端 | Release / Web 端 / GitHub 代码区 |
| 体验增强工具箱 (Toolbox) | 已下载作品标记、Cookie 导入等 | Web 端 / GitHub 代码区 |

### 非 localhost 部署的额外配置

<details>
<summary><strong>点击展开</strong></summary>

Tampermonkey 的 `@connect` 白名单默认只允许连接 `localhost`。如果后端部署在其他机器：

1. 打开 Tampermonkey 管理面板 → 找到对应脚本 → 点击编辑
2. 将脚本头部的 `// @connect      YOUR_SERVER_HOST` 替换为实际地址
3. 保存脚本（Ctrl+S）

如果通过 Web 端 `pixiv-batch.html` 安装，`@connect` 会自动替换为当前后端地址。

</details>

---

## 安装 FFmpeg（可选）

FFmpeg 用于 Ugoira 动图转换为 WebP，普通图片下载不需要。

### 自动安装（推荐）

- **Windows 安装包**：安装时勾选「下载并安装 FFmpeg」
- **GUI 工具**：启动后在 GUI「状态」标签页点击「下载 FFmpeg」按钮

### 手动安装

1. 从 [FFmpeg 官网](https://ffmpeg.org/download.html) 下载
2. 将 `ffmpeg.exe` 所在目录添加到系统 `PATH` 环境变量
3. 验证：`ffmpeg -version`

---

## 目录结构

首次启动后，程序会在工作目录生成以下文件：

```
工作目录/
├── config.yaml              # 运行时配置文件
├── config/                  # 备用配置目录
├── pixiv-download/          # 下载文件存储目录（默认）
│   ├── pixiv_download.db    # SQLite 数据库
│   ├── artwork-{id}/        # 作品目录
│   ├── novel-{id}/          # 小说目录
│   └── ...
├── data/                    # 数据库文件
├── log/                     # 运行日志
├── state/                   # 运行状态（setup_config.json 等）
├── build/                   # 构建产物（仅开发模式）
├── collection_icons/        # 用户自定义收藏夹图标
└── tools/ffmpeg/            # 内置 FFmpeg（安装包版本）
```

---

## 验证安装

启动后在浏览器访问：

- `http://localhost:6999/` — 自动跳转到下载页
- `http://localhost:6999/setup.html` — 首次配置向导（如已完成则重定向）
- `http://localhost:6999/intro.html` — 产品介绍页
- `http://localhost:6999/pixiv-batch.html` — 批量下载页
- `http://localhost:6999/monitor.html` — 下载监控页
- `http://localhost:6999/pixiv-gallery.html` — 作品画廊

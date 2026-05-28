# PixivDownloader Wiki

PixivDownloader 是一款**本地 Pixiv 作品批量下载工具**，基于 Spring Boot 3.5.7 / Java 17 构建，支持桌面 GUI（Swing +
FlatLaf）、Web 界面和 Tampermonkey 油猴脚本三种交互方式。

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://github.com/Sywyar/PixivDownloader/blob/master/LICENSE)

> [!NOTE]
> 本文档中提及的「作品」范围包括插画、漫画、动图（Ugoira）和小说。

---

## 核心功能

| 功能                 | 说明                                             |
|--------------------|------------------------------------------------|
| 🎨 **批量导入单作品**     | 粘贴作品 URL 或仅数字 ID 列表批量下载，支持 `artwork:` / `novel:` 区段头切换类型，兼容 OneTab/N-Tab 导出格式 |
| 👤 **User 模式**     | 输入 Pixiv 用户 ID 或画师主页链接，批量下载该用户全部作品              |
| 🔍 **Search 模式**   | 内置搜索代理，关键词搜索并预览缩略图后加入下载队列                      |
| 📚 **系列下载**        | 粘贴系列链接或系列中作品链接，批量下载整个漫画/小说系列                   |
| ⏰ **计划任务**         | 管理员可设定后台按固定周期或 Cron 自动发现并下载新作品（画师/搜索/系列，插画与小说） |
| 📖 **小说下载**        | 支持小说 TXT/HTML/EPUB 下载，含系列合订（EPUB 多级目录）         |
| 🎬 **动图转换**        | Ugoira 动图自动通过 ffmpeg 转为 WebP                   |
| 🖼️ **作品画廊**       | 强大的本地画廊，支持搜索、筛选、排序、收藏夹管理                       |
| 🧩 **油猴脚本**        | 6 个专用脚本 + All-in-One 整合包，在 Pixiv 网页上直接操作       |
| 🌐 **多语言/暗色模式**    | 中英双语，所有 Web 页面和 GUI 均支持暗色模式                    |
| 👥 **多人模式**        | 支持多用户共享服务器，配额与限流控制                             |
| 🔗 **访客邀请**        | 邀请码分享画廊，支持分级/标签/作者白名单控制                        |
| 📦 **Windows 安装包** | 提供 EXE 安装器，含维护模式（修复/更改/卸载）                     |
| 🔄 **在线更新**        | GUI 内检查并下载新版本安装包                               |

---

## 快速开始

### 第一步：下载

从 [Releases](https://github.com/Sywyar/PixivDownloader/releases) 下载最新版本：

| 类型                                  | 说明                             |
|-------------------------------------|--------------------------------|
| `PixivDownload-vX.X.X.jar`          | 通用 JAR，需 **Java 17+**          |
| `PixivDownload-*-win-x64-setup.exe` | Windows 安装包，含维护模式和可选 FFmpeg 安装 |

### 第二步：启动

```bash
# JAR 启动
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar

# Windows EXE 启动
PixivDownload.exe

# 可选参数
--no-gui    # 禁用 GUI，纯命令行运行（适合服务器/Docker）
--intro     # 启动时打开产品介绍页
--help, -h  # 打印命令行帮助并退出
```

> [!NOTE]
> 自 v1.10.0 起启动参数会做严格校验：拼写错误或未知 flag 会被拒绝并打印帮助表后退出，不会进入正常启动。`--key=value`
> 形式参数仍作为 Spring 属性覆盖透传。

### 第三步：首次配置

根据运行方式不同，首次配置入口也不同：

- **桌面 GUI 模式**：在 GUI「首页」引导内直接填写管理员账号与使用模式。
- **桌面但用 `--no-gui` 启动**：浏览器会自动打开 `setup.html` 完成初始化（仅限本机访问）。
- **无头服务器 / Docker**：用 [CLI 命令](zh-Usage-Guide#cli-管理命令-v1100) `--setup` 在终端中完成初始化；未完成时
  `--no-gui` 启动会被拒绝。

```bash
# 服务器/Docker 场景：交互式首次初始化
java -Dfile.encoding=UTF-8 -jar PixivDownload-vX.X.X.jar --setup
```

三种方式都会在填写账号与模式后引导配置 HTTP 代理（是否启用、主机、端口）——代理用于后端的全部对外访问（Pixiv、在线更新、下载
FFmpeg、在线 TTS）。

无论哪种方式都要填写管理员账号并选择使用模式：

| 模式               | 适用场景                   |
|------------------|------------------------|
| **自用模式** (Solo)  | 个人使用，多设备共享状态，需登录       |
| **多人模式** (Multi) | 多人共享服务器，访客无需登录，配额与限流管理 |

### 第四步：开始下载

访问 `http://localhost:6999/pixiv-batch.html` 即可开始批量下载。

---

## 目录

- [安装指南](zh-Installation) — 详细安装步骤与环境要求
- [使用指南](zh-Usage-Guide) — 全部功能的详细操作说明
- [配置参考](zh-Configuration) — `config.yaml` 完整配置项说明
- [开发指南](zh-Development) — 本地构建、打包、贡献流程
- [常见问题](zh-FAQ) — 常见问题与解决方案

---

## 项目信息

| 项目          | 详情                                                                           |
|-------------|------------------------------------------------------------------------------|
| **作者**      | [Sywyar](https://github.com/Sywyar)                                          |
| **许可证**     | [GNU AGPL v3](https://github.com/Sywyar/PixivDownloader/blob/master/LICENSE) |
| **语言**      | 中文 / English                                                                 |
| **Java 版本** | 17                                                                           |
| **框架**      | Spring Boot 3.5.7                                                            |
| **数据库**     | SQLite (WAL 模式)                                                              |
| **默认端口**    | 6999                                                                         |
| **最新版本**    | v1.9.0                                                                       |

## 免责声明

- 本项目仅供个人学习和研究使用，请勿用于任何商业用途。
- 使用本工具下载的内容版权归原作者所有，请尊重创作者权益。
- 本工具通过用户自行提供的 Cookie 访问 Pixiv，使用者需自行承担账号风险。
- 本项目与 Pixiv 官方无任何关联。
- 请合理设置下载间隔，避免对 Pixiv 服务器造成过大压力。

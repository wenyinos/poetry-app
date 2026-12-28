# 诗鲸 · 离线重写版（Android 客户端）

![诗鲸](docs/assets/poster-wide.png)

原「诗鲸」App 已停止维护、源码不可得（来龙去脉见 [背景说明](docs/background.md)）。
本工程用其开源诗词数据库与从原 APK 恢复的配色、图标、微件参数重写为**原生 Kotlin 应用**，
支持纯离线阅读。

**在线主页** <https://wenyinos.github.io/poetry-app> ·
**下载最新版** <https://github.com/wenyinos/poetry-app/releases/latest> ·
**许可** GPL-3.0

## 技术参数

| 项目 | 取值 |
|---|---|
| 语言 / 界面 | Kotlin + XML 布局（ViewBinding） |
| minSdk | **28（Android 9）** |
| targetSdk / compileSdk | **36（Android 16）** |
| 架构 | 纯 Kotlin 无 native 库，**天然支持 64 位**（arm64-v8a、armeabi-v7a、x86_64） |
| 依赖 | 仅 AndroidX + Material 3，无第三方 SDK |
| 构建 | Gradle 8.14.5 + AGP 8.13.2 + Kotlin 2.2.20 + JDK 21 |

## 构建（全程在 GitHub Actions，本地无需 Android 工具链）

1. 把本目录作为仓库根推送到 GitHub：
   ```bash
   cd poetry-app
   git init && git add -A && git commit -m "init"
   git remote add origin git@github.com:<你的账号>/<仓库名>.git
   git push -u origin main
   ```
2. 推送后 Actions 自动运行 `.github/workflows/build.yml`。
3. 在仓库 **Actions → 最新一次运行 → Artifacts** 下载 `shijing-release-apk`。

也可以在 Actions 页面手动触发 `workflow_dispatch`，并填入数据源地址（见下节）。

构建产物：`app/build/outputs/apk/release/app-release.apk`。

> **首次安装必须先卸载官方原版诗鲸。** 本工程的签名与官方（`CN=javayhu`）不同，
> Android 不允许签名不一致的同包名应用互相覆盖 —— 官方私钥不可得，无法绕过。
> 当前版本为 `versionCode 98 / versionName 4.1.3`，高于官方的 `91 / 4.0.1`。
>
> **从 v4.0.3 起，后续版本可直接覆盖升级**：CI 使用固定的发布密钥签名，
> 不再依赖每次构建都会重新生成的 debug 密钥。

### 发布签名

CI 从以下 Secrets 读取密钥；缺失时回退 debug 签名（那样每次构建的签名都不同，
升级必须卸载重装）：

| Secret | 说明 |
| --- | --- |
| `KEYSTORE_BASE64` | 密钥库文件的 base64 内容 |
| `KEYSTORE_PASSWORD` | 密钥库密码 |
| `KEY_ALIAS` | 密钥别名 |
| `KEY_PASSWORD` | 密钥密码 |

密钥库文件与密码**不在仓库内**，由维护者离线保管。**丢失后将无法再发布可覆盖
升级的新版本**，请务必备份。

## 数据源配置

`assets/local/` 内置 2.6 MB 数据，覆盖：

- 全部 **72,417 首**诗词的索引（列表、搜索离线可用）
- **热门 Top 5000** 首的完整正文（离线可读）
- **5,764 条**名句、3,154 位诗人索引
- 桌面小组件内容取自内置数据，**断网也能显示**

其余冷门诗词的正文（含译文、赏析、创作背景）放在本仓库的 `data/` 目录下，
共 34.4 MB，经 **jsDelivr** 分发按需拉取：

```
https://cdn.jsdelivr.net/gh/wenyinos/poetry-app@main/data
```

该地址已写入 `gradle.properties` 的 `poetry.dataBaseUrl`，构建时自动带上，
**无需额外配置**。分片按 `poetryId` 区间切分，客户端用 `id / 1000` 直接定位，
一次下载（单片约 0.4 MB）覆盖 1000 首，之后永久缓存。

需要换托管地址时（例如迁到 Cloudflare R2 或国内 OSS），二选一：

```bash
# 方式一：改 gradle.properties
poetry.dataBaseUrl=https://your-cdn.example.com/data

# 方式二：命令行 / workflow_dispatch 输入（临时覆盖，不落盘）
./gradlew assembleRelease -Ppoetry.dataBaseUrl=https://your-cdn.example.com/data
```

留空则只使用内置数据，冷门诗词会提示「尚未包含在内置数据中」。

### jsDelivr 说明

**jsDelivr 不需要任何凭证** —— 无需注册、无需 API key、无需 token。
它只要求仓库是 **public**（本仓库已满足），之后直接代理仓库内的文件。

| 事项 | 说明 |
|---|---|
| URL 格式 | `https://cdn.jsdelivr.net/gh/<用户>/<仓库>@<版本>/<路径>` |
| 版本标识 | `@main` 分支（缓存 12 小时）；`@v1.0` 标签或 commit 哈希（永久缓存） |
| 单文件上限 | 20 MB（本项目最大分片约 1 MB） |
| 强制刷新缓存 | 请求 `https://purge.jsdelivr.net/gh/wenyinos/poetry-app@main/data/<路径>` |

诗词数据是静态的、基本不会变动，因此 `@main` 的 12 小时缓存不构成问题。

## 当前实现范围

**阅读**
- 首页：随机名句卡片（点击换句）+ 热门诗词列表
- 诗词详情：正文 + 译文 / 赏析 / 创作背景 + 标签；作者名可点击进入诗人页
- 搜索：沿用原版三档模式（诗名 / 作者 / 诗文）
- 筛选：按朝代与标签（chip 单选，横滑）
- 推荐：从热度前 2000 首随机取样，可「换一批」
- 专题：由内置数据自动生成（热门榜单 / 朝代 / 主题标签）

**组织**
- 诗人：列表（按热度、可搜索）+ 详情（简介与生平 + 作品列表）
- 名句精选：5,764 条全部内置，点击跳到出处诗词

**个人**
- 收藏：本地存储 + WebDAV 双向同步，多设备共享且不需要账号
- 分享：Canvas 渲染竖版分享图，可存相册或经 FileProvider 分享给其它应用

**桌面**
- 5 款小组件：默认 / 多行 / 定制 / 整点 / 每日
- 定制款带实时预览的配置页：无色 / 浅蓝 / 深色 / 米黄四套**半透明**配色 + 4 档字号
- 半透明底上叠磨砂柔光与高光描边，桌面壁纸透出底色；文字带柔光阴影，深浅壁纸上都清晰
- 均支持锁屏显示与自由缩放

**其他**
- 应用设置（收藏、WebDAV、微件说明、清理已下载内容、关于）、关于页、启动页

### 与原版的差异

| 原版功能 | 本项目的处理 |
|---|---|
| 打赏、反馈 | 不做 —— 需要收款账号与后端，本项目为无后端设计 |
| 登录 / 账号 | 不做 —— 原版依赖已失效的 LeanCloud；收藏改用 WebDAV |
| 「形式」筛选（诗 / 词 / 曲 / 文言文） | 未做 —— 开源数据里没有该字段，无法可靠还原 |
| 「每日诗词」专题 | 未做 —— 其索引存的是 LeanCloud objectId，诗词表无该字段且服务端已下线 |
| 首页下拉进搜索 / 上拉进推荐 | 改为工具栏入口 —— 原版靠 SmartRefreshLayout 手势，避免为此引入依赖 |
| 动态对齐（定制微件） | 未做 —— RemoteViews 在 targetSdk 31+ 只允许 @RemotableViewMethod 方法 |
| 微信 / QQ / 微博定向分享 | 改为系统分享面板 —— 避免引入各家 SDK |

## 收藏与 WebDAV 同步

原版的账号体系（LeanCloud 登录）随作者注销已失效，其真正作用是会员付费与
小程序跨端同步，对本项目无意义，因此**不设账号体系**。收藏改为
「本地优先 + WebDAV 同步」：

- 收藏写入本机 `filesDir/favorites.json`，断网可正常增删查看
- 配置一个 WebDAV 网盘后即可多设备同步
- 数据只存在用户自己的网盘，不经过任何第三方服务器

**同步策略是合并而非覆盖**：两台设备各自新增的收藏都会保留，同一首诗保留较早的
收藏时间。代价是在一台设备取消收藏后，另一台同步时可能让它"复活" —— 收藏属于
低价值易重建的数据，少丢数据的收益大于删除不同步的代价。确需单向覆盖时，
设置页提供「用本机覆盖云端」与「用云端覆盖本机」。

坚果云配置示例：

| 字段 | 值 |
|---|---|
| 服务器地址 | `https://dav.jianguoyun.com/dav/诗鲸` |
| 用户名 | 坚果云登录邮箱 |
| 密码 | **应用密码**（坚果云「安全选项」中生成，不是登录密码） |

> 目录需先在网盘中创建。客户端会在 PUT 遇到 409 时尝试自动 MKCOL 创建一次目录，
> 但部分服务端要求父目录已存在。

实现为零依赖：WebDAV 只用到 MKCOL / GET / PUT 三个动作，直接基于
`HttpURLConnection` 完成，未引入第三方 WebDAV 库。

## 工程结构

```
app/src/main/
├── assets/local/                    内置数据（纯文本 JSONL，交由 APK 自行压缩）
├── java/me/javayhu/poetry/
│   ├── PoetryApp.kt                 Application，提供全局 Context
│   ├── data/
│   │   ├── Models.kt                数据模型
│   │   ├── LocalDataSource.kt       内置数据读取（逐行解析，常驻内存）
│   │   ├── RemoteDataSource.kt      云端分片下载与缓存（诗词 + 诗人）
│   │   ├── PoemRepository.kt        取诗入口（本地 → 云端 → 索引兜底）
│   │   ├── PoetRepository.kt        诗人列表、作品数聚合与详情
│   │   ├── DiscoveryRepository.kt   搜索 / 筛选 / 推荐
│   │   ├── TopicRepository.kt       专题（热门 / 朝代 / 标签）
│   │   ├── FavoriteStore.kt         收藏的本地持久化
│   │   ├── WebDavClient.kt          WebDAV 客户端（零依赖）
│   │   └── FavoriteRepository.kt    收藏入口 + 同步策略
│   ├── ui/
│   │   ├── splash/                  启动页
│   │   ├── home/                    首页与诗词列表适配器
│   │   ├── poetry/                  诗词详情（收藏 + 分享入口）
│   │   ├── poet/                    诗人列表与详情
│   │   ├── search/                  搜索（三档模式）
│   │   ├── explore/                 朝代 / 标签筛选
│   │   ├── recommend/               随机推荐
│   │   ├── topic/                   专题列表与详情
│   │   ├── mingju/                  名句精选
│   │   ├── favorite/                收藏列表
│   │   ├── share/                   分享图生成与分享
│   │   ├── setting/                 设置、WebDAV 配置
│   │   └── about/                   关于
│   ├── widget/                      5 款桌面微件（基类 + 配置 + 渲染）
│   └── util/PoemImageRenderer.kt    Canvas 渲染竖版分享图
└── res/                             布局、配色（原版鲸鱼蓝色阶）、图标、文案
```

## 开源许可

本项目以 **GNU General Public License v3.0** 发布，全文见 [LICENSE](LICENSE)。

之所以采用 GPL-3.0：诗词数据来自 [libpoetry/poetry-1](https://github.com/libpoetry/poetry-1)
（原 `javayhu/poetry` 的 fork），该数据以 GPL-3.0 授权，其派生作品需以相同许可分发。

- 您可以自由使用、修改、分发本项目，但分发时**须提供完整源码并保留同一许可**
- 原「诗鲸」App 的名称与图标版权归原作者所有，**不在本许可覆盖范围内**；
  若要公开发布请改名换标
- 官方 APK 及其反编译产物请勿公开分发

```
Copyright (C) 2026  wenyinos

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.
```

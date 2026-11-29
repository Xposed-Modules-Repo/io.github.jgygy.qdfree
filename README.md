<div align="center">

# qdFree

**起点读书阅读增强 · LSPosed 模块**

多书源正文兜底 · 阅读页设置面板 · 购买栏净化 · 本地进度记录

`io.github.jgygy.qdfree` · libxposed API 102 · Android 8.0+

项目地址 <https://github.com/Xposed-Modules-Repo/io.github.jgygy.qdfree> · 作者 **鲁迅** · 反馈 **QQ 群 567378115**

</div>

---

## 演示

![功能演示](demo.gif)

---

## 简介

qdFree 是一个面向 **起点读书**（`com.qidian.QDReader`）的 LSPosed 模块，把「本地书源」这套思路搬进 Android 客户端：

- 章节正文缺失 / 不完整 / 被拦截时，自动按 **书名 + 章节名** 去配置好的书源站抓取同章节文本，回填到阅读器
- 在起点自己的设置页里注入一张「本地书源设置」卡片，参数全部在 App 内调整，不用来回切应用
- 阅读页底部购买栏、段落插入块可以关掉，界面更干净
- 本地记录每本书读到哪一章，模块首页直接看

正文来自**公开的第三方书源站**，模块本身不携带任何书籍内容，也不内置任何账号凭据。

---

## 起点版本

仅在 起点读书7.9.482 版本 测试正常 如果其他版本无效 请向作者反馈  **1.6 起无需搭配其他模块**（原生兼容层已内置；1.5 及以下版本需搭配 QDReaderHook 模块使用）

---

## 功能

| 功能 | 说明 |
|---|---|
| 多书源正文兜底 | 内置 7 个站点，按顺序尝试，命中即回填；支持自定义书源 JSON |
| 最短正文阈值 | 低于阈值视为「没抓到」（挡掉「本章未购买」这类提示页） |
| 并发抓取 | 默认 6 线程，可调；单章通常 1–2 秒命中 |
| 设置面板 | 注入起点 `设置 → 通用设置` 底部，也在模块首页可开 |
| 购买栏净化 | 阅读页底部购买条可隐藏 |
| 阅读页净化 | 隐藏段落广告 / 月票插入块 |
| 阅读进度 | 本地记录书名 + 章节名，模块首页展示 |
| AI 续写（可选） | OpenAI 兼容 `/v1/chat/completions`，自己填 endpoint / key / model |
| 检查更新 | 模块首页一键读取 GitHub Release，比对 versionCode，有新版本可直接跳下载页 |
| 详细日志 | logcat 过滤 `qdFree`，每站命中字数都打印 |

---

## 安装

1. 手机已装 **LSPosed**（本项目在 LSPosed 2.2.1-it / API 102 上实测）
2. 安装本模块 APK
3. LSPosed 管理器 → 「模块」→ 启用 **qdFree**
4. 在作用域里勾选 **起点读书**（`com.qidian.QDReader`）
5. 强停起点后重新打开

> 升级模块时请**先卸载再安装**，`install -r` 有时不会让 LSPosed 重新扫描模块声明，会一直认不出新结构。

### 关于 Zygisk Next

起点 7.9.482 带 360 加固（`libjiagu_vip.so`），会扫描 `/proc/self/maps`，把「可执行但没有名字的匿名段」
当成注入痕迹直接 `exit_self` 自杀，表现为**卡在开屏「看神作 上起点」白屏**。

**1.6 起已内置兼容层自动处理，Zygisk Next 的「匿名内存」和「ZN 链接器」保持开启也能正常进。**
如果你用的是更早的版本，或者想让其他模块也稳定，请在 Zygisk Next 设置里关闭：

- 「匿名内存」→ 改为默认（`zygiskd memory-type default`）
- 「ZN 链接器」→ 改为系统（`zygiskd linker system`）

### 验证是否生效

```bash
adb logcat -s qdFree
```

正常应看到：

```
[qdFree] package ready: com.qidian.QDReader
[qdFree] install begin, safeMode=false
[qdFree] all hooks installed
```

---

## 设置页在哪

两个入口，打开的是同一个面板：

1. **起点 App 内**：`设置 → 通用设置` 页面最下方，卡片「本地书源设置」，副标题是当前配置摘要
2. **模块自己的 App**：桌面图标 → 首页「打开设置面板」

面板里可以调：总开关、正文兜底、最短长度、并发线程、书源 JSON（含「测一下 / 填模板 / 测连通」）、购买栏与阅读页净化、进度记录、AI 续写、详细日志、安全模式。

配置存在模块侧 `SharedPreferences("qd_local" / "config")`，通过 libxposed 的 remote preferences 同步到起点进程。

---

## 检查更新

模块首页「快捷操作」卡片底部有 **检查更新** 按钮，逻辑是：

1. 请求 `https://api.github.com/repos/Xposed-Modules-Repo/io.github.jgygy.qdfree/releases?per_page=10`
2. 跳过 `draft` / `prerelease`，取最新一条正式 Release
3. 从 tag 解析版本号（tag 规范是 `VersionCode-VersionName`，例如 `5-1.4` → code 5、name 1.4）
4. 与本地 `versionCode` 比对，更大就弹窗；弹窗里「去下载」直连 APK 资产，「发布页」打开 Release 页面
5. 进入首页时还会静默查一次，有新版本会把状态文字染成橙色提示

GitHub 接口对未登录请求限 **60 次/小时/IP**，正常使用不会碰到；被限流时状态区会显示 `GitHub: API rate limit exceeded`。

---

## 书源配置

留空使用内置 7 站；填了就用你的。字段说明：

```jsonc
{
  "name": "站点显示名",
  "base": "http://example.com",
  "search": "/search?key={key}",        // {key} = URL 编码后的书名
  "searchMethod": "GET",                // 或 POST
  "searchBody": "s={key}",              // POST body
  "searchItem": "td.even a",            // 搜索结果里的书籍链接选择器
  "searchRedirect": false,              // true = 搜索直接 302 到书籍页
  "idSplit": ["/book/", "/"],           // 从 bookUrl 抽 bookId
  "tocUrl": "{bookUrl}",                // 目录页，可用 {base} {bookId}
  "tocItem": "dl dd a",                 // 目录里的章节链接
  "dedupe": false,
  "content": "#content",                // 正文容器
  "strip": ["#content_tip"],            // 正文里要删掉的节点
  "next": ".prenext span a",            // 分页下一页
  "nextText": "下一页",
  "maxPage": 1,
  "charset": "utf-8"
}
```

选择器支持子集：`tag`、`#id`、`.class`（可叠加）、`[attr]`、`[attr="v"]`、`[attr^="v"]`、`[attr$="v"]`、`[attr*="v"]`、`:first-child`、`:last-child`、`:nth-child(n)`、逗号分组、空格后代链。

内置 7 站：

| 顺序 | 站点 | 域名 | 说明 |
|---|---|---|---|
| 1 | 笔趣阁 | `https://www.biquge365.net` | 一章两页拼在同一容器里，一次请求拿全文 |
| 2 | 香书小说 | `http://www.ibiqugu.net` | 目录常上千章，正文较长 |
| 3 | 速读谷 | `https://www.sudugu.cc` | 结果少，特定书才有 |
| 4 | 就爱文学 | `http://www.92xs.info` | 稳定，正文约 2000 字/章 |
| 5 | 第八中文网 | `https://www.d8zw.com` | 长书目录分页，按需回补 |
| 6 | xbiquge | `https://www.xbiquge.info` | 与第八中文网同款模板，可用规则相同 |
| 7 | 笔趣阁info | `https://www.bqg.info` | 章节最全；偶发读超时，靠多源兜底 |

书源站会换域名、改模板、加风控。抓不到时用面板里的「测连通」看是哪一步断了，然后改 JSON 即可，不用重装模块。

---

## 原理

```
LSPosed → Entry.onPackageReady(pkg, classLoader)
        → 装 hook：Application / 章节加载器 / 正文对象 / 书名上下文 / 设置页入口
        → 加载章节时正文为空或过短 → 查缓存 → 未命中则联网抓书源 → 回填 + 落盘缓存
```

- 正文抓取只在**后台线程**执行，主线程加载时直接跳过（避免 ANR）
- 抓取结果按 `bookId + chapterId` 落盘，同一章不重复联网
- 缓存位置：起点私有目录 `files/qdlocal/chapters.tsv`，卸载起点会一起清掉

模块自绘 UI（无 material 依赖），配色统一走 `Ui.java` 常量，浅色主题。

---

## 常见问题

**模块列表里看不到 / 打开不起作用**
检查 LSPosed 作用域是否勾了起点读书，然后强停起点重开。升级模块后建议卸载重装。

**日志里 `method absent xxx`**
起点版本变了，目标方法名/类名改了。等模块适配，或用「安全模式」先只保留正文替换。

**某本书一直抓不到**
书名被改过（比如加了前缀、换了卷名）、或者这本书是平台独家。换一本同名书多的试试，或者换书源。

**抓到的是短文本 / 提示页**
调高「最短正文长度」（比如 200 → 400），低于阈值的会继续试下一站。

**耗电 / 流量**
默认只在你打开章节且正文缺失时才联网，正常追更一天几 MB。嫌多可以把并发线程降到 3。

---

## 更新记录

### 1.6（versionCode 7）
- **修复起点 7.9.482 在 Zygisk Next 环境下的闪退 / 卡开屏白屏**
- 模块新增原生兼容层 `libqdfree_compat.so`（`META-INF/xposed/native_init.list` 声明），在 `onPackageLoaded`
  最早时机加载，用 `prctl(PR_SET_VMA, PR_SET_VMA_ANON_NAME, ...)` 给「可执行但无 pathname」的匿名段补名字
  （`[anon:qdView]`），从源头消除加固壳 `libjiagu_vip.so` 的注入判定
- 兼容层直接走 raw syscall 读 `/proc/self/maps`，不依赖 libc hook；启动阶段多轮清扫，覆盖后出现的段
- **Zygisk Next 的「匿名内存」和「ZN 链接器」两个开关现在可以保持打开**，不必再为兼容去关闭
- 1.5 的全部内容（并发搜索、并发抓取、阅读页弹窗修复）同样包含

### 1.5（versionCode 6）
- 内置书源从 4 站扩到 **7 站**：新增第八中文网、xbiquge、笔趣阁info
- 引擎能力补齐：中文数字章号（`第一百章`）、`[分类]` 书名前缀、页内分页后缀识别、长书目录按需回补
- 模块首页「关于」卡片新增 **作者 / 反馈**，点反馈直接拉起 QQ 的群资料页，跳不过去就复制群号
- 项目地址指向本仓库

### 1.4（versionCode 5）
- 新增 **检查更新**：模块首页读取 `Xposed-Modules-Repo/io.github.jgygy.qdfree` 的 Release，
  按 tag 前缀 `VersionCode-VersionName` 解析版本号并与本地比对
- 进入首页时静默检查一次，有新版本把状态文字染色提示
- 点「检查更新」弹窗可跳 APK 直链或发布页；已是最新版本时只轻提示

### 1.3（versionCode 4）
- 包名统一为 `io.github.jgygy.qdfree`
- 全新浅色 UI，模块首页改为卡片式（运行状态 / 快捷操作 / 使用步骤 / 关于）
- 设置面板重写，自绘开关，支持内嵌书源 JSON 编辑与连通性测试
- 正文缓存增加磁盘层，重启不清空
- 修复部分机型阅读页白屏

### 1.2
- 支持自定义书源 JSON
- 增加购买栏隐藏、阅读页净化

### 1.1
- 加入 AI 续写（OpenAI 兼容接口）

### 1.0
- 首个版本：内置书源正文兜底

---

## 反馈

- 作者：**鲁迅**
- 反馈 / 交流：**QQ 群 567378115**（[点这里加群](https://qm.qq.com/q/Bses22iKuQ)）
- 项目地址：<https://github.com/Xposed-Modules-Repo/io.github.jgygy.qdfree>
- 问题反馈也可以直接开 [Issue](https://github.com/Xposed-Modules-Repo/io.github.jgygy.qdfree/issues)

提问题时请带上：起点版本号、模块版本号、`adb logcat -s qdFree` 的抓取日志（哪一站、命中多少字）。

---

## 说明
- 本项目仅供**个人学习与技术研究**使用，不得用于商业用途
- 正文内容版权归原作者与各平台所有，模块不存储、不分发任何书籍内容
- 使用第三方书源站抓取可能违反该站点的服务条款，请自行判断
- 因使用本模块产生的任何后果由使用者自行承担

如果这个模块对你有用，欢迎 Star。

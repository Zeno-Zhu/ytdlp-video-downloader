# video-download — 全平台视频下载

一条链接，存成本地 MP4。视频号、抖音、快手、小红书、B站、YouTube、TikTok、X 共用一个入口，
自动按平台换引擎，输出同一份 JSON。

```
抖音 / 小红书 / B站 / YouTube …  →  ytdlp    （yt-dlp 内核，上千站点）
快手                             →  sniff    （浏览器嗅探媒体流兜底）
视频号                           →  sph      （yt-dlp 无 extractor，走浏览器链路）
```

## 安装

解压后把 `video-download/` 整个目录放进技能目录，脚本无需构建、无需 `npm install`：

| 作用域 | 路径 |
|---|---|
| 用户级（所有项目可用） | `%USERPROFILE%\.workbuddy\skills\video-download\` |
| 项目级（只对该项目生效） | `<项目>\.workbuddy\skills\video-download\` |

放好后重载技能列表，`/video-download` 可见，或直接说「把这个视频下载下来」。

## 依赖

| 项 | 要求 | 谁需要 |
|---|---|---|
| Python | 3.9+ | 全部（入口与 ytdlp 内核） |
| yt-dlp | 任意较新版本 | ytdlp 引擎：`pip install -U yt-dlp` |
| ffprobe | 随 ffmpeg | 全部（校验） |
| ffmpeg | 任意较新版本 | 转码 / HLS 流 |
| Node.js | 20+ | `sph` / `sniff` 引擎 |
| Chrome 或 Edge | 任意 | `sph` / `sniff` 引擎 |

装完先自检：

```bash
python scripts/doctor.py
```

## 上手

```bash
python scripts/doctor.py                                  # 1. 环境自检
python scripts/dl.py "<链接或分享文案>" --dir "<目录>"      # 2. 下载（默认 720p MP4）
python scripts/dl.py "<链接>" --info                       # 只看元数据，不下载
python scripts/dl.py --login douyin.com                    # 需要登录的站点：打开窗口登录一次
```

抖音、小红书的部分内容要登录态。新版 Chrome 的 Cookie 是 App-Bound 加密的，
`--cookies-from-browser` 会报 `Failed to decrypt with DPAPI`——用 `--login` 绕开：
它在自己的浏览器里登录一次，通过 CDP 导出 Netscape Cookie 到 `%LOCALAPPDATA%\video-download\cookies\`，
之后内核按站点自动匹配，不用重复登录。

产物：`<目录>/<标题> [<ID>].<ext>`，stdout 一个 JSON（`ok` / `file_path` / `resolution` / `size_mb` / `engine`）。

## 验收记录

以下为交付前实际执行并留档的结果，不是设计意图：

1. **环境自检**：`python scripts/doctor.py` → 七项全过（Python 3.13、yt-dlp 2026.08.19、Node v22.22.2、ffmpeg 8.0.1、ffprobe、Chrome、数据目录可写），`blocking_failures` 为空。
2. **ytdlp 引擎端到端**：B站 `BV1GJ411x7h7` 下载 `--quality 480` → `ok=true`，25.1 MB / 852x480，ffprobe 可读，退出码 0。
3. **sniff 引擎链路**：本地 HTTP 服务供一个 5 秒 mp4，`sniff.mjs` 抓包 → 选流 → 下载 → ffprobe → `ok=true`，640x360 / 5s，字节数一致。
4. **路由表**：视频号 `weixin.qq.com/sph/*`、`channels.weixin.qq.com` → `sph`；`v.kuaishou.com`、`www.kuaishou.com` → `sniff`；抖音短链、小红书、B站、YouTube → `ytdlp`；分享文案能正确抽出 URL。
5. **登录入口**：`dl.py --login bilibili.com --wait 12` → 导出 14 条 Cookie 到 `cookies/bilibili.com.txt`，`logged_in=false`（新 profile 未登录，行为正确）。
6. **视频号真实下载**：`ABAhydFTH7` → `ok=true`，720x1280 / 17s / 0.3 MB，作者与文案完整，`meta.json` 同目录。
7. **小红书真实下载**：`xhslink.cn/o/2rrXcmyy4ZR` → `ok=true`，720x1280 / 21.7 MB（短链直通，不需要登录）。
8. **快手真实下载**：`v.kuaishou.com/KP2Up9nJ` → 嗅探拿到 HLS 原流，但页面只给 15s 试看（页面自报 593s），按 `partial_preview` 报失败并保留片段——付费内容不谎报成功。
9. **抖音真实下载**：`v.douyin.com/Yxi1LN01gE0` → 分享页（iesdouyin）在 web 端已降级，改为解出 aweme id 走桌面播放页 → `ok=true`，1280x720 / 161s / 13.05MB，JSON 里 `fallback_from=ytdlp`。
10. **登录判据回归**：匿名访客也有 `passport_csrf_token`，曾据此误报登录成功（导出全是匿名 Cookie）。改为只认 `sessionid` / `sid_guard` / `sid_tt` / `uid_tt`，扫码后四项齐全才判 `ok`。

## 目录结构

```
video-download/
├── SKILL.md                入口：边界、步骤表、契约、验收、工具索引
├── README.md               本文档
├── ARCHITECTURE.md         文件地图 / 现象→查哪里 / 改动影响面 / 校验重建
├── references/
│   ├── platforms.md        平台矩阵：支持度 / 登录态 / 已知限制
│   ├── engines.md          三引擎链路、Gate、错误码
│   └── troubleshooting.md  按现象检索的排障表
├── scripts/                ← 我们自己维护的代码（受行数约束）
│   ├── dl.py               统一入口：路由 + 数据目录重绑 + 契约归一
│   ├── doctor.py           环境自检
│   ├── sniff.mjs           浏览器嗅探引擎（快手 / 兜底）
│   └── sph/                视频号引擎（sph.mjs + lib/）
└── vendor/ytdlp/           ← 上游 yt-dlp 内核，原样引入，升级整体替换
    ├── vdl.py
    └── yt-dlp-server/download_server.py
```

运行期数据都在 `%LOCALAPPDATA%\video-download\`（配置、Cookie、日志、诊断），
下载默认落 `%USERPROFILE%\Downloads`。Skill 目录只读也能用。

## 边界

- 只处理用户有权保存的内容；不绕验证码、不破解加密流、不模拟登录。
- 快手与视频号依赖本机浏览器；无 Chrome/Edge 时这两个引擎不可用，其它平台不受影响。
- 小红书图文笔记没有视频流，会失败（`no_media` / `unsupported`）。
- 清晰的版权与用途判断留给用户，工具只负责搬运。

# 架构与改动影响面

## 一句话

入口只有一个 `scripts/dl.py`，它按域名选引擎，把三个引擎的结果归一成同一份 JSON；
下载逻辑分别在三个引擎里，**入口层不重写任何下载逻辑**。

## 文件地图

| 路径 | 归谁 | 改之前先想清楚 |
|---|---|---|
| `SKILL.md` | 入口契约 | 步骤表、Gate、工具索引与这里同步；改完必须重跑两套校验 |
| `scripts/dl.py` | 我们自己的路由层 | 平台→引擎的映射、数据目录重绑、契约归一。**不要在这里加下载逻辑** |
| `scripts/doctor.py` | 我们自己的自检 | 新增依赖时同步加检查项，并更新 `README.md` 依赖表 |
| `scripts/sniff.mjs` | 我们自己的兜底引擎 | 选流打分、HLS 分支、Cookie/Referer 组装 |
| `scripts/sph/sph.mjs` + `scripts/sph/lib/*` | 视频号引擎（随包交付） | 元宝会话、直链获取、四道 Gate；`lib/cdp.mjs` 是浏览器控制器，被 sniff 复用 |
| `vendor/ytdlp/vdl.py` | **上游原样引入** | 不改。升级 = 整体替换 |
| `vendor/ytdlp/yt-dlp-server/download_server.py` | **上游原样引入** | 不改。它的路径常量由 `dl.py:prepare_core()` 在 import 后重绑 |
| `references/platforms.md` | 平台事实 | 平台支持度变化时先改这里，再改 SKILL.md 的路由表 |
| `references/engines.md` | 引擎链路 | 引擎实现变化时同步，否则文档会骗下一个 AI |
| `references/troubleshooting.md` | 排障 | 只收「换一条链接仍然成立」的现象 |

**为什么上游代码放 `vendor/` 而不是 `scripts/core/`**：`scripts/` 是我们自己维护的代码，
受单文件行数约束（软线 300 / 硬线 600）；`vendor/` 是第三方原样引入，不参与重构，
放在 `scripts/` 下会触发行数误报，也会诱导后来者去「优化」上游代码。

`单文件行数例外：scripts/dl.py —— 路由 + 数据目录重绑 + 契约归一 + 三个引擎适配器在同一文件内闭环，拆开会让「一次下载要跨 4 个文件」；行数主要来自三份平行的字段映射，无独立逻辑分支。`

## 现象 → 查哪里

| 现象 | 第一个该看的地方 |
|---|---|
| 引擎选错平台 | `scripts/dl.py` 的 `pick_engine` 与 `SPH_HOSTS` / `SNIFF_HOSTS` |
| 下载成功但落在 Skill 目录里 | `scripts/dl.py` 的 `prepare_core`（重绑是否漏了某个常量） |
| 分辨率选错（竖屏掉到 360x640） | `vendor/ytdlp/yt-dlp-server/download_server.py` 的 `resolve_format`，**不要**改回 `height<=N` |
| 中文标题乱码 | 子进程编码；内核已强制 `PYTHONUTF8`，先确认没被外部环境覆盖 |
| 视频号要重新登录 | `scripts/sph/lib/session.mjs` 的存档读写 |
| 快手抓不到流 | `scripts/sniff.mjs` 的 `isMedia` 与选流打分 |
| 结果 JSON 字段缺 | `scripts/dl.py` 对应引擎的字段映射，**不要**去改上游输出 |

## 改动影响面

| 改动 | 影响 | 必须一起做的事 |
|---|---|---|
| 新增一个走兜底引擎的平台 | 只影响路由 | 加进 `SNIFF_HOSTS`，`platforms.md` 加一行，`README.md` 验收记录补样本 |
| 改数据目录结构 | Cookie / 日志 / 诊断全受影响 | 同步 `doctor.py` 的 `check_data_dir` 与 `references/engines.md` 公共约定表 |
| 替换 `vendor/` 上游文件 | 格式选择、代理、Cookie 行为可能变 | 重跑 dry-run（`--info`）+ 至少一条真实下载回归 |
| 改 Gate 判据 | 验收标准与失败码 | 同步 `references/engines.md` 与 `troubleshooting.md` |
| 改 description 触发词 | 自动触发命中率 | 用用户没说过的新说法做留出验证，确认不误触发 |

## 校验重建

```bash
# 1. 环境
python scripts/doctor.py

# 2. 宿主形态（命名 / 字段 / 预算 / 引用 / 市场必填）
python <workflow-skill-builder-workbuddy>/scripts/check-workbuddy-skill.py <本目录> --marketplace

# 3. 治理（结构 / 工作区 / 迭代 / 文件分层 / 工具接线）
python <workflow-skill-builder>/scripts/validate-skill.py <本目录> --adaptive

# 4. 行为 smoke（不下载，只解析）
python scripts/dl.py "https://www.bilibili.com/video/BV1GJ411x7h7" --info

# 5. 打包（根目录必须是 video-download/SKILL.md）
python pack.py
```

`ERROR` 必修；`WARN` 逐条判读后决定修或记录理由。静态校验通过不等于跑得通，
最后一条真实链接的下载回归必须人工看一眼产出的文件。

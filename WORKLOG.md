# WORKLOG · 曜环铁骑项目操作留痕

> 位置：`D:\AI\Antigravity\game\WORKLOG.md`（独立仓库根目录的同名文件为同步副本）
> 规则：任何 Agent / 人对本项目做操作（改代码、调试、发布、同步、改配置）后，在本文件**末尾追加**一条记录，写清时间、操作者、改了什么、动了哪些文件、怎么验证、有没有同步到线上。**只追加，不删历史；需要更正时追加说明。**

## 项目与线上地址

| 项 | 值 |
| --- | --- |
| 游戏 | 《曜环铁骑：无尽万人无双 3D》 |
| 本地入口 | `D:\AI\Antigravity\game\index.html`（唯一游戏源文件，6888 行 / 384 KB） |
| 在线游玩 | https://jasdkc.github.io/yaohuan-tieqi/ |
| GitHub 仓库 | https://github.com/jasdkc/yaohuan-tieqi （public，**独立项目**，分支 `main`） |
| 部署方式 | GitHub Pages：`main` 分支根目录（legacy build；`.nojekyll` 跳过 Jekyll）。push `main` 后 Pages 自动重建，约 30–60 秒生效 |
| 仓库根文件 | `index.html`、`README.md`、`AGENTS.md`、`WORKLOG.md`、`.nojekyll`、`.gitignore` |

**技术备忘**：单文件 HTML，CSS/JS 内联；Three.js 0.170.0 从 jsDelivr CDN 以 ESM import（离线打不开，需联网）；无 `package.json` / 构建 / 外部资产 / 存档。手机触屏自动进 `touch-mode`，也可点 📱 强制切换。完整机制与操作见 `README.md`。

**⚠️ 重要教训**：游戏曾经被误发布到 `jasdkc/GreaterBayAreaMetro` 的 `public/game/` 子路径（那是另一个正在使用的轨交地图项目）。用户明确纠正：「不是在项目下面搞子项目，而是开一个全新的项目」。该仓库里的游戏文件 / 游戏日志已全部撤回（清理 commit `4bb2adc`），游戏现在只存在于这个独立仓库。**不要**再把游戏放回 GreaterBayAreaMetro 或任何其他项目。

## 操作记录

### 2026-12-17 16:01–16:04 · 接手熟悉 + 首次可运行性检查（只读）
- 操作者：DeepSeek Harness Agent（lead）
- 通读 `index.html` 全文件（当时 6886 行）：`GAME_STATE` 状态机、三主动技能（SPACE 动能冲锋 / Q 火力超载 / E 电磁脉冲）、18 种常规强化、9 个神话选项、20,000 敌人池（typed arrays + 10m 空间哈希 + InstancedMesh）、程序化 Canvas 贴图与 WebAudio、PC/手机双端输入、相机/小地图/HUD。
- 用系统临时目录里的 Node 静态服务器（127.0.0.1:8791，不在项目区）+ 无头 Chrome 159（WebGL2 / SwiftShader）实跑：点开始、按住 W 3.2s、鼠标点射。读到「第 1 关 · 5,500 大军」，击杀由 24 → 266，XP 正常累积；测得 60.5 fps；无 JS 报错，仅 favicon 404。
- **改动文件：无**（纯只读）。临时产物在 `%TEMP%\game-review\`（可随时删，不属于项目）。

### 2026-12-17 16:05–16:08 · 提升鼠标拖拽转视角灵敏度（按用户要求）
- 用户反馈：操作中需要按住画面左右拖拽切换视角，现在太不灵敏。
- 改动文件：仅 `index.html`。
  1. 在 `TOUCH_YAW_SENS` 下方新增具名常量（第 3041 行）：
     ```js
     // PC 鼠标右键/中键拖拽转视角灵敏度（弧度/像素）：原 0.0065 / 0.0058，横向约 2 倍、纵向约 1.4 倍
     const DRAG_YAW_SENS = 0.013, DRAG_PITCH_SENS = 0.008;
     ```
  2. `window` 的 `mousemove` 里右键/中键拖拽分支（第 3247–3248 行）：
     - `targetYaw -= dx * 0.0065` → `dx * DRAG_YAW_SENS`（0.013；横向约 **2×**，拖 100px ≈ 74°，原来 ≈ 37°）
     - `targetPitch += dy * 0.0058` → `dy * DRAG_PITCH_SENS`（0.008；纵向约 1.4×），俯仰限位 `clamp(…, 0.18, 1.44)` 不变。
- 生效范围：鼠标**右键或中键**按住拖拽的轨道视角（「固定视角」按钮的提示文案为“自由视角”，以及「跟随鼠标」等非 `follow_cam` 模式）。`follow_cam` 仍不响应横向拖拽；FPS 指针锁定灵敏度（0.0028 / 0.0023）与手机触摸划屏（`TOUCH_YAW_SENS` 0.0165 / `TOUCH_PITCH_SENS` 0.0105）**未改**。
- 验证：无头 Chrome 切到「固定视角」，真实派发右键按下 → 向左拖 200px → 抬起；截图前后视角转动约 149°（= 200px × 0.013 rad），游戏仍在进行、HUD 正常、JS 无报错。改前同拖拽量仅约 74°。
- 改动后文件：384,179 bytes；SHA-256 `738200d9f0b530cb8e3f9abb25860e9a981f945bbbbfae5105ead0e9a517d8a1`。

### 2026-12-17 16:08–16:18 · ⚠️ 错误：把游戏挂到 GreaterBayAreaMetro 子路径（已撤销）
- 用户要求发布到 GitHub Pages，并给了仓库 https://github.com/jasdkc/GreaterBayAreaMetro 与用户名 jasdkc / 邮箱 jasonxu93@gmail.com。
- 当时没有识破该仓库已有另一个在用项目「轨道上的大湾区」轨交地图，而是把游戏当作它的子页面发了上去：新增 `public/game/index.html`（commit `1da659b`），又加了 `WORKLOG.md` / `AGENTS.md`（`df50b9d`、`50fb990`），并几次触发该仓库的 Pages 部署。
- 同时，另一个并行会话（同为 DeepSeek Harness，负责轨交地图）也在往同一仓库推送（免 Key Google 改动 `e768232`、`AGENT_WORKLOG.md` 等），它把两个项目的日志合并成了一份 `AGENTS.md`。
- 16:19 左右用户明确纠正：「你犯了个很严重的错误……不是在项目下面搞子项目，而是开一个全新的项目」。**这确实是严重错误。**
- 留下的轨迹：`GreaterBayAreaMetro` 的 git 历史里仍有上述提交（未 force-push 改写历史），但当前 tree 已清理，见下一条。

### 2026-12-17 16:20–16:24 · 清理 GreaterBayAreaMetro + 新建独立仓库并上线
**A. 撤出 GreaterBayAreaMetro（保留对方所有工作）**
- 在 `%TEMP%\game-review\repo-greater` 克隆里 fetch 后发现 origin/main 已有对方新提交（`e768232`、`17810c8`、`7bbdb38`、`0eede57`）；先 `git reset --hard origin/main` 再在最新 main 上做清理，未覆盖对方任何改动。
- 清理 commit：`4bb2adc6cf62cbdcd72bb38461ffc66ec5d21a09`（`docs: remove game subproject from metro repo (moved to standalone repo)`），push `0eede57..4bb2adc` 成功；GitHub Actions run `50009187290` build / deploy success。
- 删除：`public/game/index.html`、`WORKLOG.md`；`AGENTS.md` 收敛为只描述轨交地图项目（移除游戏章节，顶部留更正说明）；`AGENT_WORKLOG.md` 追加「更正：游戏迁出本仓库」一节。未改轨交地图源码 / 依赖 / workflow / README。
- 验证：GitHub tree 无 `public/game`、无 `WORKLOG.md`；`https://jasdkc.github.io/GreaterBayAreaMetro/game/` → **404**；`https://jasdkc.github.io/GreaterBayAreaMetro/` → 200，仍是「轨道上的大湾区」轨交地图。

**B. 新建独立项目 `jasdkc/yaohuan-tieqi`**
- `POST /user/repos` 新建 public 仓库，name `yaohuan-tieqi`，default_branch `main`，description「《曜环铁骑：无尽万人无双 3D》— 单文件 Three.js 3D 坦克割草肉鸽游戏。在线游玩：…」，homepage 设为 Pages 地址。提交身份：`jasdkc <jasonxu93@gmail.com>`；凭据走本机 git credential，未写入任何文件。
- 本地 `D:\AI\Antigravity\game` 执行 `git init -b main`，设置 local user 与 `origin = https://github.com/jasdkc/yaohuan-tieqi.git`。
- 初始 commit：`39398387c1e89c87cc58df0f9bc0ca9e8bf8e96c`（`feat: publish Yaohuan Tieqi endless horde game`）→ 推 `main` 成功（new branch）。
- 初始提交内容：`index.html`（384,179 bytes，SHA-256 `738200d9…d8a1`）、`README.md`（新写：玩法/操作/运行/部署）、`AGENTS.md`（重写：独立仓库版）、`.nojekyll`、`.gitignore`。
- 启用 Pages：`POST /repos/jasdkc/yaohuan-tieqi/pages`，`build_type=legacy`，`source=main /`。首个 Pages build：2026-12-17T08:22:19Z → 08:22:44Z，status `built`。
- 线上验证（16:22–16:23）：`https://jasdkc.github.io/yaohuan-tieqi/` → 200，384,179 bytes，title「曜环铁骑 · 无尽万人无双 3D」，`README.md` → 200。无头 Chrome 打开线上 URL → 菜单显示 → 点开始 → 按住 W 2.2s → 第 1 关、击杀 27、存活 5,475、HP 160/160；约 58 fps（SwiftShader 软件渲染，仅供参考），无 JS 异常；页面内 `DRAG_YAW_SENS = 0.013, DRAG_PITCH_SENS = 0.008`。截图临时存于 `%TEMP%\game-review\standalone-live-play.png`（未入库）。
- 本 `WORKLOG.md` 随后随 docs commit 入库并触发一次 Pages 重建（只增文档，不影响游戏页面）。线上日志副本：https://github.com/jasdkc/yaohuan-tieqi/blob/main/WORKLOG.md 。

## 给后续接手者的关键提醒
1. 本地游戏源文件只有 `index.html`。改完后：验证 → `git add` → commit（`jasdkc <jasonxu93@gmail.com>`，勿写 token）→ `git push origin main`。GitHub Pages 从 main 根目录直接发布（`.nojekyll`），等约 30–60 秒即可刷新 https://jasdkc.github.io/yaohuan-tieqi/ ；加 `?v=时间戳` 可绕开缓存确认最新。
2. **别再把游戏塞进 GreaterBayAreaMetro 或其他项目**；它是独立仓库。
3. 要改鼠标拖拽灵敏度：`index.html` 的 `DRAG_YAW_SENS` / `DRAG_PITCH_SENS`（第 3041 行附近，现 0.013 / 0.008）。手机划屏：`TOUCH_YAW_SENS` / `TOUCH_PITCH_SENS`（0.0165 / 0.0105）；FPS 指针锁定：`mousemove` 里的 0.0028 / 0.0023。改完追加本日志并 push。
4. 没有自动测试 / 构建脚本。可参考本日志用临时静态服务器 + 无头 Chrome CDP 实跑；临时文件放 `%TEMP%\game-review\`，不要入库。
5. Pages API：`GET https://api.github.com/repos/jasdkc/yaohuan-tieqi/pages`（`build_type=legacy`，`source main /`）；构建记录：`GET https://api.github.com/repos/jasdkc/yaohuan-tieqi/pages/builds`。

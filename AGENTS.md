# AGENTS.md · 给接手本仓库的 Agent / Antigravity

## 先读

- [`WORKLOG.md`](WORKLOG.md)：全部操作历史、验证记录、当前状态与教训。
- [`README.md`](README.md)：玩法、操作、运行与部署说明。

## 铁律：任何操作都要留痕

- **任何操作都要留痕。** 无论改代码、调参数、调试、发布、同步、改配置，完成后都在 `WORKLOG.md` 末尾**追加**一条记录（不要删除或改写旧记录），包含：时间、操作者、用户要求、做了什么、改了哪些文件 / 行、关键决策、验证方法与结果、是否同步到 GitHub、遗留事项。
- 即使某轮没有改代码（只读调研、用户只提了要求），也请简短记录。
- 需要纠正时追加说明，不要删除历史条目。
- 临时测试文件不要放进仓库，可把关键结论写进日志。
- 每次同步 GitHub 时把更新后的 `WORKLOG.md` 一并提交；本文件 `AGENTS.md` 也保持同步。

## 当前状态（最后更新：2026-12-17）

- 游戏：《曜环先锋：无尽万人无双 3D》（原名已去敏替换；仓库路径 `jasdkc/yaohuan-tieqi` 暂保持不变），唯一源文件 `index.html`（约 7223 行 / 403 KB；HTML + CSS + JS 全内联；Three.js 0.170.0 通过 jsDelivr CDN ESM import，**需要联网**）。无构建步骤、无 npm 依赖、无存档。
- 在线游玩：<https://jasdkc.github.io/yaohuan-tieqi/>
- GitHub 仓库：<https://github.com/jasdkc/yaohuan-tieqi> （public，`main`，**独立项目**；GitHub Pages 从 `main` 根目录直接发布，`.nojekyll` 跳过 Jekyll）。
- 本地目录：`D:\AI\Antigravity\game`（已 `git init`，`origin` 指向本仓库，`main` 跟踪 `origin/main`）。
- ⚠️ **教训**：本项目最初被误挂到 `jasdkc/GreaterBayAreaMetro` 的 `public/game/` 子路径（那是另一个正在使用的轨交地图项目）。用户明确纠正：游戏应当是**全新的独立项目**，不是别人仓库里的子项目。该误加内容已从 `GreaterBayAreaMetro` 撤出（清理 commit `4bb2adc`），不要以任何形式把游戏文件再放回那个仓库或塞进其他项目。
- 最近一次大改：精炼入口页（2 句背景 + 3 条规则）、全站「铁骑」→「先锋」（`曜环先锋`）、Boss 体系大改革（4 阶进化 + 进度动态权重、全图地图炮/超长旋转激光/弹幕等 7 种加权技能、每关达标必降临关卡霸主、击败霸主后才解锁神话进化三选一）。
- 此前修复（commit `6730148`）：`spawnMapCannonBeam()` 现在每一轮都调用新的 `playMapCannonShot(isClone)`（解决地图炮只有首轮有音效）；`playCloneSummon` / `playCloneMirror` / `playCloneShoot` / `playCloneSweepTick` / `playCloneQuakeTick` 为量子镜像分身的召唤、镜像技能、常规射击、巨炮扫场与泰坦震地补上音效（带节流防爆音）。
- 再往前（commit `287053a`）：新增原创 8-bit 背景音乐（152 BPM / E 小调 / 16 小节 WebAudio 实时合成，`BGM_*` 常量、`_scheduleBgmStep`、`updateMusic`），并把三主动技能 + 6 种进化形态的 `playSkill` 音效升级为芯片风分层音型；`README.md` 有「音乐与音效」说明。
- 此前改动：PC 鼠标右键 / 中键拖拽转视角灵敏度提高——`DRAG_YAW_SENS` 0.0065 → 0.013（约 2×）、`DRAG_PITCH_SENS` 0.0058 → 0.008（约 1.4×）。FPS 指针锁定（0.0028 / 0.0023）与手机划屏（`TOUCH_YAW_SENS` / `TOUCH_PITCH_SENS`）未改。

## 修改并上线的工作流

1. 改本地 `D:\AI\Antigravity\game\index.html`。
2. 验证：在系统临时目录起静态服务器（不要往项目区放临时文件），用 Chrome / Edge 无头 + CDP 实跑；至少检查菜单 → 开始 → 移动 / 开火 / HUD、无 JS 报错。
3. `git add` → commit（作者用 `jasdkc <jasonxu93@gmail.com>`；凭据走本机 git credential，**不要把 token 写进文件**）→ `git push origin main`。
4. 等 GitHub Pages 更新完成（查看仓库的 Actions / Pages 状态或直接访问）；确认 <https://jasdkc.github.io/yaohuan-tieqi/> 返回 200 且是新内容。
5. 在 `WORKLOG.md` 追加本次记录，再提交并 push（仅文档改动也会触发 Pages 重新发布，稍等即可）。

## 技术备忘

- 单文件：CSS 在 `<style>`，JS 在 `<script type="module">`，直接 `import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.js'`。
- 关键代码锚点：`DRAG_YAW_SENS` / `DRAG_PITCH_SENS`（鼠标拖拽灵敏度，约第 3368 行）、`TOUCH_YAW_SENS` / `TOUCH_PITCH_SENS`（手机划屏）、`BGM_BPM` / `BGM_MELODY` / `_scheduleBgmStep` / `updateMusic`（8-bit 背景音乐，约第 1296 行起）、`playSkill`（技能音效，约第 1548 行）、`playMapCannonShot`（约第 1635 行）、`playClone*`（约第 1652 行起）、`triggerClonesMirrorSkill` / `spawnAllySquad` / `updateAllyTanks`（分身音效调用点）、`UPGRADE_POOL`（18 种常规强化）、`MYTHIC_POOL`（9 个神话选项）、`getStageKillGoal` / `getStageCrowdTarget`（关卡曲线）、`startNewGame`、`animate`。
- 音频：全部 WebAudio 实时合成，无音频文件；`sfx.updateMusic(state)` 在 `animate()` 每帧调用；刷新/无用户手势前不启动（浏览器自动播放策略）。
- 没有自动测试；可参考 `WORKLOG.md` 里描述的无头 Chrome + CDP 验证方式。

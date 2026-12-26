<div align="center">

<h1>bananapai</h1>
<p><strong>面向中文 AI 与泛科技创作者的开源 Agent Skills 套件（MIT · Apache-2.0）</strong></p>

<p>
  <a href="https://github.com/zhengycsh/bananapai-radar"><img alt="Skills Suite" src="https://img.shields.io/badge/Agent_Skills-6_旗舰仓-0F1115?style=flat-square"></a>
  <img alt="License" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-C81E1E?style=flat-square">
  <img alt="Tests" src="https://img.shields.io/badge/tests-56%2F56_passing-27272A?style=flat-square">
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B_stdlib-52525B?style=flat-square">
</p>

</div>

---

## 一条线跑通内容创作（6 个独立开源仓）

`找选题` → `立规矩` → `写长文` → `做图卡与封面` → `做 2K 竖屏视频` → `复盘与安全打包`

| 阶段 | 开源仓库 | 版本 | 核心能力 | 整合的上游源码（合规保留 LICENSE） |
| :--- | :--- | :---: | :--- | :--- |
| 找选题 | **[bananapai-radar](https://github.com/zhengycsh/bananapai-radar)** | `v8.0.0` | 17 权威信源 + 20 科技大佬加权 + 每 3h 巡检去重推飞书 + 实时 AIHOT 接口 | `aihot` · `Agent-Reach` (`MIT`) |
| 立规矩 | **[bananapai-creator-rules](https://github.com/zhengycsh/bananapai-creator-rules)** | `v3.0.0` | 5 条大众写作规则 + 共享禁词词库 + `--fix-hints` 逐行改写建议 | `Humanizer-zh` · `blader/humanizer` (`MIT`) |
| 写长文 | **[bananapai-gzh-writer](https://github.com/zhengycsh/bananapai-gzh-writer)** | `V8.0.0` | 真图门禁 + 双引擎去 AI 味 + 5 维钩子打分 + 数字对账 + 双皮肤一键复制 | `human-writing` · `khazix-writer` · `Humanizer-zh` · `baoyu-md-to-html` (`MIT`) |
| 做图卡 | **[bananapai-xhs-cards](https://github.com/zhengycsh/bananapai-xhs-cards)** | `v3.0.0` | 零生图 API 纯白/`ivory-serif` 3:4 图卡 + 3 肤色 4 尺寸封面与 1:1 安全区 | `baoyu-skills` (`MIT`) |
| 做视频 | **[bananapai-video-factory](https://github.com/zhengycsh/bananapai-video-factory)** | `v5.0.0` | `9:16` 2K 分镜 + 50 张配方卡 + 177 国真实 3D 地图 + 节奏审计 + 净声质检 | `video-shotcraft` (`Apache-2.0`) |
| 管全局 | **[bananapai-creator-ops](https://github.com/zhengycsh/bananapai-creator-ops)** | `v3.0.0` | 人设 Schema + 跨仓契约 + 交叉漏斗复盘回滚 + 上游协议核验 + 安全打包 | 零依赖原创 (`MIT`) |

---

## 快速安装任意一个 Skill

直接把仓库链接发给你的 Agent（Claude Code / Codex / Cursor / WorkBuddy 等）：

```text
帮我安装这个 skill：https://github.com/zhengycsh/bananapai-gzh-writer
```

或使用 `skills` CLI：

```bash
npx skills add zhengycsh/bananapai-radar
npx skills add zhengycsh/bananapai-creator-rules
npx skills add zhengycsh/bananapai-gzh-writer
npx skills add zhengycsh/bananapai-xhs-cards
npx skills add zhengycsh/bananapai-video-factory
npx skills add zhengycsh/bananapai-creator-ops
```

---

## 开源底线

- **零密钥、零隐私泄露**：本地凭据与去重状态全部走 `.gitignore`。
- **严格协议白名单**：源码级整合仅限 **`MIT` / `Apache-2.0`**，完整保留每份原版 `LICENSE` 与 `upstream/UPSTREAM_MANIFEST.json`。
- **诚实边界**：所有评分与检测器均为本地确定性启发式工具，不承诺绕过任何平台审核。

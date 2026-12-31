# 100倍优化技能（hundred-x-optimizer）

把「提速 100 倍」「代码库砍一半」「Token 成本降 90%」这类妄想级目标，变成 Agent 真正能落地的工程任务。

## 来源

- **原始出处**：Lauren Tan（X: [@poteto](https://x.com/poteto)，中文圈称"土豆姐"，Grok Bot 核心 PM）2026-11-28 的爆款推文「your prompts should feel a little delusional」，浏览量近 500 万。
- **工程化护栏**：[big-yell（大口喷理论）](https://github.com/liliMozi/big-yell)（MIT，作者 liliMozi）——摸地板、定目标、绘地图、筑护栏、实测复盘五阶段。
- **中文模板**：数字生命卡兹克《分享一个我最近玩上瘾的Prompt，一句话把一切优化100倍》（2026-12-08）。
- **本技能**：将上述三者整理合并为一个可直接安装的技能，含中英双语提示词速查表。

## 目录结构

```
hundred-x-optimizer/
├── SKILL.md      # 主技能：五阶段流程 + 飞行计划模板 + 独立验证工作流（常驻加载）
├── prompts.md    # 提示词速查表：原版咒语、中文万能模板、三套场景模板、对照表、翻车预警
├── examples.md   # 四个完整飞行计划案例（光速 ping、慢脚本、砍代码、属性测试）
└── README.md     # 本文件
```

## 安装

### Claude Code（~/.claude/skills）

```sh
git clone <本目录> ~/.claude/skills/hundred-x-optimizer
# 或手动复制
cp -r hundred-x-optimizer ~/.claude/skills/hundred-x-optimizer
```

### Codex / Antigravity / Cursor / OpenCode（~/.agents/skills）

```sh
git clone <本目录> ~/.agents/skills/hundred-x-optimizer
# 或手动复制
cp -r hundred-x-optimizer ~/.agents/skills/hundred-x-optimizer
```

安装后重启对应的 CLI/IDE 即可生效。技能触发方式：直接说"帮我 XX 提速 100 倍""把代码库砍一半""好好优化一下 XX"等。

## 快速上手

最省事的方式——把 `prompts.md` 第二节卡兹克模板发给 Agent，替换「XX能力」即可。想要防翻车护栏，让 Agent 按 `SKILL.md` 的五阶段走：先测物理地板 → 按差距定诚实目标 → 列优化路线 → 立测试与配对红线 → 实测复盘。
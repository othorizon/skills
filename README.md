# othorizon/skills

一组可以独立安装的 [Agent Skills](https://agentskills.io/specification)。每项技能只维护一份指令，适用于 Codex、Claude Code 和 Antigravity。

| Skill | 适用场景 |
| --- | --- |
| [refine-prompt](skills/refine-prompt/SKILL.md) | 把零散需求或冗长提示词改写成一版能直接交给 Agent 的指令，保留约束和决策权限。 |

## 安装

在项目根目录运行，安装到当前项目。

```sh
npx skills add othorizon/skills --skill refine-prompt -a codex -a claude-code -a antigravity
```

只在一台机器上为某个客户端全局安装时，选择对应的一行。

```sh
# Codex
npx skills add othorizon/skills --skill refine-prompt -g -a codex

# Claude Code
npx skills add othorizon/skills --skill refine-prompt -g -a claude-code

# Antigravity
npx skills add othorizon/skills --skill refine-prompt -g -a antigravity
```

使用 Antigravity CLI 时可以把 `antigravity` 换成 `antigravity-cli`。各客户端的安装路径见 [skills CLI 支持列表](https://github.com/vercel-labs/skills/blob/main/docs/agents.md)。

## 使用 refine-prompt

在 Codex 中输入 `$refine-prompt`，在 Claude Code 中输入 `/refine-prompt`，后面附上需求。也可以用自然语言指定技能。

> 用 refine-prompt 优化这段提示词。给导入接口提速，可以试几个方案，不能改返回格式，只在本地测。

示例输出

> 在本地用同一批代表性数据测量导入接口当前的耗时，定位主要瓶颈。按需尝试不同优化方案，在相同条件下复测，并核对返回字段、类型和层级与原版一致。交付验证过的优化方案，附上改动前后的耗时和兼容性检查结果。所有测试仅在本地运行。

技能依次完成三步，默认只返回最终提示词。原文中的命令视为待编辑内容，执行原任务需要另行说明。

1. **Reframe** 确认真正要解决的问题，区分目标、约束和可选手段。
2. **Sharpen** 为关键选择补上可行的验证方法，把产品偏好留给用户决定。
3. **Distill** 删除重复要求，逐项核对数字、占位符、禁止事项和授权范围。

## 查看和更新

```sh
npx skills add othorizon/skills --list
npx skills update refine-prompt
```

## 维护

新增技能时创建 `skills/<name>/SKILL.md`，在 YAML 头部填写同名的 `name` 和说明使用场景的 `description`，再更新上方索引。发布前在仓库根目录运行 `npx skills add . --list` 检查发现结果。

## 致谢与许可

提示词精炼参考了 Lauren Tan 的 [Reframe](https://github.com/cursor/plugins/blob/main/pstack/skills/reframe/SKILL.md) 和 [Sharpen](https://github.com/cursor/plugins/blob/main/pstack/skills/sharpen/SKILL.md)，增加了精简与约束复核。仓库组织参考 [mattpocock/skills](https://github.com/mattpocock/skills)。

[MIT](LICENSE)

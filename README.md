# lee-mode：pstack 的 Muse 适配版

把 poteto（土豆姐）的 pstack 改成 Muse 能用的版本。pstack 原版是给 Cursor 和 Claude Code 的：一个入口 skill 自动把任务路由到 playbook，底下挂着工程原则，每条原则写死了触发条件。它厉害不在某条提示词，在于把资深工程师的工作方式写成了一套能审计的工作纪律。

这个适配版保留骨架，扔掉 Cursor 专属部分：

- **路由层**：任务自动匹配 6 个 playbook，调查、修 bug、做功能、原型、通宵长跑、交付验证
- **14 条原则**：只在真改变决定的时候才引用，改了什么选择必须说清，防 agent 事后编理由
- **correct 机制**：同一个错误犯两次，就不许再靠提示词提醒，必须改成结构性检查，让它物理上犯不了
- **blast radius + explain the number**：小改动上线前先算波及面，报数字先说清数字被什么限制
- **2 个审过的脚本**：原仓库 643 个文件、92 个脚本文件，只留了决策日志和 worktree 只读审计，联网和自动装依赖的部分全部去掉

一条规则反着改了。原版说永远不要等人类，这里改成：可逆的活自己干完再汇报，发布、花钱、删东西、注册账号，必须等主人点头。自主权和边界不冲突。

## 适配什么活

做东西的活：建站、做工具、修反复修不好的 bug、通宵跑的批量任务、交付验收。判断标准一条：做砸了要返工半小时以上，或者要跑很久没人盯，就走它。写推文、做视频、日常发帖、简单查询别套，套上纯属给小活加流程。

## 安装

把下面这段原样发给你的 Muse agent，它自己会装：

---
帮我安装这个 lee-mode skill：https://github.com/lcx040210-create/lee-mode-skill
1、先把仓库克隆或下载下来，读 README.md 和 SKILL.md，确认脚本只有 scripts/ 下两个 shell 脚本，读完再继续，不要直接执行。
2、把整个文件夹装到 ~/workspace/custom-skills/lee-mode/。如果已经有旧版本，先备份再覆盖，不要直接删。
3、按 SHA256SUMS.txt 校验文件完整，校验不过就停下来告诉我，不要硬装。
4、装完确认 skill 能被搜到、能自动触发，把里面的 Lee 换成我的名字和边界，再回报我。
---

不想装的也行：把 SKILL.md 的内容喂给你的 agent，让它先按这套规矩陪你干一周，感受一下再决定。

## 来源与协议

上游：[pstack](https://github.com/cursor/plugins/tree/main/pstack)，作者 poteto（Lauren Tan），MIT 协议。审计与改动明细见 SOURCE.md，LICENSE 原样保留。本仓库的改写部分同样按 MIT 发布。

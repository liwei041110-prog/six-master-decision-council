# 六位大师决策团 · Six-Master Decision Council

用六种思想视角检查重要选择：王阳明关注动机与责任，曾国藩关注持续性与退路，巴菲特关注价值与机会成本，芒格关注失败路径与偏差，德鲁克关注外部成果与行动，乔布斯关注用户核心与取舍。

六位角色是基于公开材料整理的思维模型，不是历史人物本人、六个独立 AI 实例或投票团。最后由使用者自己决定。

## 安装

在支持 Agent Skills 的环境中，通过 [skills CLI](https://skills.sh/docs) 安装：

```bash
npx skills add liwei041110-prog/six-master-decision-council
```

具体支持的客户端与安装位置以 CLI 当前提示为准。也可以下载此仓库，将包含 `SKILL.md`、`references/` 和 `agents/` 的目录导入支持本地 Skill 的 Agent。

## 使用示例

安装后可以这样提问：

> 六位大师推演：我该先做副业 MVP 还是继续打磨现在的产品？目标是两个月内验证付费意愿，时间与预算有限。请分别给出六种参照，交叉质疑，并整理分歧、风险与下一步。

也可以复制以下简报：

```text
六位大师推演
事项/问题：
决定期限：
我想要的结果：
候选选项（可含暂缓、试行）：
已核实事实及来源：
估计、观点和未知：
时间、资金、资源约束：
我的底线与优先价值：
请六个视角先分别给参照和边界，再相互质疑；
最后列出分歧、待核事实、选项代价、可试下一步和复核条件。
```

## 文件

- [SKILL.md](SKILL.md)：触发场景、推演流程、深度和输出要求。
- [六种角色与出处](references/decision-modes.md)：六种思想视角、边界和部分公开材料入口。
- [跨领域工作流程](references/domain-workflows.md)：按生活、投资、经营、产品等场景补证据。
- [agents/openai.yaml](agents/openai.yaml)：支持该格式的客户端所用的界面元数据。

## 运行条件与边界

这是文字工作流程 Skill，包内没有脚本、专属 API 或模型服务。执行任务需要使用者自己的 Agent 与模型；联网核实能力由所用客户端提供，相关费用按各自服务规则计算。

投资、医疗、法律、税务等问题需要核对当前领域资料或专业意见。此 Skill 不保证决策正确率，不编造实时数据，不替用户交易、对外承诺或执行重要操作。

当前版本为 0.2.0。六位人物的全部著作、书信与言论尚未逐一通读，本包只提供选取材料形成的分析视角。欢迎通过 [Issues](https://github.com/liwei041110-prog/six-master-decision-council/issues) 反馈实际使用问题。

## English

This Agent Skill examines important decisions through six thinking models inspired by Wang Yangming, Zeng Guofan, Warren Buffett, Charlie Munger, Peter Drucker, and Steve Jobs. It separates facts from assumptions, preserves disagreements, surfaces risks and trade-offs, and proposes concrete next steps. These are interpretive lenses, not impersonations or independent agents.

Install with `npx skills add liwei041110-prog/six-master-decision-council`. The workflow and reference files are primarily in Chinese. Professional and time-sensitive matters require current evidence and appropriate expert review.

## 内容使用

本仓库公开提供内容供查看与安装；目前未另行指定开源许可证。引用的原始材料仍受各自权利和使用条件约束。

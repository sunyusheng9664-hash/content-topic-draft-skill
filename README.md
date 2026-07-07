# Content Topic Draft Skill

把“内容定位 / 素材 / 历史内容 / 冷启动信息”转换成选题、标题矩阵和平台化初稿的可移植 Agent skill 产品包。

这个包独立于个人内容库，不读取或修改任何固定 Obsidian 路径。现有个人工作流可以作为设计来源，但产品化版本只保留可复用协议、输出合同和平台适配说明。

## 交付范围

- 核心 Skill：`skills/content-topic-draft`
- 支持场景：有历史内容资产、无历史内容资产、单个想法扩写成初稿
- 目标平台：Codex / Trae / Coze / WorkBuddy / 其他支持长指令或工作流的 Agent 产品
- 当前状态：v0 产品骨架，已完成核心协议和冷启动路径，未做各平台端到端验收

## 产品边界

这个 skill 负责：

- 建立最小内容定位；
- 从已有材料或冷启动访谈里生成候选选题；
- 用多视角筛出最多 3 个推荐题；
- 在用户确认后生成标题矩阵；
- 为选中的题生成平台化初稿；
- 在初稿后停下等待审核。

这个 skill 不负责：

- 自动发布；
- 自动承诺涨粉、成交或爆款；
- 绕过平台规则采集数据；
- 在没有证据时编造案例、成绩、用户画像或工具能力；
- 直接套用某个创作者的私人资料。

## 目录

```text
content-topic-draft-skill/
  README.md
  skills/
    content-topic-draft/
      SKILL.md
      agents/openai.yaml
      references/
        protocol.md
        cold-start.md
        output-contracts.md
        platform-adapters.md
  platforms/
    codex/INSTALL.md
    trae/SKILL.md
    coze/agent-instructions.md
    coze/workflow-nodes.md
    workbuddy/agent-package.md
```

## 使用方式

### Codex

把 `skills/content-topic-draft` 作为普通 Codex skill 安装或复制到目标 skills 目录。首次使用时让用户提供以下任一种输入：

- 已有内容库、历史帖子、草稿、复盘、素材；
- 一个产品、服务、账号方向或目标用户；
- 一个想写但还没成形的想法。

### Trae

把 `SKILL.md` 作为主 skill 文档，`references/` 作为随需读取的参考材料。不要把所有参考文件合并进主文档，否则会削弱触发和执行稳定性。

### Coze

推荐拆成 Agent instructions + 知识库 + 工作流节点：

- Agent instructions：放 `SKILL.md` 的核心流程和边界；
- 知识库：放用户内容资产、产品资料、案例材料；
- 工作流：按“冷启动/读取素材 -> 选题筛选 -> 卡点 A -> 标题矩阵 -> 初稿 -> 卡点 B”拆节点。

### WorkBuddy

推荐做成串行或半并行多 Agent 包：

- 策略编辑：选题生成和筛选；
- 标题编辑：标题矩阵；
- 平台编辑：初稿；
- 审核守门：检查证据、边界、卡点和不可编造项。

## 后续验收

v0 不应直接对外宣称“已适配全部平台”。每个平台至少要跑通三类样例后再标记支持：

1. 有历史内容资产的创作者。
2. 没有选题库和发布历史的冷启动用户。
3. 用户只给一个粗糙想法，要求当天生成可判断初稿。

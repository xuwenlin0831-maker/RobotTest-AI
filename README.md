# RobotTest-AI

RobotTest-AI 当前聚焦一件事：让团队通过同一份 Skill，把需求资料整理成符合 Teambition（TB）17 列导入模板的测试用例。

项目主推 **Codex 使用**：组员个人安装首选 GitHub 链接配合 `$skill-installer`，仓库项目式打开用于规则维护与协作。同时提供 ChatGPT 网页端的简化兼容说明。当前不包含 TB 自动上传，也未打包为 Plugin。

## 当前状态

- 已完成里程碑：`P01 Skill标准化与组内培训`（2026-09-22）
- 当前阶段：`P02 真实需求到 TB 的闭环试点验证`
- P02 状态：准备中，等待真实需求
- Skill：`vehicle-testcase-lifecycle`
- Skill 版本：`v0.2.2`
- Skill 状态：规划中－待试用
- 输出标准：TB 17 列模板

Skill 仍保持“规划中－待试用”，因为尚未完成真实需求生成和 TB 非生产试导入。P01 完成代表规则、教程和培训材料已具备，不代表端到端业务闭环已经验证。当前交接与下一步见 [2026-09-30 项目交接](docs/项目交接_2026-09-30.md)。

## P01 阶段成果

P01 已完成 Skill 核心规则、安装使用教程、培训材料和脱敏 Demo，并支持组内培训与知识库发布。

维护人已确认组内知识库资料同步完成：项目导航保留带框架图的原版，后续依次提供安装与使用、生成速查与模板、Demo 与示例、阶段进展。内部资料留在组内知识库，不随公开仓库发布。

本地归档目录：

```text
阶段成果/P01_2026-09-22_Skill标准化与组内培训/
```

主要交付物：

- PPTX 成品：`让AI按同一套规则写用例_培训版_v0.2.pptx`
- Word 图文手册：`RobotTest-AI_Skill安装与使用图文手册_v0.2.docx`
- Word 安装维护版：`RobotTest-AI_Skill安装与使用图文手册_v0.3.docx`
- HTML 审阅稿：`让AI按同一套规则写用例_HTML审阅稿_v0.2.html`
- Demo Excel：`状态灯_TB导入示例_v0.1.xlsx`
- Demo 评审清单：`状态灯_Demo评审清单_v0.1.md`

培训材料中的汇报人为 **林旭文**，部门为 **产品测试**。v0.1 文件作为历史版本保留，v0.2 为本阶段最终采用版本；本阶段不额外提升为 v1.0。

2026-09-29 完成 Skill v0.2.1 安装文档修正版：GitHub + `$skill-installer` 为首选方式，知识库 `vehicle-testcase-lifecycle-v0.2.1-20260930.zip` 为备用方式。团队工具箱也提供同版本 ZIP。该补丁不改变 P01 历史版本或 TB 输出规则，Skill 状态仍为“规划中－待试用”。

> 阶段成果目录包含内部培训文件和制作过程，受 `.gitignore` 保护，不会随 GitHub 仓库分发。详细交付和验收记录见该目录内的 `README.md`。

## Skill 固化了什么

- 正式 Excel 保留原有 17 列、字段顺序和前三行内容。第 1 行说明默认显示为 18 磅，拉高该行即可查看全文。
- 不新增“用例状态”列；当前模板不需要填写该字段也能导入 TB。
- “编写人”必须填写，且必须是 TB 企业内有效成员。
- 缺少编写人或其他导入关键字段时，停止正式生成并集中追问。
- 非必填字段无法确认时允许留空，但必须进入评审清单。
- 本地生成和外部上传分为两级确认；生成文件不等于获得上传 TB 或发送文件的授权。

## Codex 快速开始

1. 组员按 [安装说明](.agents/skills/vehicle-testcase-lifecycle/INSTALL.md) 用 GitHub 链接和 `$skill-installer` 安装完整 Skill；规则维护者也可在 Codex 中打开整个仓库。
2. 新开对话，输入 `$vehicle-testcase-lifecycle` 显式调用 Skill。
3. 提供生成范围、来源资料、编写人、创建日期、用例等级和用例类型。
4. 明确要求生成本地 TB Excel；生成后人工评审，再决定是否上传 TB。

推荐首次使用直接复制：

```text
使用 $vehicle-testcase-lifecycle，按“派生用例输出”模式生成 TB 导入文件。

生成范围：
来源资料：
编写人：
创建日期：
用例等级：
用例类型：

请先检查关键输入是否完整。完整则生成本地文件和评审清单；不完整则一次性列出缺失项。不要上传 TB，不要发送文件，不要修改外部系统。
```

详细操作见 [Codex 使用教程](docs/Codex使用教程.md)。

## ChatGPT 网页端

本阶段没有将 Skill 打包为 Plugin，因此普通 ChatGPT 网页对话不能仅靠 GitHub 链接获得与 Codex 完全相同的项目级约束。网页端可作为兼容入口，详细边界和提示词见 [ChatGPT 网页端使用](docs/ChatGPT网页端使用.md)。

## 阶段成果命名与版本规则

- 已完成阶段统一命名为：`P序号_YYYY-MM-DD_阶段主题`。
- 日期表示该阶段正式确认完成并归档的日期。
- `阶段成果`只保存已完成并确认的里程碑；进行中的文件继续放在工作目录。
- 阶段目录不再附带 `v0.1`；版本号属于具体交付文件。
- 每个阶段目录必须包含独立的 `README.md`，记录目标、交付物、验收结果、限制和下一步。
- 文件版本继续使用 `v0.1、v0.2……`；只有经过正式验证和发布决策后才升级为 `v1.0`。

示例：

```text
阶段成果/
├── P01_2026-09-22_Skill标准化与组内培训/
│   └── README.md
└── P02_YYYY-MM-DD_真实需求到TB闭环试点/
    └── README.md
```

## 项目路线图

| 阶段 | 目标 | 状态 |
| --- | --- | --- |
| P01 | Skill 规则、安装教程、培训 PPT、Word 手册和 Demo | 已完成 |
| P02 | 使用真实需求生成17列文件并完成 TB 非生产试导入 | 准备中，等待真实需求 |
| P03 | 邀请1～2名组员独立试用，收集理解和使用问题 | 待开展 |
| P04 | 根据试点结果完善 FAQ、Skill 和基础用例治理规范 | 待开展 |
| P05 | 评估 Plugin、TB 集成和受控自动化能力 | 暂不开展 |

### P02 进入条件和验收目标

P02 应选择一个真实、范围较小、风险可控的模块，使用团队未来实际采用的方式安装和调用 Skill。正式生成前必须提供真实范围、来源资料、TB 有效编写人、创建日期、用例等级和用例类型。

P02 至少应验证：

- 能生成结构正确的17列 Excel 和评审清单；
- 人工能够评审标题、前置条件、步骤、预期结果和覆盖范围；
- 获得第二级明确授权后，可在 TB 非生产范围完成试导入；
- 记录导入报错、人工修改量和组员理解问题；
- 验证通过后，再决定是否把 Skill 状态升级为“已试点验证”。

## 仓库结构

```text
RobotTest-AI/
├── .agents/skills/vehicle-testcase-lifecycle/  # 唯一正式 Skill
├── docs/                                        # 教程、FAQ和项目交接资料
├── examples/                                    # 对话示例和最小 Demo
├── 阶段成果/                                    # 本地阶段归档，不上传 GitHub
├── .gitignore
└── README.md
```

仓库通过白名单式 `.gitignore` 排除本地生产用例、培训成品、PPT 工程和临时输出，避免误上传内部资料。

## 使用边界

- AI 负责生成和校验候选文件，人工负责业务审核和最终上传。
- 当前不自动上传 TB，不自动发送文件或消息。
- 基础库治理必须由用户显式选择，Skill 只输出变更建议，不直接修改基础库。
- 上传 TB、发送材料、修改 GitHub 或其他外部系统前，必须重新说明目标、范围和影响并取得明确授权。
- 未完成真实 TB 非生产试导入前，不把当前 Skill 标记为“已验证”。

## 换设备或新对话时如何继续

新设备应先从 GitHub 获取最新仓库，再按以下顺序读取：

1. `README.md`
2. `docs/项目交接_2026-09-30.md`
3. `.agents/skills/vehicle-testcase-lifecycle/SKILL.md`
4. `.agents/skills/vehicle-testcase-lifecycle/references/tb_template_schema.md`
5. `.agents/skills/vehicle-testcase-lifecycle/tests/acceptance-checklist.md`

推荐新对话开场：

```text
请先阅读本仓库 README.md、docs/项目交接_2026-09-30.md 和 vehicle-testcase-lifecycle Skill。
先总结 P01 已完成事项、P02 当前缺少的真实输入、TB 17 列规则和两级授权边界。
不要立即修改文件、上传 GitHub、上传 TB 或发送外部消息；需要执行时先说明具体范围。
```

历史过程记录仍保留在 [2026-09-20 会话交接文件](docs/会话交接与项目进展_2026-09-20.md)，其中部分“下一步”已被本 README 的最新进展取代。

## 更多资料

- [Codex 使用教程](docs/Codex使用教程.md)
- [2026-09-30 项目交接](docs/项目交接_2026-09-30.md)
- [ChatGPT 网页端使用](docs/ChatGPT网页端使用.md)
- [培训 PPT 大纲](docs/培训PPT大纲_RobotTest-AI_v0.1.md)
- [最小 Demo：状态灯用例生成](examples/最小Demo_状态灯用例生成.md)
- [常见问题 FAQ](docs/常见问题FAQ.md)
- [完整对话示例](examples/对话示例.md)
- [Skill 规则](.agents/skills/vehicle-testcase-lifecycle/SKILL.md)
- [TB 模板规则](.agents/skills/vehicle-testcase-lifecycle/references/tb_template_schema.md)
- [验收清单](.agents/skills/vehicle-testcase-lifecycle/tests/acceptance-checklist.md)

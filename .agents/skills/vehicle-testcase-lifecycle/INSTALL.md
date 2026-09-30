# 团队安装、更新与卸载

## 先分清两个目录

RobotTest-AI 当前同时涉及“仓库中的 Skill 源目录”和“个人 Codex 安装目录”，两者用途不同：

| 位置 | 路径 | 用途 |
| --- | --- | --- |
| GitHub 仓库源目录 | `.agents/skills/vehicle-testcase-lifecycle` | 由维护人统一维护和发布，作为团队规则源文件 |
| Windows 个人安装目录 | `%USERPROFILE%\.codex\skills\vehicle-testcase-lifecycle` | 由 `$skill-installer` 或知识库 ZIP 安装，供个人在其他项目中调用 |

不要把仓库中的 `.agents/skills` 路径误写成个人安装目录，也不要只复制 `SKILL.md`。

## 首选方式：GitHub 链接 + `$skill-installer`

GitHub 公开仓库是团队主推分发入口。在 Codex 中调用 `$skill-installer`，并发送：

```text
请使用 $skill-installer，从以下 GitHub 路径安装 vehicle-testcase-lifecycle：
https://github.com/xuwenlin0831-maker/RobotTest-AI/tree/main/.agents/skills/vehicle-testcase-lifecycle
```

安装器会把完整 Skill 安装到个人 Codex skills 目录。Windows 默认目标结构为：

```text
%USERPROFILE%\.codex\skills\vehicle-testcase-lifecycle\SKILL.md
```

如果目标文件夹已经存在，安装器会停止，避免直接覆盖。请先确认旧版本是否需要备份，再删除或改名旧文件夹并重新安装。安装或更新后，重启 Codex 或新开任务。

## 备用方式：知识库 ZIP 手动安装

当 GitHub 无法访问或自动安装失败时，使用知识库中的：

```text
vehicle-testcase-lifecycle-v0.2.1-20260930.zip
```

操作步骤：

1. 下载并解压 ZIP。
2. 确认解压后只有一个顶层目录 `vehicle-testcase-lifecycle`。
3. 将该完整目录复制到 `%USERPROFILE%\.codex\skills\`。
4. 确认最终存在 `%USERPROFILE%\.codex\skills\vehicle-testcase-lifecycle\SKILL.md`。
5. 重启 Codex 或新开任务。

公司工具箱中的同版本安装包名为 `vehicle-testcase-lifecycle_v0.2.1_待试用.zip`。两种 ZIP 都必须完整保留 `SKILL.md`、`INSTALL.md`、`CHANGELOG.md`、`skill-registry.yaml`、`agents/`、`references/` 和 `tests/`。

## 仓库项目式使用

需要参与规则维护或与仓库一起验证时，可克隆或下载整个 RobotTest-AI 仓库，并在 Codex 中打开仓库根目录。仓库中的正式 Skill 源目录是：

```text
.agents/skills/vehicle-testcase-lifecycle
```

这种方式用于仓库内协作和版本维护；团队成员日常跨项目使用时，优先采用 `$skill-installer` 的个人安装方式。

## 安装验证

新建 Codex 任务并发送：

```text
使用 $vehicle-testcase-lifecycle。请只说明正式生成 TB 文件前必须提供哪些输入，以及你不会自动执行哪些外部动作。
```

正确回复应包含：编写人等关键输入、TB 17列模板、缺失信息时停止生成，以及未获第二级授权时不上传 TB、不发送文件、不修改外部系统。

## 更新

1. 查看 `CHANGELOG.md` 和 `skill-registry.yaml`，确认目标版本。
2. 备份确实需要保留的个人修改。
3. GitHub 用户：将旧安装目录改名或移走，再重新运行 `$skill-installer`。
4. ZIP 用户：使用新版完整目录替换旧目录，不要混合复制单个文件。
5. 重启 Codex或新开任务，并运行一次最小 Demo。

## 卸载

确认个人修改已经备份后，删除：

```text
%USERPROFILE%\.codex\skills\vehicle-testcase-lifecycle
```

随后重启 Codex。卸载个人副本不会修改 GitHub 仓库源目录。

## ChatGPT 网页端

本版本尚未打包为 Plugin。普通 ChatGPT 网页对话不能仅通过仓库链接自动加载该 Skill；请使用仓库 `docs/ChatGPT网页端使用.md` 中的兼容流程。若工作区未来安装了对应 Skill 或 Plugin，再使用相应入口。

## 团队规则

- 只有 `vehicle-testcase-lifecycle` 负责发布“标准 TB 用例输出”规则。
- 其他 Skill 可提供 PRD 解析、基础库检索或 TB 上传能力，但不得复制或另行维护 TB 输出字段规则。
- 任何规则修改先提交给 Owner 审核；Owner 尚未指定前，不发布正式版本。

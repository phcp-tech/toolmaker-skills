# toolmaker-skills

这是一套 agent skills，用来通过 toolmaker-agent 的 MCP 服务管理需求与系统设计数据。它覆盖 MCP 的全部 51 个工具：产品、特性、需求、系统设计（UML 图、组件）、测试用例、缺陷、任务、文档的创建、查询、修改、删除，以及跨实体流程。

MCP 工具本身只提供增删改查。这套 skills 补上工具里没有写的规则：OID 与内部 id 的换算、枚举值的中文对照、revision 乐观锁、删除约束、推荐的正文模板和操作流程。

skill 正文用英文编写。每个 skill 的 description 里带有中文触发词，枚举表保留了界面上的中文标签，所以用中文提问也能正常使用。英文说明见 [README.md](README.md)。

支持的 agent：Claude Code、Codex，以及 [skills.sh](https://skills.sh) 支持的其他 agent。

## 包含的 skills

| skill | 编号 | 内容 |
| --- | --- | --- |
| `basics` | — | 公共规则：工具名、连接、层级、OID 换算、长文本读写、查重、删除确认、错误含义。其他 skill 都先读它 |
| `product` | PRD# | 产品 |
| `feature` | FEA# | 特性（需求的上级分组）、归档规则 |
| `requirement` | REQ# | 需求、MoSCoW 重要性、优先级、正文模板 |
| `design` | UML# / CMP# | 4+1 视图下的 Mermaid 图、组件树及层级规则 |
| `testcase` | TSC# | 测试用例、测试结果 |
| `defect` | DEF# | 缺陷、状态流转 |
| `task` | TSK# | 任务、子任务、优先级计算 |
| `document` | DOC# | 文档目录树、按章节读写长文档 |
| `workflow` | — | 跨实体流程：追踪矩阵、覆盖检查、批量导入、批量生成、失败用例转缺陷、批量删除 |

在 Claude Code 里，skill 名显示为 `toolmaker-skills:basics`、`toolmaker-skills:product` 等。

## 前提条件

toolmaker-agent 已启动（默认端口 28080），版本为 v0.1.7 或更高。MCP 地址是 `http://127.0.0.1:28080/agtapi/v2/mcp`。

## 安装

### Claude Code

```
claude plugin marketplace add phcp-tech/toolmaker-skills
claude plugin install toolmaker-skills@toolmaker
```

plugin 会自动注册 toolmaker-agent 的 MCP 服务。如果以前手动注册过，请删掉手动注册的那条（`claude mcp remove toolmaker-agent`），避免工具出现两遍。打开新会话，用 `/skills` 确认 10 个 skill 都已加载。

更新：

```
claude plugin marketplace update toolmaker
claude plugin update toolmaker-skills@toolmaker
```

然后打开新会话，新版本才会生效。

### Codex

```
codex plugin marketplace add phcp-tech/toolmaker-skills
codex plugin add toolmaker-skills@toolmaker
```

plugin 会自动注册 toolmaker-agent 的 MCP 服务。打开新会话即可使用。

更新：

```
codex plugin marketplace upgrade toolmaker
codex plugin remove toolmaker-skills@toolmaker
codex plugin add toolmaker-skills@toolmaker
```

### 其他 agent（skills.sh）

```
npx skills add phcp-tech/toolmaker-skills
```

skills CLI 会检测本机的 agent，把 skill 复制到各 agent 读取的目录，并打印写入的每个路径。默认安装到当前项目：

| Agent | 目录 |
| --- | --- |
| Cursor、Gemini CLI、OpenCode、GitHub Copilot、Cline、Codex 等 | `.agents/skills/`（共用） |
| 有自己目录的 agent，例如 Windsurf | `.windsurf/skills/` |

同时生成 `skills-lock.json`，`npx skills update` 依靠它更新。常用参数：

| 参数 | 作用 |
| --- | --- |
| `-g` | 安装到用户级目录，所有项目都能用 |
| `-a <agent>` | 只安装给指定的 agent；可重复，例如 `-a cursor -a windsurf` |

skills.sh 只安装 skill，不注册 MCP。请在 agent 里按上面的地址添加一个 streamable HTTP 类型的 MCP 服务。

更新：

```
npx skills update      # 项目级 skill，在项目目录下运行
npx skills update -g   # 用户级 skill
```

运行 `npx skills list` 查看已安装的 skill。

### 推荐搭配：mermaid-skill

`design` skill 只包含 toolmaker-agent 用到的图类型。如果需要完整的 Mermaid 13 语法和脚本校验，请再安装 [mermaid-skill](https://github.com/WH-2099/mermaid-skill)。它是第三方 skill，本仓库不包含，需要自行安装：

```
# Claude Code
claude plugin marketplace add WH-2099/mermaid-skill
claude plugin install mermaid@mermaid-skill

# 其他 agent
npx skills add WH-2099/mermaid-skill
```

## 使用

直接用自然语言描述任务。agent 按 skill 的 description 自动选用对应的 skill。例如：

| 你说 | 用到的 skill |
| --- | --- |
| 在 PRD#1 的「账户安全」特性下加一条需求：连续 5 次输错密码锁定 15 分钟 | requirement |
| 给 REQ#12 写验证测试用例 | testcase |
| 在逻辑视图画一张订单模块的类图 | design |
| TSC#3 没通过，登记一个缺陷 | workflow、testcase、defect |
| 列出 PRD#1 里还没有测试用例的需求 | workflow |
| 把 DOC#10 的"部署"一节改成下面的内容 | document |
| 删除 FEA#5 | basics、feature、workflow |

## 关键规则

- **写入立即生效。** MCP 没有确认步骤，也不能撤销。
- **删除前先确认。** skill 要求每次删除前列出待删条目，等你确认。服务端会拒绝删除还有子项的实体，skill 按自下而上的顺序处理。
- **批量创建先列计划。** 一次要建 5 个以上实体时，skill 先给出计划表，你同意后再创建。
- **改正文需要 revision。** 版本冲突时，skill 重新读取最新正文，再重新应用改动，不覆盖别人的修改。
- **MCP 不能清空字段。** 传空字符串或 0 都视为"不修改"。要清空 tag、负责人或解除关联，请在 Web 界面操作。
- **未配置语义搜索时**，`semantic_search` 会报错，skill 改用列表工具查重。

## 目录结构

```
toolmaker-skills/
├── .claude-plugin/
│   ├── plugin.json                 # Claude Code plugin
│   └── marketplace.json            # Claude Code marketplace
├── .codex-plugin/plugin.json       # Codex plugin
├── .agents/plugins/marketplace.json  # Codex marketplace
├── .mcp.json                       # 两个 plugin 共用的 MCP 注册
├── skills/
│   ├── basics/SKILL.md
│   ├── product/SKILL.md
│   ├── feature/SKILL.md
│   ├── requirement/SKILL.md
│   ├── design/
│   │   ├── SKILL.md
│   │   └── references/mermaid-dsl.md   # 各图类型的 Mermaid 语法和易错点
│   ├── testcase/SKILL.md
│   ├── defect/SKILL.md
│   ├── task/SKILL.md
│   ├── document/SKILL.md
│   └── workflow/SKILL.md
├── AGENTS.md                       # 给修改本仓库的 coding agent 的说明
├── LICENSE
├── README.md
└── README.zh.md
```

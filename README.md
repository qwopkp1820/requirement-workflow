# requirement-workflow

> **重构说明** · [Trace Loop · 一次修复，如何留下可复核的证据？](docs/trace-loop.md)
>
> 从一个零值判断的缺陷看实现链路、版本差异、验证失效和旧档案接入。本次仅发布说明与界面截图，仓库中的技能入口和用法保持不变。

面向开发者的需求驱动开发 Skill，贯通需求规划、方案设计、代码实现与验证验收。通过可视化架构和业务链路，让系统关系与实现路径一目了然；持续管理需求状态、项目进度和工程记忆，让每项需求可追踪、开发可接续、交付有依据。

一个可独立复制和维护的需求驱动开发 skill。它先落盘需求与方案，再实施代码、执行轻量验证，最后维护实现链路、验收和后续事项。调用后的工程记忆保存在目标仓库的 `project/`。

## 文件路由

| 文件 | 职责 |
|---|---|
| [SKILL.md](SKILL.md) | AI 调用入口，先加载本包规范，再定位目标仓库 |
| [SKILL_DESIGN.md](SKILL_DESIGN.md) | skill 的完整形态、能力、执行 SOP 和升级记录 |
| [templates/PROJECT_README.md](templates/PROJECT_README.md) | 首次生成项目索引 |
| [templates/TEMPLATE.md](templates/TEMPLATE.md) | 生成每项需求的正文 |
| [templates/implementation.yaml](templates/implementation.yaml) | 生成 AI 阅读的接口与业务逻辑说明 |
| [assets/skill-workflow.png](assets/skill-workflow.png) | skill 流程图 |
| [assets/template-chain.png](assets/template-chain.png) | 架构绘图示例 |

## 使用方式

将整个 `requirement-workflow/` 放入目标仓库的 `.agents/skills/`，即可按入口调用。保留包内相对目录；运行时从用户的工作仓库确定产物位置，默认是 `project/`。

```text
$requirement-workflow 初始化本仓库的需求工程记忆。
$requirement-workflow 为目标校验增加功能，先写方案，再实现并验证。
$requirement-workflow 继续本项目已有需求，处理其中的待测试事项。
$requirement-workflow 升级这个 skill 的流程，先更新完整设计。
```

首次使用会按模板创建索引并接入工程 memory。再次调用时读取已有档案、编号和状态，继续维护。同一需求续做保留原目录；独立目标使用下一编号。只要求方案时交付方案，已授权实现时继续完成代码与验证。

## 产物与 AI 读取

```text
目标仓库/project/
├── README.md
└── requirements/
    └── Rxxx-短名/
        ├── README.md
        └── assets/
            ├── implementation.yaml
            └── chain.png
```

正文保存目标、决策、方案与验收；YAML 保存接口、处理流程、状态条件和代码依据；PNG 供人查看架构。AI 先读 skill 规范，再读产物索引、相关需求正文、完整 YAML 和相关源码。具体字段、初始化和图示维护步骤见完整设计。

## 升级方式

先修改本包的 [完整设计](SKILL_DESIGN.md)，再同步受影响的模板和执行入口，记录验证结果。目标仓库的 `project/` 保留使用结果；需要迁移既有格式或修改来源链接时，按实际影响更新产物。首次打包前的模拟验收保留在原宿主仓库 R006 档案中，工具包运行不依赖该档案。

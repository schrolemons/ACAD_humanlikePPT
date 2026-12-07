# ACAD_humanlikePPT

![项目封面](docs/assets/project-cover.png)

[技能入口](SKILL.md) · [维护与检查](docs/MAINTENANCE.md) · [问题反馈](https://github.com/schrolemons/ACAD_humanlikePPT/issues)

基于原始材料制作学术与技术演示的可复用技能。它把整份演示的结构规划、逐章目录、渐进导航与具体页面模块分开，保留来源、证据边界和讲稿说明。

## 模板预览

![演示模板预览](assets/preview.png)

![ACN复杂页面预览](assets/acn-complex-preview.png)

上图来自仓库已有模板预览，用于查看版式；模块PPTX中的占位文字在正式汇报中需要替换成指定材料的内容。

## 开始使用

```sh
git clone https://github.com/schrolemons/ACAD_humanlikePPT.git acad-humanlike-ppt
```

把`acad-humanlike-ppt`目录放入客户端的技能目录，例如`~/.codex/skills/`。在Codex中用`$acad-humanlike-ppt`调用，也可让助手直接读取[SKILL.md](SKILL.md)。此前安装faithful的用户可将新目录作为替换版本。

可以这样提出任务：

> 使用$acad-humanlike-ppt，根据我提供的论文和笔记制作中文演示。先核对材料顺序、章节结构和来源，再选择页面模块；不补编实验结果，并保留每页讲稿和来源。

本仓库提供技能说明、模板、模块注册表和校验脚本；不是单独运行就能自动生成任意论文PPT的应用。具体演示仍需提供材料，并使用能够编辑与渲染PPTX的工具。

## 模块如何组织

多章节演示按“封面→全局总览→第一章目录→第一章内容→第二章目录→第二章内容……”展开。目录随正文出现，不把所有章节目录堆在开头。

| 层次 | 作用 |
| --- | --- |
| 结构模块 | 整体结构规划、全局总览、分部分目录与渐进导航 |
| 内容模块 | 论文阅读、工作过程、结论、封面收尾与多要点页面 |
| 核心约定 | 来源忠实、讲稿与引用、视觉检查及代码结构解释 |

可选模块和变体以[module-registry.json](module-registry.json)为准；字段与扩展规则见[模块接口](references/module-interface.md)。

## 仓库内容

| 路径 | 用途 |
| --- | --- |
| `SKILL.md` | 技能入口与执行流程 |
| `artifact-template.json` | 基础模板和预览文件位置 |
| `module-registry.json` | 模块、变体、依赖与状态 |
| `assets/modules/` | 独立模块PPTX模板 |
| `assets/acn-layout-library.pptx` | 默认ACN版式库 |
| `references/` | 核心约定与各模块说明 |
| `scripts/validate_modules.mjs` | 注册表、路径和模板文件校验 |

## 检查模板完整性

需要Node.js。在仓库根目录运行：

```sh
node scripts/validate_modules.mjs --registry module-registry.json --skill-root .
node --test scripts/validate_modules.test.mjs
```

这两项检查模块注册和文件边界，不代替生成演示后的逐页渲染、来源核对与版面检查。

## 维护与使用范围

新增版式前先按模块接口制作独立候选并核对，避免直接改动正式模块。仓库暂未提供独立LICENSE；模板、素材及其分发范围需分别确认，本次文档整理不新增授权条款。

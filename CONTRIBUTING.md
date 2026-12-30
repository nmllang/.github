# 贡献指南

感谢你参与 NML 开源生态的建设！本文件适用于 `nmllang` 组织下的所有仓库。

## 分支命名

从目标仓库的默认分支切出短生命周期分支，命名格式为 `<类型>/<简短描述>`：

| 类型 | 用途 | 示例 |
| --- | --- | --- |
| `feat/` | 新功能 | `feat/array-dimension-check` |
| `fix/` | 缺陷修复 | `fix/katex-delimiter` |
| `docs/` | 文档与站点内容 | `docs/spec-boundary-terms` |
| `refactor/` | 不改变行为的重构 | `refactor/split-chapters` |
| `test/` | 测试与 QA 脚本 | `test/qa-math-cases` |
| `chore/` | 构建、CI、依赖等杂项 | `chore/bump-quarto` |

分支名使用小写英文与连字符，不使用空格或中文；单个分支只做一件事。

## 提交信息规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/v1.0.0/)：

```text
<类型>(<可选范围>): <简短描述>

<可选正文>

<可选脚注>
```

- 类型取 `feat`、`fix`、`docs`、`refactor`、`test`、`chore`、`ci`、`build` 等。
- 标题使用祈使句、小写开头、不加句号，不超过 72 个字符。
- 破坏性改动在脚注中以 `BREAKING CHANGE: ` 开头说明。

示例：

```text
fix(spec): 修正量纲推导中的公式编号引用
```

## Pull Request 流程

1. 较大改动先在 Issue 中讨论，避免重复劳动。
2. 按上文命名分支并提交，保持每个提交聚焦、可独立审查。
3. 推送分支并创建 PR，填写 PR 模板：说明变更、关联 Issue、列出验证命令与结果。
4. 确保所有 CI 检查通过（见下节），并与默认分支无冲突。
5. 至少一位 CODEOWNERS 审查通过后再合入；推荐使用 Squash and merge 保持主分支历史整洁。
6. 合入后删除源分支。

## CI 必过项

所有涉及文档与站点的 PR 必须通过以下检查，任一失败不得合入：

- **`check-site`**：静态站点事实检查（链接、锚点、编号与交叉引用等可静态判定的项目）。
- **`qa_math`**：公式与编号 QA（`qa_math.py`：编号唯一性、定界符配对、围栏配对）。仅适用于含手写公式编号的书稿仓；规范站不运行该检查。
- **站点构建**：规范站 `mkdocs build`、书站 `quarto render --to html`（必要时含 PDF 构建）须无错误完成。

公式截图比对、PDF 版式对照、中文字体方框字检测等主观验收项按各仓库的专项流程执行，不并入普通 PR 门禁。

## 行为准则

参与本项目即表示你同意遵守[贡献者行为准则](CODE_OF_CONDUCT.md)。


## 贡献许可

向 `nmllang` 组织下任何仓库提交贡献（Issue、PR、文档或代码）即表示你同意：该贡献按目标仓库声明的许可协议授权给组织与社区（文档与规范为 CC BY 4.0，代码与工具为 Apache-2.0），且你有权作出该授权。若你无法同意，请勿提交贡献；也可先联系 <nml@newtonrank.com> 协商单独的贡献者协议。

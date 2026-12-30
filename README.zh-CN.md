# nmllang/.github

[English](README.md) | 简体中文

NML（Numerical Modeling Language，数值建模语言）开源组织的官方主页，以及组织级治理文件仓库。

NML 由理秩科技（NewtonRank）发起并赞助，语言标准与开源生态托管在 GitHub 的 [`nmllang`](https://github.com/nmllang) 组织下。该组织与闭源商业研发在平台层面完全分离，专注承载语言规范与开放工具链。

## 官方站点

| 站点 | 地址 | 说明 |
| --- | --- | --- |
| 语言官网 | <https://nml-lang.org> | 双语介绍、示例和工具信息 |
| 规范站 | <https://spec.nml-lang.org> | v0.5 草案，待发布 |
| 书站 | 筹备中 | NML 理论与实践 |
| 基准站 | 筹备中 | 基准测试集 |

## 本仓库的用途

本仓库对应未来的 `github.com/nmllang/.github`，**只存放组织级治理文件**，不承载任何源码或站点内容，包括：

- [`CONTRIBUTING.md`](CONTRIBUTING.md)：分支命名、PR 流程、提交规范与 CI 必过项
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md)：贡献者行为准则
- [`SECURITY.md`](SECURITY.md)：安全漏洞披露流程
- [`CODEOWNERS`](CODEOWNERS)：组织级代码所有者
- [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/)：默认 Issue 模板与配置
- [`pull_request_template.md`](pull_request_template.md)：默认 PR 模板
- [`labeler.yml`](labeler.yml) 与 [`.github/workflows/labeler.yml`](.github/workflows/labeler.yml)：PR 自动打标签

按 GitHub 约定，本仓库根部的社区健康文件会作为 `nmllang` 组织下所有仓库的默认值。各项目的源码、文档与站点请见对应的独立仓库。

## 联系

- 社区邮箱：<nml@newtonrank.com>
- 安全问题请按 [`SECURITY.md`](SECURITY.md) 的流程私下报告，请勿公开提交 Issue。

## 许可证

版权所有 (c) 2026 NewtonRank (理秩科技)。本仓库的组织治理文档采用[知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)，见 [LICENSE](LICENSE)。

`nmllang` 组织各仓许可一览：

| 仓库 | 内容 | 许可 |
| --- | --- | --- |
| `nml-spec`、`nml-book` | 规范与书稿正文 | CC BY 4.0 |
| `nml-spec/scripts`、`nml-book/scripts` | 工具与脚本 | Apache-2.0 |
| `nml-site-kit`、`nmllang.github.io` | 代码、脚本与模板 | Apache-2.0 |
| `.github` | 治理文档 | CC BY 4.0 |

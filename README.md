# nmllang/.github

[简体中文](README.zh-CN.md) | English

Official home of the NML (Numerical Modeling Language) open-source organization, and the repository for organization-wide governance files.

NML was initiated and is sponsored by NewtonRank (理秩科技). The language standard and open-source ecosystem are hosted under the [`nmllang`](https://github.com/nmllang) organization on GitHub. The organization is kept fully separate from closed-source commercial development at the platform level and focuses on the language specification and an open toolchain.

## Official sites

| Site | Address | Description |
| --- | --- | --- |
| Language portal | <https://nml-lang.org> | Bilingual introduction, examples, and tool information |
| Specification site | <https://spec.nml-lang.org> | v0.5 draft, pending release |
| Book site | In preparation | NML Theory and Practice |
| Benchmark site | In preparation | Benchmark suite |

## Purpose of this repository

This repository corresponds to `github.com/nmllang/.github` and **contains only organization-level governance files**, no source code or site content. It includes:

- [`CONTRIBUTING.md`](CONTRIBUTING.md): branch naming, pull request workflow, commit conventions, and required CI checks
- [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md): contributor code of conduct
- [`SECURITY.md`](SECURITY.md): security vulnerability disclosure process
- [`CODEOWNERS`](CODEOWNERS): organization-level code owners
- [`ISSUE_TEMPLATE/`](ISSUE_TEMPLATE/): default issue templates and configuration
- [`pull_request_template.md`](pull_request_template.md): default pull request template
- [`labeler.yml`](labeler.yml) and [`.github/workflows/labeler.yml`](.github/workflows/labeler.yml): automatic PR labeling

By GitHub convention, the community health files at the root of this repository serve as the defaults for all repositories under the `nmllang` organization. Source code, documentation, and sites for each project live in their respective independent repositories.

## Contact

- Community email: <nml@newtonrank.com>
- To report a security issue, follow the private disclosure process in [`SECURITY.md`](SECURITY.md); please do not open a public issue.

## License

Copyright (c) 2026 NewtonRank (理秩科技). Organization governance documents in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE).

License index for the `nmllang` organization:

| Repository | Content | License |
| --- | --- | --- |
| `nml-spec`, `nml-book` | Specification and book text | CC BY 4.0 |
| `nml-spec/scripts`, `nml-book/scripts` | Tooling and scripts | Apache-2.0 |
| `nml-site-kit`, `nmllang.github.io` | Code, scripts, and templates | Apache-2.0 |
| `.github` | Governance documents | CC BY 4.0 |

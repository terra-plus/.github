<p align="center">
  <a href="https://github.com/terra-plus/terraplus">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/banner-dark.svg">
      <img src="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/banner-light.svg" alt="Terra+: Infrastructure as Code, simplified." width="680">
    </picture>
  </a>
</p>

<p align="center">
  <b>Independent company building open-source tools that make Terraform easier to write.</b>
</p>

<p align="center">
  <a href="https://github.com/terra-plus/terraplus#quick-start"><img src="https://img.shields.io/badge/terraplus-get%20started-19C0FF?style=for-the-badge&logo=terraform&logoColor=white" alt="terraplus: get started"></a>
  <a href="https://github.com/terra-plus/terraplus/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/contributing-guide-14B8A6?style=for-the-badge" alt="contributing: guide"></a>
  <a href="https://github.com/terra-plus/.github/blob/main/SECURITY.md"><img src="https://img.shields.io/badge/security-policy-DC2626?style=for-the-badge" alt="security: policy"></a>
  <a href="https://github.com/terra-plus/terraplus/pulls"><img src="https://img.shields.io/badge/pull%20requests-open-1450D2?style=for-the-badge&logo=github&logoColor=white" alt="pull requests: open"></a>
  <a href="https://github.com/terra-plus/terraplus/issues"><img src="https://img.shields.io/badge/issues-open-1450D2?style=for-the-badge&logo=github&logoColor=white" alt="issues: open"></a>
</p>

> [!IMPORTANT]
> **Early version:** `terraplus` already works with any provider in the Terraform Registry, but commands can still change
> before 1.0. Follow the [**roadmap**](https://github.com/terra-plus/terraplus/blob/main/ROADMAP.md) to see what comes next.

## See it work

Pick a provider, pick the resources, fill in the fields. `terraplus` writes plain Terraform code and validates it before
creating a file.

<p align="center">
  <img src="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/terminal.svg" alt="terraplus new: search and select a provider, then get validated Terraform files" width="860">
</p>

## Entry points

| Where | What you find |
| --- | --- |
| [`terraplus`](https://github.com/terra-plus/terraplus) | CLI to create Terraform modules and resources, guided or from scripts |
| [`docs`](https://github.com/terra-plus/terraplus/tree/main/docs) | Specification, architecture, decisions and development guides |
| [`roadmap`](https://github.com/terra-plus/terraplus/blob/main/ROADMAP.md) | What is done and what is next, including an MCP server for AI assistants *(planned)* |
| [`.github`](https://github.com/terra-plus/.github) | This page and the security policy shared by all repositories |

## Principles

1. **Any provider:** every feature works from the provider's own schema, not only for one cloud.
2. **Your code stays yours:** plain HCL, no lock-in. Existing files are never changed.
3. **Safe by design:** the tools never run `plan` or `apply`, never read your state, and have no telemetry.
4. **Secrets stay out:** sensitive fields only accept variables and references, never the value.
5. **Open to everyone:** Apache 2.0, with changes made in public through pull requests. See
   [`CONTRIBUTING.md`](https://github.com/terra-plus/terraplus/blob/main/CONTRIBUTING.md).

<br>

<p align="center">
  <img src="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/logo.svg" alt="Terra+" width="56"><br>
  <sub><b>Terra+</b> is independent and not affiliated with HashiCorp. Terraform is a trademark of HashiCorp.</sub>
</p>

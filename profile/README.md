<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/banner-dark.svg">
    <img src="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/banner-light.svg" alt="Terra+: Infrastructure as Code, simplified." width="680">
  </picture>
</p>

<p align="center">
  <b>Open-source tools that make Terraform easier to write.</b>
</p>

<p align="center">
  <a href="https://github.com/terra-plus/terraplus#quick-start">Get started</a>&nbsp;·&nbsp;
  <a href="https://github.com/terra-plus/terraplus/blob/main/ROADMAP.md">Roadmap</a>&nbsp;·&nbsp;
  <a href="https://github.com/terra-plus/terraplus/issues">Issues</a>&nbsp;·&nbsp;
  <a href="https://github.com/terra-plus/terraplus/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="https://github.com/terra-plus/terraplus/actions/workflows/ci.yml"><img src="https://github.com/terra-plus/terraplus/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <img src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white" alt="Written in Go">
  <img src="https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white" alt="For Terraform">
  <img src="https://img.shields.io/badge/license-Apache--2.0-0284C7" alt="License: Apache 2.0">
</p>

## terraplus

Pick a provider, pick the resources, fill in the fields. [`terraplus`](https://github.com/terra-plus/terraplus) writes
plain Terraform code and validates it before creating a file.

<p align="center">
  <img src="https://raw.githubusercontent.com/terra-plus/.github/main/profile/assets/terminal.svg" alt="terraplus new: search and select a provider, then get validated Terraform files" width="860">
</p>

- **Any provider.** Works from the schema of every provider in the Terraform Registry: AWS, Cloudflare, Kubernetes, Helm…
- **Docs where you type.** Read each field's documentation, for the exact version you use, without leaving the terminal.
- **Your code stays yours.** Plain HCL, no lock-in. Existing files are never changed.
- **Safe by design.** It never runs `plan` or `apply`, never reads your state, and has no telemetry.

## Projects

| Project | What it is | Status |
| --- | --- | --- |
| [**terraplus**](https://github.com/terra-plus/terraplus) | CLI to create Terraform modules and resources, guided or from scripts | Early version, build from source |
| **MCP server** | The same rules, for AI assistants | Planned |

## Take part

Ideas, bug reports and pull requests are welcome. Start with the
[contributing guide](https://github.com/terra-plus/terraplus/blob/main/CONTRIBUTING.md), or
[open an issue](https://github.com/terra-plus/terraplus/issues/new/choose) to tell us what slows you down in Terraform.

<sub>Terra+ is an independent project, not affiliated with HashiCorp. Terraform is a trademark of HashiCorp.</sub>

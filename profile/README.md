<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/.github/assets/github-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="/.github/assets/github-light.png">
  <img alt="Building open source data infrastructure for the context era. For data engineers, by data engineers. www.getgalaxy.io" src="/main-light.png">
</picture>

## Welcome to Galaxy!

We're building open source data infrastructure for the context era. Turn fragmented data spread across your organization into shared understanding.

Visit [our website](https://www.getgalaxy.io?utm_source=github) to learn more, or explore our open-source projects below.

### Projects

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/galaxy-io/filament">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/galaxy-io/filament/main/.github/assets/filament-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/galaxy-io/filament/main/.github/assets/filament-light.svg">
  <img alt="Filament" src="https://raw.githubusercontent.com/galaxy-io/filament/main/.github/assets/filament-light.svg" width="220">
</picture>
</a>

**Pluggable data replication with checkpointing, batching, and integrity events.**

Filament moves data from sources to sinks using full, incremental, or change data capture replication. It keeps progress durable, verifies batches on both sides of a write, and resumes runs from their checkpoints.

[Repository](https://github.com/galaxy-io/filament) · [Documentation](https://filament.getgalaxy.io) · [Releases](https://github.com/galaxy-io/filament/releases)

</td>
<td width="50%" valign="top">

<a href="https://github.com/galaxy-io/alchemy">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/galaxy-io/alchemy/main/.github/assets/alchemy-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/galaxy-io/alchemy/main/.github/assets/alchemy-light.svg">
  <img alt="Alchemy" src="https://raw.githubusercontent.com/galaxy-io/alchemy/main/.github/assets/alchemy-light.svg" width="220">
</picture>
</a>

**A runtime for fast, isolated, strongly typed compute functions.**

Alchemy runs each invocation in a Firecracker microVM, checks every input and output against the function's contract, and records every call. A function is an OCI image or Python, TypeScript, Go or Rust source, plus a contract.

[Repository](https://github.com/galaxy-io/alchemy) · [Documentation](https://alchemy.getgalaxy.io) · [Releases](https://github.com/galaxy-io/alchemy/releases)

</td>
</tr>
</table>

### Developer tooling

Tools we built along the way and keep maintained:

- [tempo](https://github.com/galaxy-io/tempo) - Keyboard-driven terminal client for inspecting and controlling Temporal workflows
- [gnat](https://github.com/galaxy-io/gnat) - Keyboard-driven terminal client for managing and monitoring NATS JetStream
- [sparktop](https://github.com/galaxy-io/sparktop) - Live per-node GPU, host, and vLLM stats for DGX Spark clusters, in your terminal

Everything installs through our [Homebrew tap](https://github.com/galaxy-io/homebrew-tap).

### Community

Questions or ideas? [Join us on Slack](https://join.slack.com/t/galaxy-io-community/shared_invite/zt-45qln0zg5-9CTvKVXugvh3sEhpD6KzJQ).

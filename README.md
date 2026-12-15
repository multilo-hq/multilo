# Multilo

Multilo is a desktop workspace for research and writing. You write in your own Word, Markdown and LaTeX files, keep your papers in a library, and work with AI agents that read your project, find and check sources, cite as you write and edit your document in front of you.

**[Download Multilo](https://www.multilo.com/download)** · [Documentation](https://docs.multilo.com/) · [Changelog](CHANGELOG.md) · [Releases](https://github.com/multilo-hq/multilo/releases) · [Forum](https://www.multilo.com/forum)

This repository is where Multilo's release notes are published (in [CHANGELOG.md](CHANGELOG.md) and as a [release](https://github.com/multilo-hq/multilo/releases) for each version) and where you can report bugs and ask for features. The app's source code is not in this repository.

## Get started

1. Download Multilo for macOS 13 or later (Apple Silicon or Intel) or for Windows 10 or 11 (x64 or ARM64) from [multilo.com/download](https://www.multilo.com/download).
2. Open it and sign in. Your projects stay as ordinary folders on your computer.
3. Follow the [quickstart](https://docs.multilo.com/get-started/quickstart).

On a Mac you can also install it with [Homebrew](https://brew.sh):

```bash
brew trust multilo-hq/tap
brew install --cask multilo-hq/tap/multilo
```

Homebrew asks you to trust a tap once before it installs from it.

Multilo updates itself. You can choose the **Stable** or **Beta** release channel in **Settings → General → Software updates**.

## Plugins, skills and extensions

- **Plugins** bundle skills, commands, agents, hooks and MCP servers. Multilo's official marketplace is [multilo-hq/plugins](https://github.com/multilo-hq/plugins); see [Plugins](https://docs.multilo.com/extensions/plugins).
- **Skills** teach the agents a way of working. The skills built into Multilo are published in [multilo-hq/skills](https://github.com/multilo-hq/skills); see [Skills](https://docs.multilo.com/skills/overview).
- **Extensions** add editors, views and commands through the `multilo` API. The type definitions are in [multilo-hq/extension-api](https://github.com/multilo-hq/extension-api); see [Building an extension](https://docs.multilo.com/extensions/building).

## Reporting bugs

Open an issue in this repository: [report a bug](https://github.com/multilo-hq/multilo/issues/new?template=bug_report.yml) or [suggest a feature](https://github.com/multilo-hq/multilo/issues/new?template=feature_request.yml). You can also use **Send feedback** in the app.

Issues here are public. Don't include unpublished work, personal data or account details. For account, billing or sign-in problems, contact [support](https://support.multilo.com/).

To report a security vulnerability, don't open an issue: see [SECURITY.md](SECURITY.md).

## Data and privacy

Your documents and library stay on your computer. When you ask an agent to do something, the part of your work that the request needs is sent to the AI model you chose. See [Data usage](https://docs.multilo.com/install/data-usage), [Security](https://docs.multilo.com/install/security) and the [Privacy Policy](https://www.multilo.com/privacy).

## License

© InTuto4u LLC. All rights reserved. See [LICENSE.md](LICENSE.md).

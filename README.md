# Project Template

A repository template for my projects.

## Getting Started

After creating the repository from this template, complete the following before starting the development of your new project:

1. Clone this repo by running this command: `git clone https://github.com/you/your-repository --recurse-submodules`.
2. Fulfill the requirements below.
3. Replace the placeholders below.

### Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/)

When using Nuitka as the build backend:

1. Install C++ Build Tools via the [Visual Studio Community Installer](https://visualstudio.microsoft.com/downloads/)
2. [scripts/build.py:19](./scripts/build.py#L19) - replace `CxFreezeBackend` by `NuitkaBackend` and update the import statement
3. Run the following from the project root to replace the cx_Freeze dependency by Nuitka:
    `uv remove --dev cx_freeze && uv add --dev nuitka`

### These are some placeholders you should replace:

- [ ] [LICENSE:1](./LICENSE) & [src/ui/main_window.py:128](./src/ui/main_window.py#L128) - add your desired license
- [ ] [src/core/config/app_config.py:26-35](./src/core/config/app_config.py#L26-36)
- [ ] [src/ui/menubar.py:37](./src/ui/menubar.py#L37)
- [ ] [src/ui/menubar.py:41](./src/ui/menubar.py#L41)
- [ ] [src/ui/menubar.py:45](./src/ui/menubar.py#L45)
- [ ] [src/ui/main_window.py:36](./src/ui/main_window.py#L36)
- [ ] [src/app.py:26](./src/app.py#L26)
- [ ] [Optional] [src/app.py:86-100](./src/app.py#L86-100) - only change if you maintain a `Changelog.md` file and an `update.json` file like the following in your repository:
  ```json
  {
      "version": "0.0.1",  // This is the latest version of your project
      "download_url": "https://github.com/you/your-repository/releases"  // Replace this by the actual download URL
  }
  ```
- [ ] [scripts/build.py:47](./scripts/build.py#L47)
- [ ] [pyproject.toml:2-6](./pyproject.toml#L2-7)
- [ ] [Optional] When using PyCharm: rename [.idea/project-template.iml](./.idea/project-template.iml) to the project name from `pyproject.toml` and replace all occurrences of `project-template` in [.idea/](./.idea/) accordingly

# Licensing

This repository template itself is licensed under the [MIT License](https://opensource.org/license/mit) - Copyright (c) 2025 Cutleast

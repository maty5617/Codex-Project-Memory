<p align="center">
  <img src="assets/cover.svg" width="100%" alt="Project Memory · 同一个项目，新对话也记得上次的决定。">
</p>

<p align="center">
  <img src="assets/version.svg" alt="版本 v2.3.0">
  <img src="assets/windows.svg" alt="Windows x64">
  <img src="assets/storage.svg" alt="按项目本地存储">
</p>

<p align="center">
  <a href="https://github.com/maty5617/Codex-Project-Memory/releases/download/v2.3.0/ProjectMemory-2.3.0-Windows-x64.zip"><strong>下载 Windows x64 版 · 98.2 MiB</strong></a>　 ·　 <a href="#install">安装指南</a>　 ·　 <a href="#try">试一试</a>　 ·　 <a href="#privacy">隐私与权限</a>
</p>

**Project Memory** 是一款为 Codex 开发的第三方 Windows 插件。它把项目里的关键决定、参数和待办整理成简短的记忆。下次在同一文件夹里新建对话，发出第一条消息时，Codex 就能读到已保存的核心摘要。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dark.png">
  <img src="assets/light.png" width="100%" alt="三栏工作区，左侧选择项目，中间筛选记忆，右侧核对来源和决策演变">
</picture>

<p align="center"><sub>演示项目 · 选中一条记忆，就能在右边查看来源和修改记录。</sub></p>

## 哪些内容会带到下一次对话？

| 你在项目里做的事 | 插件怎么处理 |
| --- | --- |
| **确定长期决定** | 开启后，模型会判断哪些变化值得保存。重要结论可以明确要求记录，并在管理中心核对。 |
| **更正旧决定** | 已打开的其他对话会在下一次发消息时收到更新。优先同步差异，记忆未变时跳过重复注入。 |
| **整理旧聊天** | 在「历史对话」勾选需要的内容，先看预算，再审核候选。后续可只处理新增内容。 |
| **切换项目** | 每个项目独立设置开启、只读或关闭。按 `Ctrl + K` 可在管理中心搜索已开启和只读项目的记忆。 |

<a name="install"></a>

## 安装指南

适用于 **Windows x64 原生环境**。需要能打开本地项目、支持本地插件和 Hooks 的 Codex，以及你自己的账号。包内带有独立的 Python 环境和运行依赖，无需另装 Python 或编译器。

1. **下载并解压。** 在 [Releases](https://github.com/maty5617/Codex-Project-Memory/releases) 的 Assets 中选择 `ProjectMemory-2.3.0-Windows-x64.zip`，右键选择「全部解压」。请避开 GitHub 自动生成的 Source code 压缩包。
2. **安装插件。** 确认文件来源后，双击 `01-Install.cmd`。看到「安装成功」后，保存工作并完全退出、重开 Codex。
3. **审核两条钩子。** 在「设置 → Hooks」找到 `project-memory@personal-memory`。确认命令使用本机安装目录中的 Python，脚本路径以 `project-memory/2.3.0/hooks/bridge.py` 结尾，再分别信任并启用 `SessionStart` 和 `UserPromptSubmit`。
4. **检测安装。** 双击 `02-Check.cmd`。两条钩子均应显示 `trusted`，启用和路径匹配均为 `True`。
5. **开启一个项目。** 双击桌面的 **Project Memory**，按路径找到项目，选择「已开启」。列表里没有时，点「添加项目」并选择项目根目录。

包内的 `00-Guide.pdf` 和 `00-Guide.html` 含完整图文教程。首次安装、从旧版升级或需要联网安装桌面应用时，请先看 `00-先读我.txt`。

<details>
<summary><strong>核对 Windows 安装包的 SHA-256</strong></summary>

在下载目录打开 PowerShell，运行以下命令，对比输出与下方校验值。

```powershell
Get-FileHash .\ProjectMemory-2.3.0-Windows-x64.zip -Algorithm SHA256
```

```text
ba287dede2f7ac7f5d2e63b468e13d4409c42c6a5686ee792f050026e95d4a38
```

</details>

<a name="try"></a>

## 用两个对话试一试

在一个开启记忆的练习项目里，把下面第一句话发给 **对话 A**。

> 本项目的测试场地正式确定为青禾站 27 号台，后续所有测试都使用这个场地。

等 A 回复，在管理中心刷新，确认「核心摘要」里有这条决定。然后在同一项目新建 **对话 B**，发送下面的问题。

> 只根据收到的项目摘要回答，测试场地在哪里？不知道就说未知。不要查文件或调用工具。

预期答案是 **青禾站 27 号台**。还可以回到 A，把场地改成「松岩站 42 号台」。确认条目已更新后，在原来的 B 再问一次，看看答案是否随之改变。

## 工作区与配色

在左下角打开 **外观与配色**，可切换浅色、深色或跟随系统。选择六种预设色之一，或用取色器、HEX 色值和渐变滑块微调。预览满意后点「保存设置」。

| 深色工作区 | 自定义主题色 |
| :---: | :---: |
| [![深色工作区](assets/dark.png)](assets/dark.png) | [![主题色选择与渐变预览](assets/appearance.png)](assets/appearance.png) |

<a name="privacy"></a>

## 隐私与权限

- **本机保存。** 项目记忆以明文保存在项目的 `.project-memory` 文件夹中。分享项目或备份到云端前，请核对这个目录。不要保存密码或密钥。
- **模型会收到什么？** 自动载入会把摘要或变更加入模型上下文。历史蒸馏和智能去重会向当前登录的 Codex 模型发送选中的相关内容，并消耗额度。处理前请检查预览。
- **随时停用。** 「只读」仍会载入摘要。「已关闭」停止后续共享，保留已有文件。已出现在当前对话里的内容无法撤回，必要时请另开对话。

## 常见问题

<details>
<summary><strong>每个对话都要手动蒸馏吗？</strong></summary>

日常使用无需逐个发指令。自动记录依赖模型判断。如果重要事实没有写入，可以直接说「请用项目记忆插件保存刚才的决定，并告诉我记忆版本」。安装前的聊天可在「历史对话」中集中选择和审核。

</details>

<details>
<summary><strong>为什么新对话没收到某条记忆？</strong></summary>

检查 A 和 B 是否使用同一项目根目录，并确认项目为「已开启」或「只读」。如果条目存在但没有进入核心摘要，尝试固定该条目或调整摘要容量。再运行 `02-Check.cmd`。若显示 `modified`，请先核对更新来源和命令，再决定是否重新信任。

</details>

<details>
<summary><strong>如何迁移或卸载？</strong></summary>

迁移条目可使用「维护与用量 → 导出记忆」，并在目标项目导入。完整备份请先停止写入，再复制项目的 `.project-memory` 目录。卸载时关闭管理中心，双击 `03-Uninstall.cmd`，核对提示后输入 `YES`。项目记忆和个人设置会保留。

</details>

## 版本记录

- **v2.3.0**　加入三栏工作区、跨项目搜索、深色模式与自定义配色。
- **v2.2.0**　支持历史对话集中整理、增量蒸馏、预算预览和逐条审核。
- **v2.1.0**　提供项目总览、记忆开关与新项目默认设置。

---

本仓库提供使用说明和 Windows 编译版下载。核心模块以 `.pyd` 形式分发，安装、检测和启动脚本可查看。第三方组件的许可与来源见安装包内的 `licenses` 目录。

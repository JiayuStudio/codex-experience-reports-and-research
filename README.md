# Codex 体验报告与研究

> **许可｜MIT License**
> 本项目由 JIAYU STUDIO 原创且有权授权的内容采用 [标准 MIT 许可](LICENSE)。第三方代码、资源及商标继续适用各自原有的权利和许可。

**Codex Experience Reports and Research** · [中文报告](reports/001-computer-history/zh-CN.md) · [English report](reports/001-computer-history/en.md)

记录使用 Codex 时遇到的实际问题。每份报告把现场观察、可能原因和已验证的解决方法分开，提供能在测试环境中重复的检查步骤。

Independent field reports on Codex. Each case separates observations from hypotheses and includes a tested workaround, its trade-offs and a way to check the result.

## 001　Logic Pro 菜单消失，访达改名中断

开启电脑历史记录时，ChromaVerb 的 Predelay 菜单刚展开就消失。三次观察中，键盘焦点始终指向 Logic Pro。访达的文件名编辑也会中断。

**现场有效的处理办法**　打开「设置 → 电脑历史记录 → 权限」，把 Logic Pro 和访达加入排除列表。两项操作随即恢复，无需重启。其他已允许的应用仍可记录。这两个应用的新操作将不再进入电脑历史记录。

[查看中文报告与回退步骤 →](reports/001-computer-history/zh-CN.md)

## 001　Logic Pro menus disappear and Finder renaming is interrupted

With Computer History enabled, the ChromaVerb Predelay menu disappeared almost immediately. Keyboard focus stayed with Logic Pro across three observations. Filename editing in Finder was also interrupted.

**What worked**　In **Settings → Computer history → Permissions**, exclude Logic Pro and Finder. Both workflows recovered without a restart. Other eligible apps continued to contribute to history. New activity in the two excluded apps will be omitted.

[Read the English report and rollback steps →](reports/001-computer-history/en.md)

---

[上游反馈 · Upstream issue #69522](https://github.com/openai/codex/issues/69522)　·　[官方权限说明 · Computer History permissions](https://learn.chatgpt.com/docs/customization/computer-history)

独立研究，已移除个人和设备标识。报告仅保留复核所需的操作步骤、时间差和观察结果。

Independent research. Reports use relative timings and omit personal identifiers, raw logs and recordings.

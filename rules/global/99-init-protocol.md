# 项目初始化（/init）协议

## 文档结构

- 项目级指令统一只维护根路径的 **`AGENTS.md`**（写全部正文：项目简介、常用命令、架构概览、约定 + 注入的平台规则），跨工具共享（Claude Code / Codex / Antigravity / OpenCode / DeepSeek Harness / Pi / Oh-My-Pi 均原生加载）。
- 已有 `AGENTS.md` 的项目直接更新它；若项目仅有 `CLAUDE.md`，建议将内容迁移至 `AGENTS.md` 后删除 `CLAUDE.md`（避免 Claude Code 优先读取旧 `CLAUDE.md` 而忽略 `AGENTS.md`）。

## 平台规则注入

按下表识别主平台（可命中多个），把对应源文件**完整内容 inline** 追加到项目根 `AGENTS.md`，多个之间用 `---` 分隔。

| 平台 | 触发条件 | 源文件 |
|---|---|---|
| Flutter | `pubspec.yaml` 含 `flutter:` | `${AI_RULES_REPO}/rules/lang/flutter.md` |
| iOS App | `*.xcodeproj` / `*.xcworkspace` / `Podfile` | `${AI_RULES_REPO}/rules/lang/swift.md` |
| Android | `build.gradle*` / `settings.gradle*` 且有 `android/` 目录或 `applicationId` | `${AI_RULES_REPO}/rules/lang/android.md` |

不要识别为目标平台：

- 仅有 `Package.swift` 无 `*.xcodeproj` → Swift Package，不注入 iOS 规则。
- Flutter 项目自带的 `ios/` / `android/` → 已被 Flutter 覆盖，不额外注入（除非用户明确要做原生定制）。

无法识别时直接询问用户，不要猜。

> 用 inline 而非 `@import`：各工具对 `@filepath` 支持不一致，inline 保证项目自给自足；代价是规则更新后需重跑 `/init`。

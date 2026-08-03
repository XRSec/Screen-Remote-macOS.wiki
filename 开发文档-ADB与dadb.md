# ADB 与 dadb

[English](ADB-and-dadb)

## 边界

`external/dadb` 是 ADB transport、认证、stream、forward、remote helper 和可复用设备操作的共享基础。macOS 应用负责 Swift concurrency 适配、应用状态、窗口、UI 以及 scrcpy 专属的媒体/会话编排。若操作属于 dadb 的稳定 helper 协议，不要在两个平台应用中重复增长 shell 查询和文本 parser。

## 当前 helper 链路

Xcode target 构建 `external/dadb:dadb-helper:dexJar`，打包 `dadb-helper.jar` 及其许可证；`DADBHelperRuntime.swift` 通过配置的 ADB executable 校验/部署 JAR 到 `/data/local/tmp/dadb-helper.jar`，随后通过 `app_process` 调用 helper main class。

设备信息页面调用 `dadb.helper.ManagementSnapshotMain device`，并期望 `DADB_MANAGEMENT\tDEVICE`，后接 `D\t<wireName>\t<base64 value>\t<base64 error>` 记录。缺少 vendor 字段不是致命错误：保留英文诊断详情、隐藏空 UI 行并渲染其余信息。

## 新操作规则

- UI 不直接拥有 `Process` 生命周期或解析大型 shell 输出；可复用 transport 应进入 ADB service/helper 边界。
- 复用现有 helper runtime，不要打包第二个 JAR 或发明第二个远端路径。
- 应用、helper、协议、事件和诊断细节只使用英文。将安全摘要转换为本地化用户可见文本；不要把原始 helper 详情泄露到 UI。
- 直接终端 ADB 仅用于允许的诊断。除非任务明确涉及部署，否则应用 helper 的部署由 app runtime 管理。

## 验证

检查 ADB 不可用、认证/连接失败、超时、断开、helper 记录损坏和部分设备数据。ADB/会话行为变更时，对照 Android 实现与 dadb 的语义，而不是逐行翻译 JVM 实现。

# macOS 兼容性

[English](macOS-Compatibility)

## 基线

部署版本是 **macOS 11.0**。不要为了消除 availability error 而提高版本。在 macOS 12 及更高版本中，若新实现能改进产品则使用它，同时提供范围明确的 macOS 11 fallback，保持核心数据和交互语义。

## 当前兼容性层

`Screen-Remote/MacOSCompatibility.swift` 集中当前 wrapper：窗口尺寸 bridge、app-aware 运行时本地化、兼容的 background/overlay helper、text selection 和 monospaced digit fallback、以及 `URLSession` download fallback。`if #available` 和视觉替代方案应继续位于此兼容性层，不要散落在 feature view 中。

## 新 API 规则

1. 集成前检查 API 的 macOS availability。
2. 在相关 wrapper 附近新增或扩展具名 compatibility wrapper。
3. 功能代码使用统一 wrapper。
4. 编译/检查 macOS 11 路径和当前 SDK 路径。

macOS 11 不得缺失核心功能；允许适度的视觉差异。原生 SwiftUI/AppKit 集成属于应用，不属于 Android 或 dadb 代码。

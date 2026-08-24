# 原生 scrcpy 会话

[English](Native-scrcpy-Session)

## 当前契约

`NativeScrcpySession.swift` 负责应用托管的主屏幕链路，并使用**官方、未修改的 scrcpy 4.1 server**。`scrcpy-mask` 仅是行为/参考项目；其 server 扩展不属于本协议。项目通过 `scripts/prepare-scrcpy-server.sh` 打包经校验的 server 资源；资源缺失时只下载官方 v4.1 release，校验和不匹配会被拒绝。

## 生命周期与 socket 顺序

1. 解析并 SHA-256 校验打包的 server JAR。
2. 推送到 `/data/local/tmp/scrcpy-server.jar`，创建 ADB forward，并以版本 `4.1` 启动 `com.genymobile.scrcpy.Server`。
3. **串行**连接 socket：`video -> optional audio -> control`。socket 角色依赖 accept 顺序，因此绝不能并行连接。
4. 从 video 读取设备 metadata，在媒体会话整个生命周期内保留 ADB forward，然后消费媒体；停止或失败时关闭 socket/process/decoder 并移除 forward。

## 编解码能力检测与选择页面

远端编码器与本机解码器是两组不同的能力，不能混成同一份列表：

- **视频/音频编码器页面**会在进入检测状态或执行任何 ADB 命令**之前**，按当前会话直接配置的 USB、TCP/IP 和 mDNS serial 逐一读取缓存；命中后立即展示列表。未命中时，页面才解析当前活动 ADB target，并按解析得到的 serial 再检查一次；仍未命中才通过 scrcpy `list_encoders=true` 查询已连接的 Android 设备。刷新按钮会明确绕过两次缓存检查。查询成功后会替换对应媒体类型，并同时关联解析后的 target 与该会话的所有已配置连接地址，因此切换连接方式不会造成重复探测。页面保留显式的**默认**选项和自定义编码器名称，然后展示设备上检测到的编码器。搜索会匹配编码器名称、格式显示名和 MIME 类型；打开页面时不会自动激活搜索框。
- 设备报告后，视频编码格式按 **H264、H265、AV1、VP8、VP9** 分类；音频按 **OPUS、AAC、FLAC、RAW** 分类。格式筛选项从实际检测结果生成，不使用固定白名单隐藏设备已经报告的编码器。
- **视频/音频解码器页面**描述的是当前 Mac，而不是 Android 设备。能力列表连同 macOS 运行时签名一起持久化；签名仍有效时直接复用，刷新会绕过并覆盖缓存。页面提供搜索、初始值为**全部**的格式菜单，以及硬件/软件筛选；视频页面还可按低延迟、VideoToolbox 和 FFmpeg 路径筛选。菜单控件宽度适应当前标签，打开解码器页面时也不会激活搜索框。
- 视频解码器列表覆盖 H264、H265、AV1、VP8 和 VP9，使本机能力与待接入路径都保持可见。H264 和 H265 是可选择的原生 VideoToolbox 路径；AV1、VP8 和 VP9 在相应的原生或 FFmpeg 会话路径实现前保持清晰可读，但不可选择。
- 音频解码器会在运行时从 Core Audio 枚举 OPUS、AAC 和 FLAC 组件，并加入 RAW 非压缩回退；它不是只有一个硬编码解码器条目。

四个编解码选择器统一参考视频解码器页面结构：使用相同的标题栏、图标刷新操作、**完成**操作、12 point 区段节奏，以及受可见视口约束且左右各保留 18 point 的正文。编码器独有的自定义输入仍作为功能差异保留；其宽度会在 140 至 300 point 之间自适应，不再反向撑宽 sheet。搜索和筛选控件可以在紧凑 sheet 中压缩，但不得吃掉正文外侧留白。

界面刻意不提供装饰性的解码器**测试**按钮。真正的测试必须包含有效编码样本、解码器创建、输出校验和错误报告；只刷新能力枚举不能称为解码测试。

持久化缓存位于 `~/Library/Application Support/Screen Remote/codec-capabilities.json`。正常启动与 Xcode **Run** 都继承用户 Home，因此共用这一个文件；重新构建应用不会清空它。`SCREEN_REMOTE_CODEC_CACHE_DIRECTORY` 是显式的测试覆盖项，不是 Xcode 专用缓存。远端条目按解析后的设备 serial 及其已配置连接别名隔离。原生会话启动时可以复用完整的远端缓存，但编解码配对仍会校验远端编码器与本机已实现解码路径是否兼容；缓存能力不得覆盖协商得到的流 metadata。

## 编解码配对与回退规则

原生会话会把格式、远端编码器和兼容的本机解码器作为一个组合进行选择：

- 原生视频优先级为 **H265，然后 H264**。手动选择编码器或解码器会约束远端流格式；不兼容或不可用的组合会被忽略并自动重选。设备能力探测失败时，以 H264 和 server 默认编码器作为安全基线。
- 原生音频优先级为 **OPUS -> AAC -> FLAC -> RAW**；只有远端编码器与本机 Core Audio 解码器同时存在时才选择压缩格式。不兼容的手动组合会被忽略并自动重选。RAW 不向 server 传递音频编码器或压缩音频码率。
- 可执行 scrcpy 启动路径可以转发设备支持的 H264、H265、AV1、VP8 或 VP9 选择，但这不等于应用自有的原生解码器已经实现了全部五种格式。

## 当前媒体和 control 状态

已解析 video stream metadata、session header、configuration packet 和 media packet。H264 与 H265 Annex B 流通过 VideoToolbox 配置和解码，再发布到供 SwiftUI 使用的 `ScrcpyVideoSurface`。

`ScrcpyVideoSurface` 使用 `VTCreateCGImageFromCVPixelBuffer` 转换每个解码后的 `CVPixelBuffer`，再在主队列发布生成的 `CGImage`。不得恢复之前的 `CIContext.createCGImage` 路径：该路径会在 VideoToolbox callback queue 同步触发 Metal texture readback；启用 Xcode Metal API Validation 时，可能以 `EXC_BAD_ACCESS` 停在 `agxaAssertBufferIsValid`。直接显示 pixel buffer 的 display layer 可以避免逐帧转换为 `CGImage`，但该渲染路径尚未实现。

启用音频时，OPUS、AAC 和 FLAC 的 configuration packet 会转换成 `AudioConverter` 所需的 Core Audio cookie；解码后的双声道 PCM 会排队播放。RAW packet 携带未压缩 PCM，不经过压缩解码，直接进入播放链路。renderer 会应用所选音量。

control socket 在整个会话中保持连接。当前原生路由层已使用官方 scrcpy control 协议序列化键盘 keycode 与 UTF-8 文本、鼠标与触控输入、保留阶段的滚轮事件、剪贴板读取/写入消息以及启动应用请求。未在此列出的 control message 类型仍不完整，不得描述为已经全部完成。

应用专属 virtual-display 启动目前仍临时依赖可执行 scrcpy；尚未进入与主会话相同的 native pipeline。

## 目标拆分

继续把 `NativeScrcpySession` 收敛为只负责编排。协议消息/header 保持在 `Services/Scrcpy/Protocol`，部署/forward/server process 保持在 `Session`，VideoToolbox 解码保持在 `Video`；把当前仍内嵌的音频 renderer 移至 `Audio`，把触控以及后续输入/control routing 与坐标映射移至 `Control`。状态机应拥有取消、重连、超时和清理转换。

## 回归检查

验证 server 校验和和资源复制、push/forward/start 失败路径、音频开关下的强制顺序、metadata 失败、video 关闭、取消清理和英文诊断详情。还应通过以下命令验证编码器列表解析、alias 处理、硬件优先、不兼容组合回退、探测失败后的 H264 回退、音频优先级和 RAW 回退：

```bash
swiftc -parse-as-library \
  Screen-Remote/Services/Scrcpy/Session/ScrcpySessionConfiguration.swift \
  scripts/check-codec-selection.swift \
  -o /tmp/check-codec-selection && /tmp/check-codec-selection
```

媒体链路改动后同时执行常规 Xcode build 与静态分析。启用 Xcode Metal API Validation，分别验证 H264 与 H265 的首帧和持续播放；decoder callback stack 不得再进入 Core Image、`MTLDebugTexture` 或 AGX texture-readback 路径。音频播放和触控路由必须继续遵守顺序连接契约以及官方协议兼容性。

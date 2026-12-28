# 野帧视频转换器 · YeFrame Video Converter

野帧是一款免费下载的 Windows 视频转换工具。下载单个 EXE，双击即可使用，不用手动解压或另装 FFmpeg。「视频转换」和「DVD/ISO」分成两个页面。

## 功能介绍

- **从 DVD/ISO 转出 MP4。** 在未加密的 DVD 或 ISO 中选择要保留的标题，可以直接转成 MP4，不用先提取 VOB。隔行画面可以自动反交错。只想保留原编码时可选「直封优先」；兼容时不重新编码，常见 MPEG‑2 DVD 直封为 MKV。
- **显卡或 CPU 编码。** 视频转码默认优先用显卡，支持 NVIDIA NVENC、AMD AMF 和 Intel QSV，不适用时可回退到 CPU。任务中显示实际编码器；符合条件时最多 4 条同时处理，并可按 GPU 实际占用自动调整并发。较长的单条视频在 NVIDIA 显卡下还会自动分段并行编码后无缝合并。
- **同步对比原视频与成片。** 两个画面共用一个进度条，拖动即可定位到同一位置对比。
- **格式、画质和体积。** 可以只换容器、不重编码，也支持按指定时间段转换、选择或提取音轨、烧录 SRT/ASS 字幕、保留 HDR 或转 SDR，以及手机和旧电视兼容预设。画质提供极速、高、标准、小体积、快速压缩、最小六档。
- **窗口与主题。** 窄窗口采用上下布局，宽屏或 4K 最大化时并列显示设置和任务队列。支持切换亮色、暗色并记住选择。
- **输出检查与故障报告。** 保存成片前会核验输出。失败时可预览并复制不含素材名称、路径或内容的故障报告，不会自动发送。
- **本机处理。** 转换不上传视频，也不覆盖原视频或已有同名输出。记录、待办和设置保存在本机，不做云同步；恢复待办不会自动开转。

## 1.3.29 更新

- 新增「极速」「快速压缩」「最小」画质档位。极速档为 NVIDIA 显卡优化编码参数，兼容的单条 AAC 音轨直接保留；最小档保留原分辨率、优先缩小体积。
- 较长的单条视频在 NVIDIA 显卡下自动拆成 2–4 段并行编码并无缝合并，保持音画同步；实测一条 28 分钟视频由约 170 秒缩短至约 104 秒。
- 符合条件的 NVIDIA 转码使用 CUDA 硬件解码，初始化失败时自动回退到 CPU 解码并保留 NVENC，任务中显示原因。
- 按显卡实际编码/解码占用自动调节并发路数（1–4 路），合适条件下最多 4 条任务同时处理。
- 状态栏显示 GPU 编码/解码占用、并行路数（或单视频分段数）与合计速度。
- 修正分段编码在音轨延迟等情形下的时间戳与起点对齐，避免音画不同步。

## 下载与兼容性

适用于 Windows 10/11 64 位，需要 Microsoft Edge WebView2 Runtime。在本仓库的 **Releases** 免费下载 Windows 单文件 EXE；只需下载 EXE，其他附件不是运行所必需的。程序未签名，请通过同版 `SHA256SUMS.txt` 校验下载来源和完整性。NVIDIA 和 AMD 已实机验证；Intel QSV 已支持，但还没有在 Intel 显卡上实测。DVD/ISO 仅支持未加密介质。

## FFmpeg 对应源码（免费下载，无需 GitHub 账号）

1.3.29 内置的 FFmpeg 和 ffprobe 与 1.3.21 **逐字节相同**，所以沿用同一份对应源码。下面是固定版本的直接下载地址：

- [源码第 1 卷](https://github.com/pallsy666/yeframe-video-converter/releases/download/v1.3.21/YeFrame-FFmpeg-8.1-Windows-Source-no-CSS.tar.part01)（1,342,177,280 字节）
  SHA-256：`99e8d4b6db2ad71465e9c11bd3d60dba5c46333c46d8e4db3ace7068da7e071c`
- [源码第 2 卷](https://github.com/pallsy666/yeframe-video-converter/releases/download/v1.3.21/YeFrame-FFmpeg-8.1-Windows-Source-no-CSS.tar.part02)（841,646,080 字节）
  SHA-256：`d510f6fc7a4b711040da37d209aa3858aa6ba7ce615b49de52aa4ec5e4b1fe1f`

两卷需一起下载。重组说明（READ-ME-source-parts.md）、分卷表（FFmpeg-source-parts.json）和校验/重组脚本（reassemble-source.py）在本版附件里；也可从[原对应源码附件页](https://github.com/pallsy666/yeframe-video-converter/releases/tag/v1.3.21)直接下载。校验文件 SHA256SUMS.txt 同时列出这两个由固定直链提供的源码分卷。

## 第三方组件

野帧用独立的 FFmpeg 和 ffprobe 程序处理媒体。随附 FFmpeg 使用 GPLv3；对应源码由版本固定的公开链接免费提供，构建说明和第三方许可可在 Windows 下载的 Release 获取。此次提供 Windows 下载，不公开野帧应用自身源码。


Nosub是一个字幕软件，以字幕编辑、调整为核心，支持离线语音识别，已经全面接入 LLM 大模型做字幕处理。

> 开发者愿景：让新手上字幕真正变得简单；

```
官网: https://www.nosub.cn

个人BLOG: https://www.nosub.net

Nosub QQ群：870178887（仅限字幕相关）
```

#### [软件下载](https://github.com/patui/Nosub/releases)

#### 演示视频

- [Nosub开发记录EP40 Nosub v4.4.0 中文一次成稿](https://www.bilibili.com/video/BV1zukazyEcy)
- [Nosub开发记录EP39 Nosub v4.3.2 适配国产Linux与Windows ARM](https://www.bilibili.com/video/BV1Y8si6REpZ)
- [Nosub开发记录EP38 Nosub v4.2.0 永久会员离线授权](https://www.bilibili.com/video/BV1JHxd6dEjL)
- [Nosub开发记录EP37 Nosub v4.0.4 修复Linux软件渲染黑屏](https://www.bilibili.com/video/BV1Zqpu6EEzj)
- [Nosub开发记录EP36 Nosub v4.0.0版本](https://www.bilibili.com/video/BV1JFHE6rEjC)
- [Nosub开发记录EP35 正式支持MCP](https://www.bilibili.com/video/BV1yJt66fEgA)
- [Nosub开发记录EP34 全平台支持AI字幕配音](https://www.bilibili.com/video/BV1r68B6sErs/)
- [Nosub开发记录EP33 原生支持双语字幕](https://www.bilibili.com/video/BV1TANA6iEJD)
- [Nosub开发记录EP32 LLM大模型翻译实测](https://www.bilibili.com/video/BV1DsV56bE8q)
- [Nosub开发记录EP31 正式支持Qwen3-ASR和Qwen3-ForcedAligner](https://www.bilibili.com/video/BV1shRMBiE8R)
- [Nosub中使用DeepSeek大模型做字幕校对](https://www.bilibili.com/video/BV1S8rDBFEFX)
- [Nosub中字幕校对支持原稿模式和批量操作](https://www.bilibili.com/video/BV1RMZLBLEr8)

#### 图文教程

- [在Nosub中使用ElevenLabs Scribe v2 在线ASR](https://nosub.net/posts/p/316)（新配置默认 Scribe v3，仍可选 v2）
- [Nosub中使用LLM大模型做字幕处理](https://nosub.net/posts/p/307)
- [Nosub中使用阿里的Fun-ASR-Nano-2512中文模型](https://nosub.net/posts/p/310)
- [Nosub中使用Nvidia的parakeet英文，parakeet日语大模型](https://nosub.net/posts/p/262)
- [Nosub中使用阿里的Sensevoice中文模型](https://nosub.net/posts/p/261)
- [Nosub中使用小红书的fire-red-asr中文模型](https://nosub.net/posts/p/305)
- [Nosub使用Nvidia显卡进行GPU加速推理](https://nosub.net/posts/p/263)

---

###### 主要特点

- 基于 C++ 和 Qt 开发
- 极简的 UI 风格
- 对新手友好，容易上手
- 支持黑、白主题切换
- 极高的字幕编辑、调整效率
- 支持音频、视频切片导出
- 集成单语、双语字幕合成
- 原生双语字幕：编辑、显示、导入和导出
- 集成 SenseVoice、FireRedASR、Whisper、Parakeet、FunASR-Nano、Qwen3-ASR 等离线语音识别
- 在线语音识别：ElevenLabs Scribe（新配置默认 v3，仍可选 v2）、MAI Transcribe 2
- 支持中文、英文、粤语、日语、韩语等语言的语音识别
- 支持 LLM 大模型智能断句、字幕校对、字幕翻译
- 支持批量语音识别
- 人声分离（Spleeter、UVR）、说话人分离、强制对齐
- 字幕配音：本地 Qwen3，以及 ElevenLabs、MiniMax
- 支持简繁转换
- 本地 MCP（nosub-cli），可连接 Agent 做识别、校对、翻译、配音和导出
- 永久会员可在本机开通离线授权

###### （一）Nosub的支持平台：

- [x] macOS for arm64（Apple 芯片，macOS 15+）
- [ ] macOS for x64（Intel 芯片，暂时没有开发机）
- [x] Windows for x64（Windows 10 版本号 >= 1809，Qt 6 限制，以及 Windows 11）。提供安装版和便携版
- [x] Windows for arm64。提供便携压缩包
- [x] Linux for x64（glibc >= 2.31）
- [x] Linux for arm64（glibc >= 2.31）

macOS 尚未做应用签名，系统会提示不安全、无法直接安装。可参考：https://support.apple.com/zh-cn/102445

各系统的 glibc 基线见[国产操作系统的 glibc 基线](https://nosub.net/posts/p/319)。

###### （二）Nosub的核心组件：

- [x] 视频播放器（libmpv；使用 OpenGL，Windows 可改用 D3D11 原生渲染）
- [x] 时间轴（波形图）
- [x] 字幕编辑器（字幕切割、合并、删除、修改、调整时间）

###### （三）用到的第三方库：

播放和音视频

- [Qt（跨平台 C++ 框架，含 WebEngine）](https://www.qt.io/) | [Qt GitHub（部分开源模块）](https://github.com/qt)
- [libmpv（视频播放器核心）](https://github.com/mpv-player/mpv)。随播放器带有 [libplacebo](https://code.videolan.org/videolan/libplacebo)、[libass](https://github.com/libass/libass)、[FreeType](https://freetype.org/)、[HarfBuzz](https://github.com/harfbuzz/harfbuzz)、[FriBidi](https://github.com/fribidi/fribidi)、[Fontconfig](https://www.freedesktop.org/wiki/Software/fontconfig/)、[dav1d](https://code.videolan.org/videolan/dav1d)。Windows 构建还包含 [Shaderc](https://github.com/google/shaderc) 和 [SPIRV-Cross](https://github.com/KhronosGroup/SPIRV-Cross)。Linux 构建还用到 [libdrm](https://gitlab.freedesktop.org/mesa/drm) 和 [libdisplay-info](https://gitlab.freedesktop.org/emersion/libdisplay-info)
- [FFmpeg（音视频处理）](https://ffmpeg.org/) | [FFmpeg GitHub](https://github.com/FFmpeg/FFmpeg)。应用另链接一份，用于切片、导出和字幕处理；libmpv 内部还有自己的一份。编进应用这份的有 [x264](https://www.videolan.org/developers/x264.html)、[LAME](https://lame.sourceforge.io/)、[fdk-aac](https://github.com/mstorsjo/fdk-aac)。Windows x64 另链接 [oneVPL](https://github.com/oneapi-src/oneVPL)

识别、配音和文本

- [sherpa-onnx（离线语音识别、人声分离）](https://github.com/k2-fsa/sherpa-onnx)。macOS 链接里还有 [utf8proc](https://github.com/JuliaStrings/utf8proc) 和 [KissFFT](https://github.com/mborgerding/kissfft)
- [ONNX Runtime（本地推理）](https://github.com/microsoft/onnxruntime)
- [llama.cpp（本地 GGUF 识别和配音，含 ggml）](https://github.com/ggml-org/llama.cpp)
- [OpenCC（简繁转换）](https://github.com/BYVoid/OpenCC)
- [uchardet（文本编码检测）](https://github.com/BYVoid/uchardet)
- [iconv（文本编码转换）](https://www.gnu.org/software/libiconv/)
- [MediaInfo（媒体信息）](https://mediaarea.net/MediaInfo)，以及 [ZenLib](https://github.com/MediaArea/ZenLib)、[tinyxml2](https://github.com/leethomason/tinyxml2)

数据、压缩和安全

- [libarchive](https://github.com/libarchive/libarchive)，以及 [zlib](https://zlib.net/)、[xz](https://tukaani.org/xz/)、[bzip2](https://sourceware.org/bzip2/)、[lz4](https://github.com/lz4/lz4)、[LZO](http://www.oberhumer.com/opensource/lzo/)、[Zstandard](https://github.com/facebook/zstd)。macOS 安装包另带 [Mbed TLS](https://github.com/Mbed-TLS/mbedtls)
- [OpenSSL](https://www.openssl.org/)（离线授权；libarchive 也会用到）
- [libsodium](https://github.com/jedisct1/libsodium)
- [Crashpad](https://chromium.googlesource.com/crashpad/crashpad)
- Linux 安装包为 Qt WebEngine 带上 [NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html)

基础库

- [spdlog](https://github.com/gabime/spdlog)、[fmt](https://github.com/fmtlib/fmt)（日志）
- [glm](https://github.com/g-truc/glm)
- [nlohmann/json](https://github.com/nlohmann/json)
- [MinHook](https://github.com/TsudaKageyu/minhook)（仅 Windows）

---

QQ讨论群（最新的内测版本）

![image](https://github.com/user-attachments/assets/43b3c170-5b8c-4e1b-8b44-246498dd58e2)

主界面

![MainUI](https://github.com/user-attachments/assets/957cf6a0-158d-4e20-93b9-66c261a686a2)

查找替换界面：
![Find](https://github.com/user-attachments/assets/e39689fe-d7df-41a9-a461-8ab2ef299508)

LLM大模型字幕校对

![LLM](https://github.com/user-attachments/assets/cec4727a-0e0d-4e95-aac3-1ad8cf4ae31e)

字幕校对修改界面

![B01](https://github.com/user-attachments/assets/14701608-985d-4da7-ac87-59306db422b8)

黑色主题

![MainUI-BLACK](https://github.com/user-attachments/assets/ab6f11e7-6a78-4e29-980d-bb798d20427a)

黑色主题-播放器在右边

![MainUI-BLACK-Right](https://github.com/user-attachments/assets/9ad7fff1-4cc1-4e4e-bbe8-14931027dec1)

LLM大模型字幕翻译
![B02](https://github.com/user-attachments/assets/a14284b5-880a-4cc8-8fff-1b57f12dd55a)

LLM大模型字幕智能断句
![B03](https://github.com/user-attachments/assets/b21036f6-7b37-4a03-8451-cf8494280f8c)

字幕编辑调整
![A02-N](https://github.com/user-attachments/assets/871fda9a-ad32-4b87-8602-d99953178d5b)

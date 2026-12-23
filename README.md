<p align="center">
  <img src="assets/icon.png" width="120" alt="VideoSummarizer 图标">
</p>

<h1 align="center">VideoSummarizer · 课程视频 AI 总结工具</h1>

<p align="center">
  把课程视频（本地文件，或网页里保存的视频）自动转成中文总结的 Windows 桌面工具。
  <br>
  本地语音转写 · 大模型分块总结 · 多任务排队 · 历史总结库
</p>

<p align="center">
  <a href="https://github.com/Amaryllis-De-Sable/Video-Summarizer/releases/latest">
    <img src="https://img.shields.io/badge/下载-Windows%20成品-2ea44f" alt="下载">
  </a>
  <img src="https://img.shields.io/badge/平台-Windows%2010%2F11%20x64-0078D4" alt="平台">
  <img src="https://img.shields.io/badge/许可证-MIT-yellow" alt="许可证">
</p>

![主界面](assets/screenshot.png)

---

## 这是什么

一门网课动辄两三个小时。这个工具做的事情很直接：**把视频里的讲课内容转成文字，再交给大模型整理成结构化的中文总结**。

- 视频**不需要上传**到任何服务器，语音识别在本地完成；
- 只有转写出来的文字会按块发送给你自己配置的大模型接口；
- 支持一次加入很多视频，程序按顺序自动处理，适合放着让它自己跑；
- 结果自动归档，随时可以回来搜索、查看、导出。

## 功能

- **两种输入**：本地视频/音频文件（mp4 / mkv / mov / mp3 / wav 等），或浏览器「另存为」保存的课程网页 `.html`
- **网页视频识别**：自动找出页面里的视频；一个页面有多个视频时会让你选择
- **多任务队列**：选视频、写标题、加入列表，程序依次自动处理；运行中可以继续添加，当前任务结束后自动接上
- **暂停与续跑**：点「停止」相当于暂停，当前任务退回等待，点「继续处理」从断点接着跑
- **失败隔离**：某个视频下载失败或文件丢失，只标红那一项，其他任务继续；可单独重试
- **长视频分段转写**：超过 20 分钟自动分段，每段完成即落盘，程序被关闭或电脑重启也不会白跑
- **历史总结库**：正文、逐字稿、元信息分开查看；支持搜索、复制、导出 Markdown、删除
- **全程有日志**：底部「诊断日志」实时查看；意外错误写入 `logs/app.log`，程序不会因此崩溃
- **本地模型**：默认 `faster-whisper small`，也可在设置里换 medium / large-v3

## 下载与安装

1. 打开 [Releases](https://github.com/Amaryllis-De-Sable/Video-Summarizer/releases/latest)，下载最新的 `VideoSummarizer-v*-win64.zip`。
2. 解压到一个**有写入权限**的目录，例如 `D:\VideoSummarizer`。不建议放在 `C:\Program Files`，因为程序要在自己旁边写缓存和总结。
3. 双击 `VideoSummarizer.exe`。

> **这是 onedir 版本**：`VideoSummarizer.exe` 必须和 `_internal\` 文件夹放在一起，不能只把 exe 单独拷走。
>
> 程序没有代码签名，Windows SmartScreen 可能提示「已保护你的电脑」。点「更多信息 → 仍要运行」即可。若杀毒软件误报，把整个程序目录加入信任区。

### 首次运行会下载转写模型

压缩包**不包含**语音识别模型（约 480 MB）。第一次开始转写时，程序会自动从镜像站下载 `small` 模型到 `models\ct2-small\`。

- 网络较慢时，可以在「设置 → 转写」里把镜像地址保持为 `https://hf-mirror.com`；
- 下载一次即可，之后离线也能转写；
- 也可以在设置页换更小（tiny/base，更快但准确率低）或更大（medium/large-v3，更准但更慢）的模型。

## 三步开始使用

1. **配置模型接口**：打开「设置 → 模型服务」，填写 Base URL、API Key、模型名，点保存。
   - 默认适配 DeepSeek：`https://api.deepseek.com/v1` + `deepseek-chat`；
   - 任何兼容 OpenAI `/chat/completions` 的服务都可以用。
2. **加入视频**：回到「视频总结」页，点「选择视频…」选一个或多个文件，或点「从网页读取…」选保存下来的课程网页。
3. **写标题并加入列表**：标题会作为总结文件名和归档名称；点「加入列表」后，任务自动开始。

处理过程中可以在下方看到阶段（准备 / 解析 / 转写 / 总结 / 保存）和进度。完成后点「打开总结」直接跳到总结库。

## 多任务是怎么跑的

列表里的任务**按加入顺序逐条执行**，效果和「坐在电脑前等一个处理完，再传下一个」完全一样：

- 当前任务没结束时继续添加，新任务会排在后面，不会打断当前任务；
- 关掉程序再打开，列表还在（`data\queue.json`）；
- 退出时正在跑的任务会标成「上次运行被中断」，回来点「继续处理」即可；
- 「停止」= 暂停：当前项退回「等待中」，不会丢失；
- 失败的任务可以点行内「重试」，不影响其他项。

## 支持的输入

| 输入 | 说明 |
| --- | --- |
| 本地视频 | `.mp4` `.mkv` `.mov` `.webm` `.avi` 等常见格式 |
| 本地音频 | `.mp3` `.m4a` `.wav` `.aac` `.flac` 等 |
| 课程网页 | 浏览器「另存为 → 网页（全部）」得到的 `.html`；程序会解析页面里的视频地址 |

网页视频的限制：

- 页面里是**直链 mp4 / m3u8** 的，通常可以读取；
- `blob:` 地址、加密流、需要登录或播放器动态加载的，程序拿不到源文件，请先用下载工具存成 mp4 再处理；
- 保存网页时浏览器会在旁边生成 `xxx_files` 文件夹，**两者要放在一起**，否则页面样式和资源会缺失。

## 数据与隐私

所有运行数据都保存在程序自己的目录里：

```
VideoSummarizer\
  VideoSummarizer.exe
  _internal\            运行依赖（不能删）
  models\ct2-small\     本地转写模型
  config.json           API Key 与参数
  data\summaries\       历史总结（正文 + 逐字稿）
  data\cache\           视频与转写缓存
  data\queue.json       任务列表
  logs\app.log          运行日志
  logs\crash.log        原生崩溃现场
```

- **视频不上传**：解码、转写全部在本机完成。
- **只有文字会发出**：转写稿按 `chunk_chars` 分块发送到你自己填写的模型接口。
- **API Key 只存在本机** `config.json` 中，不会写进总结或日志。
- 把 `logs\` 发给别人排查问题前，建议先检查里面是否包含本机文件路径。
- 不需要的历史总结、视频缓存可以直接在「设置 → 存储」里清理。

## 配置说明

界面上改完会自动写回 `config.json`，也可以手动编辑：

```jsonc
{
  "llm": {
    "base_url": "https://api.deepseek.com/v1",  // 任意兼容 OpenAI 的地址
    "api_key": "",                              // 你的 Key
    "model": "deepseek-chat",
    "temperature": 0.3,
    "max_tokens": 4096,
    "timeout": 180,
    "chunk_chars": 12000,                       // 每块送入模型的字符数
    "output_language": "中文"
  },
  "asr": {
    "model_size": "small",      // tiny | base | small | medium | large-v3
    "device": "cpu",            // cpu | cuda
    "compute_type": "int8",     // int8 | float16
    "language": "auto",
    "beam_size": 5,
    "vad_filter": true,
    "cpu_threads": 16,
    "hf_endpoint": "https://hf-mirror.com"
  },
  "app": {
    "keep_transcript": true,
    "theme": "default"
  }
}
```

## 常见问题

**双击没反应 / 提示缺少 DLL？**
确认 `VideoSummarizer.exe` 和 `_internal\` 在同一个目录。不要只复制 exe。

**提示 `Could not create temporary directory!`？**
这是旧版单文件打包才会出现的问题；当前版本是 onedir，不会解压到临时目录。若仍遇到，把程序移到普通用户目录（如 `D:\VideoSummarizer`）再试。

**转写很慢？**
CPU 上 `small` 模型处理 1 小时音频通常需要较长时间。可以换 `base` 或 `tiny`；有 NVIDIA 显卡时可在设置里把设备改成 `cuda`、精度改 `float16`。

**中文识别不准？**
换更大的模型（`medium` / `large-v3`），或确认音频本身清晰。课程录音质量比模型影响更大。

**总结报错 / 超时？**
检查 Base URL、Key、模型名是否正确，以及账户余额和网络。长视频可以适当调大 `timeout`、调小 `chunk_chars`。

**想换服务商？**
只要对方兼容 `/chat/completions`，改 Base URL、Key、模型名即可，不需要改程序。

**总结内容在哪里？**
`data\summaries\`，同时会出现在「总结库」页。正文和逐字稿分别保存。

**如何彻底卸载？**
删除整个程序文件夹即可。所有数据都在里面，不会写到注册表或其他目录。

## 系统要求

- Windows 10 / 11，64 位
- 建议 8 GB 以上内存；长视频分段转写会占用较多磁盘
- 首次下载模型和视频缓存需要预留数 GB 空间
- 使用总结功能需要一个可访问的大模型 API

## 技术栈

- [PySide6](https://www.qt.io/qt-for-python) — 桌面界面
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) + [CTranslate2](https://github.com/OpenNMT/CTranslate2) — 本地语音转写
- [PyAV](https://github.com/PyAV-Org/PyAV) — 音视频解码
- OpenAI 兼容接口 — 分块 Map-Reduce 总结
- [PyInstaller](https://pyinstaller.org/) — Windows 打包

## 许可证

[MIT](LICENSE) © 2026 ZhRD

---

> 说明：本仓库目前以发布 Windows 可运行成品为主，暂未包含程序源码。
> 使用中遇到问题，欢迎在 [Issues](https://github.com/Amaryllis-De-Sable/Video-Summarizer/issues) 反馈。

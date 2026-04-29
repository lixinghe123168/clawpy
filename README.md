# wxclaw

**纯 Python 实现的微信 iLink Bot SDK** — 无需安装 OpenClaw，无需依赖 Node.js/TypeScript 环境，直接在 Python 代码中连接微信官方 iLink Bot 协议，自主开发微信机器人。

基于腾讯 iLink Bot 底层协议完全自主实现，提供消息收发、多媒体上传、会话管理等功能。你只需要 `pip install wxclaw` 就能开始开发，不需要任何第三方平台或运行时。

## 为什么选择 wxclaw？

- **纯 Python 实现** — 不需要 OpenClaw、不需要 Node.js、不需要 TypeScript 编译
- **开箱即用** — `pip install` 即可，无需配置复杂环境
- **类型安全** — 全面的类型注解，IDE 智能提示友好
- **生产级可靠性** — 自动重连、会话过期恢复、凭证缓存、打字状态管理

## 已验证功能

以下功能经过实际测试，可正常使用：

- **文本消息** — 接收 / 回复 / 主动发送（含自动分片）
- **图片消息** — 接收 / 回复网络图片 / 回复本地图片文件
- **表情包 (GIF)** — 通过关键词搜索或随机发送
- **文件消息** — 发送本地文件或网络URL（自动下载）★ 新功能
- **视频消息** — 发送本地视频或网络URL（自动下载）★ 新功能
- **打字状态** — 显示/隐藏「对方正在输入...」
- **图文混排** — 一条消息组合文字 + 图片
- **QR 登录** — 扫码登录 + 凭证自动缓存
- **长轮询** — 消息接收 + 自动重连 + 会话过期恢复
- **SILK 编码** — MP3/WAV 转 SILK 格式（`mp3_to_silk()`）

## 已知限制

> ⚠️ **语音出站发送**: 微信官方目前**尚未开放** VOICE 类型的出站消息通道。
> API 调用返回成功（`{}`），但微信客户端无法收到语音消息。
> 此问题已确认存在于官方 [openclaw-weixin/issues/18](https://github.com/Tencent/openclaw-weixin/issues/18)，
> 属于服务端层面的限制，非 SDK 问题。
>
> 相关代码（`reply_voice_file`、`send_voice_from_file`、`mp3_to_silk`）已实现，
> 待官方开放后即可直接使用。

## 安装

> ⚠️ **注意**: 当前版本尚未发布到 PyPI，请使用以下方式从源码安装。

### 方式1：从 GitHub 安装（推荐）

```bash
pip install git+https://github.com/lixinghe123168/clawpy.git
```

### 方式2：从 Gitee 安装

```bash
pip install git+https://gitee.com/lixinghee/clawpy.git
```

### 方式3：手动安装（开发模式）

```bash
# 克隆仓库
git clone https://gitee.com/lixinghee/clawpy.git
cd clawpy

# 安装依赖
pip install -r requirements.txt  # 或手动安装 aiohttp cryptography

# 以开发模式安装
pip install -e .
```

### 核心依赖

| 包名 | 用途 |
|------|------|
| `aiohttp>=3.9.0` | 异步 HTTP 客户端 |
| `cryptography>=41.0.0` | AES 加密（CDN 上传） |

### 可选依赖（语音编码）

| 包名 | 用途 |
|------|------|
| `silk-python>=0.2.8` | SILK 编解码 |
| `pydub>=0.25.0` | 音频处理 |
| `ffmpeg` | 音频转换工具（需单独安装并加入 PATH） |

---

##### `reply_file_from_file(msg, file_source, file_name=None)` -> dict

发送文件（支持本地路径或网络URL，自动识别）。

**智能处理逻辑：**
- 本地文件路径 → 直接上传到微信 CDN
- 网络 URL → 自动下载到临时目录 → 上传到微信 CDN

```python
# 发送本地文件
await bot.reply_file_from_file(msg, r"E:\docs\report.pdf")

# 发送网络文件（自动下载）
await bot.reply_file_from_file(
    msg,
    "https://example.com/document.pdf",
    file_name="自定义名称.pdf"
)
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `file_source` | `str \| Path` | 是 | 文件路径或 URL（自动识别） |
| `file_name` | `str \| None` | 否 | 自定义文件名 |

**返回：** API 响应字典

---

##### `reply_video_from_file(msg, video_source, *, duration=None)` -> dict

发送视频（支持本地路径或网络URL，自动识别）。

**智能处理逻辑：**
- 本地视频路径 → 直接上传到微信 CDN
- 网络 URL → 自动下载到临时目录 → 上传到微信 CDN

```python
# 发送本地视频
await bot.reply_video_from_file(
    msg,
    r"E:\videos\demo.mp4",
    duration=10  # 视频时长（秒）
)

# 发送网络视频（自动下载）
await bot.reply_video_from_file(
    msg,
    "https://example.com/video.mp4",
    duration=30
)
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `video_source` | `str \| Path` | 是 | 视频路径或 URL（自动识别） |
| `duration` | `int \| None` | 否 | 视频时长（秒） |

**返回：** API 响应字典

---
## 快速开始

### 最简示例

```python
from wxclaw import WxClawBot

bot = WxClawBot()

@bot.on_message
async def handle(msg):
    if msg.msg_type == "text":
        await bot.reply(msg, f"收到: {msg.text}")

bot.login()
bot.run()
```

### 完整示例（文本 + 图片 + 表情包 + 打字状态）

```python
from wxclaw import WxClawBot

bot = WxClawBot()

@bot.on_message
async def handle(msg):
    # 显示"正在输入..."
    await bot.show_typing(msg.user_id)

    if msg.msg_type == "text":
        # 回复文本
        await bot.reply(msg, "你好！")

        # 回复网络图片
        await bot.reply_image(msg, "https://example.com/photo.jpg")

        # 回复本地图片/GIF表情包
        await bot.reply_image_file(msg, "./images/sticker.gif")

        # 随机发送表情包
        await bot.reply_emoji(msg)

        # 按关键词搜索表情包
        await bot.reply_emoji(msg, keyword="哈哈")

    elif msg.msg_type == "image":
        await bot.reply(msg, "收到一张图片！")

    # 隐藏"正在输入..."
    await bot.hide_typing(msg.user_id)

bot.login()
bot.run()
```

---

## API 参考

### WxClawBot 类

SDK 的主类，封装所有与微信交互的高级操作。

#### 初始化

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `base_url` | `str \| None` | `None` | 自定义 iLink API 地址，为 None 使用官方地址 |

```python
from wxclaw import WxClawBot

# 使用默认官方 API
bot = WxClawBot()

# 自定义 API 地址（代理/私有部署）
bot = WxClawBot(base_url="https://your-proxy.com")
```

---

#### 认证方法

##### `login(force=False)` -> Credentials

执行登录。首次调用会展示 QR 码，后续使用缓存的凭证。

```python
# 正常登录（有缓存时跳过扫码）
creds = bot.login()

# 强制重新扫码登录
creds = bot.login(force=True)
```

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `force` | `bool` | `False` | 是否强制重新扫码 |

##### `logout()` -> None

清除本地凭证，下次 login() 会要求重新扫码。

```python
bot.logout()
```

---

#### 消息处理器注册

##### `@bot.on_message` 装饰器

注册消息处理器，可以注册多个，所有处理器都会收到每条消息。

```python
@bot.on_message
async def log_handler(msg):
    print(f"[{msg.timestamp}] {msg.user_id}: {msg.text}")

@bot.on_message
async def ai_handler(msg):
    reply = await generate_ai_reply(msg.text)
    await bot.reply(msg, reply)
```

**IncomingMessage 对象属性：**

| 属性 | 类型 | 说明 |
|------|------|------|
| `user_id` | `str` | 发送者用户 ID |
| `text` | `str` | 消息文本内容 |
| `msg_type` | `str` | 消息类型：`"text"` / `"image"` / `"voice"` / `"file"` / `"video"` |
| `raw` | `dict` | 原始完整消息字典（高级用法） |
| `context_token` | `str` | 上下文令牌，回复时需携带 |
| `timestamp` | `datetime` | 消息时间戳 |

---

#### 消息回复方法 ★ 已验证可用

##### `reply(msg, text)` -> None

回复文本消息。超过 2000 字符会自动分片发送。

```python
await bot.reply(msg, "你好！")
await bot.reply(msg, "很长的文本..." * 500)  # 自动分片
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 要回复的原始消息对象 |
| `text` | `str` | 是 | 文本内容 |

---

##### `reply_image(msg, image_url)` -> None

回复网络图片或 GIF 表情包。SDK 会自动下载图片到本地 → AES 加密 → CDN 上传 → 发送。

```python
# 普通图片
await bot.reply_image(msg, "https://example.com/photo.jpg")

# GIF 表情包
await bot.reply_image(msg, "https://example.com/funny.gif")
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `image_url` | `str` | 是 | 图片 URL（支持 JPEG/PNG/GIF/WebP） |
| `thumb_url` | `str \| None` | 否 | 缩略图 URL（可选） |

---

##### `reply_image_file(msg, file_path)` -> None

回复本地图片文件。

```python
await bot.reply_image_file(msg, "C:/Users/xxx/photo.jpg")
await bot.reply_image_file(msg, "./images/sticker.gif")
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `file_path` | `str \| Path` | 是 | 本地图片路径（jpg/png/gif/webp） |

---

##### `reply_emoji(msg, *, keyword=None)` -> str \| None

随机发送一张表情包（GIF）。通过第三方 API 搜索并发送。

```python
# 随机表情包
url = await bot.reply_emoji(msg)

# 按关键词搜索
url = await bot.reply_emoji(msg, keyword="哈哈")
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `keyword` | `str \| None` | 否 | 搜索关键词，不传则随机 |

**返回：** 发送的图片 URL，失败返回 `None`

---

##### `reply_mixed(msg, *, text=None, image_url=None)` -> None

图文混排消息（一条消息中组合文字+图片）。

```python
await bot.reply_mixed(
    msg,
    text="这是今天的天气情况：",
    image_url="https://example.com/weather.png"
)
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `text` | `str \| None` | 否 | 文本内容 |
| `image_url` | `str \| None` | 否 | 图片 URL |

---

#### 主动发送方法（需先有用户消息建立上下文）

> 注意：仅在最近 24 小时内收到过该用户消息时可用，且受每日主动消息限制。

##### `send(user_id, text)` -> None

```python
await bot.send(msg.user_id, "稍后给你发张图")
```

##### `send_image(user_id, image_url)` -> None

```python
await bot.send_image(msg.user_id, "https://example.com/later.jpg")
```

##### `send_image_file(user_id, file_path)` -> None

```python
await bot.send_image_file(msg.user_id, "./photos/result.png")
```

---

#### 状态管理方法

##### `show_typing(user_id)` -> None

显示「对方正在输入...」状态。

```python
await bot.show_typing(msg.user_id)
```

##### `hide_typing(user_id)` -> None

取消「正在输入...」状态。

```python
await bot.hide_typing(msg.user_id)
```

---

#### 运行控制方法

##### `run()` -> None

启动 Bot 主循环（阻塞）。开始长轮询监听消息。

```python
bot.run()  # 阻塞运行，直到 stop() 或致命错误
```

##### `stop()` -> None

请求停止 Bot 主循环。

```python
import signal
signal.signal(signal.SIGINT, lambda s, f: bot.stop())
```

---

#### 语音相关方法 ⚠️ 微信未开放

> 以下方法已实现但受限于微信官方 API，**当前无法正常使用**。
> 详见上方「已知限制」章节。

##### `reply_voice_file(msg, file_path, encode_type=None)` -> None

回复本地语音文件（API 返回成功但客户端收不到）。

```python
await bot.reply_voice_file(msg, "C:/Users/xxx/hello.mp3")
await bot.reply_voice_file(msg, "C:/Users/xxx/hello.silk")
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `msg` | `IncomingMessage` | 是 | 原始消息对象 |
| `file_path` | `str \| Path` | 是 | 本地语音路径（MP3/SILK/OGG） |
| `encode_type` | `int \| None` | 否 | 编码类型（6=SILK, 7=MP3, 8=OGG），不传则自动判断 |

---

##### `mp3_to_silk(mp3_path, silk_path=None)` -> tuple[Path, int]

将 MP3/WAV 等音频转换为微信 SILK 格式。底层使用 `pysilk` (silk-python) 编码。

```python
from wxclaw.core import mp3_to_silk

# MP3 转 SILK
silk_path, duration_ms = mp3_to_silk("input.mp3")
print(f"输出: {silk_path}, 时长: {duration_ms}ms")

# 指定输出路径
silk_path, duration_ms = mp3_to_silk("input.mp3", silk_path="output.silk")

# 输入已是 .silk 则跳过转换
silk_path, duration_ms = mp3_to_silk("already_converted.silk")
```

**依赖安装：**
```bash
pip install silk-python pydub
# 还需要安装 ffmpeg 并加入系统 PATH
```

---

## 底层 API (core 模块)

如需更精细的控制，可直接使用底层函数：

```python
from wxclaw.core import (
    # 认证
    fetch_qrcode,
    poll_qr_status,

    # 消息
    get_updates,
    send_message,
    build_text_msg,
    build_image_msg,
    build_voice_msg,
    build_file_msg,           # ★ 新增
    build_video_msg,          # ★ 新增
    build_mixed_msg,

    # 媒体上传（CDN）
    get_upload_url,
    upload_to_cdn,
    send_image_from_file,
    send_image_complete,
    send_file_from_file,      # ★ 新增 - 支持URL和本地路径
    send_video_from_file,     # ★ 新增 - 支持URL和本地路径
    send_voice_from_file,

    # 工具函数
    _is_url,                  # ★ 新增 - 判断是否为URL
    download_to_temp,         # ★ 新增 - 下载文件到临时目录

    # 状态
    send_typing,
    get_config,

    # 音频转换
    mp3_to_silk,

    # 异常
    ILinkError,
)
```

---

## 项目结构

```
wxclaw/
├── __init__.py      # 包入口，导出 WxClawBot / IncomingMessage / ILinkError
├── client.py        # WxClawBot 主类，面向用户的高级 API
├── core.py          # iLink 协议底层封装，HTTP 调用与消息构建
├── auth.py          # 认证流程，QR 码登录与凭证管理
└── types.py         # 数据类型定义，枚举与数据类
```

## 协议

基于腾讯 iLink Bot 协议实现。
- API 端点：`ilinkai.weixin.qq.com`
- 认证方式：QR 码扫码 + Bearer Token
- 加密方式：AES-128-ECB（CDN 媒体上传）

## License

MIT License

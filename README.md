# Sean Morning · 官网版 · Web Edition

一个以**语音为主、以手机为主**的个人 AI 伴侣。整个 App 运行在你的手机上，不需要电脑、不需要服务器；聊天、记忆、人格设定和 API Key 都加密保存在手机里。

A voice-first, phone-first personal AI companion. The whole app runs on your phone — no computer, no server. Chats, memories, persona and API key are encrypted in a vault on the phone.

## 下载 · Download

**官方渠道 · The official channel**：<https://en.seanmorning.com/app>

发行版页面 · Releases：

- **Gitee**: <https://gitee.com/magnificent-masterpiece/seanmorning-release/releases>
- **GitHub**: <https://github.com/seancao77/seanmorning/releases>

| 版本 · Edition | 下载 · Download |
|---|---|
| 官网版 · Web Edition **v0.7.229** | [Gitee 直链](https://gitee.com/magnificent-masterpiece/seanmorning-release/releases/download/v0.7.229/SeanMorning-web-0.7.229.apk) · [GitHub 直链](https://github.com/seancao77/seanmorning/releases/download/v0.7.229/SeanMorning-web-0.7.229.apk) |

> 两个直链是**同一个文件**（`SeanMorning-web-0.7.229.apk`，25.6 MB，SHA-256 `d201b7f73b7f5256a5f3a3e406303c4dcc3d211edb80e20d79edde1cf86bdde2`），选快的那个下即可。
> Both links are the same file — pick whichever is faster.
>
> 官网版自动从 <https://en.seanmorning.com/app> 检查更新；这里的发行版是同一份文件的镜像。
> The Web Edition checks for updates at <https://en.seanmorning.com/app>; these releases mirror the same file.

📘 **说明书 · Manuals**（在同一个 release 的附件里 · in the same release's assets）：
中文 `SeanMorning_安装手册_*.md` · English `SeanMorning_Manual_English_*.md`（每次发版都会一起上传）

> **下载后文件名变成 `.zip` 了？** 改回 `.apk` 就行，文件内容没变。
> Gitee 的下载响应把类型写成了 `application/zip`（文件名本身仍是 `.apk`），所以**微信 / QQ 内置浏览器、部分下载器**会自作主张加个 `.zip` 后缀。
> 处理：把 `SeanMorning-web-0.7.229.apk.zip` 重命名成 `SeanMorning-web-0.7.229.apk` 再安装；不放心可以先 `sha256sum` 对一下上面的值。
> **Got a `.apk.zip`?** Just rename it back to `.apk` — the bytes are unchanged. (Gitee labels the file as `application/zip`; WeChat/QQ browsers then add a `.zip` suffix.)

> **这里只发布「官网版」（包名 `com.seanmorning.app.web`）。**
> 商店版（`com.seanmorning.app.store`）只用于 Google Play / 三星 Galaxy Store（尚未上架）；
> 普通版 / 家庭版（`com.seanmorning.app` / `.family`）仅限本人与家人自用，**不公开发布**。
> Only the Web Edition is published here. The Store edition is for Google Play / Galaxy Store (not listed yet);
> the Standard / Family editions are for personal use only and are no longer distributed.

## 校验是不是官方包 · Verify the official build

```bash
# 1) 比对 SHA-256（每版都带 .sha256 文件）
sha256sum SeanMorning-web-0.7.229.apk

# 2) 比对签名（Android SDK 的 apksigner）
apksigner verify --print-certs SeanMorning-web-0.7.229.apk
#   官网版正式签名证书：CN=Sean Morning, O=Sean Morning, C=CN
#   SHA-256 指纹：d1a106d9d14d611c3f7434fecf1b48d3a9fe89ff916da110408602359911a820
```

> APK 里带一行**版权指纹**：`SM-COPYRIGHT-2026-12-09-A7F3C1D9`（在 `assets/copyright-notice.txt` 与 dex 里）。
> 如果你在别的下载站 / 改名换皮的包里看到这串字符，说明它是从本项目的安装包反编译、解包后再发行的。

## 功能 · Features

- 💬 聊天、语音通话
- 📰 早报、日程与闹钟、音乐、文件、上网搜索
- 📚 阅读与分析：挑书、读电子书、读书卡、**3 分钟讲书（免费）**
- ✨ 高级功能（订阅后开放）：**15 分钟讲书**、**📱 发到社交平台**
- ⚑ 每条 AI 回复可以举报

- 💬 Chat and voice calls · 📰 The brief, calendar & alarms, music, files, web search
- 📚 Reading & analysis: pick books, read e-books, reading cards, a **3-minute talk (free)**
- ✨ Premium: the **15-minute talk**, **📱 social media**
- ⚑ Report any AI reply

## 系统要求 · Requirements

- Android 8.0 及以上 · Android 8.0+
- 64 位（arm64）手机 · 64-bit (arm64) phone

## 需要准备 · You'll need

- **阿里百炼（DashScope）账号**：聊天、语音识别、云端自然声音、联网搜索都用一个 API Key，新账号有免费额度。（也支持 OpenAI 等 — 在 App 的「AI 模型」里选择）
- An **Alibaba Bailian (DashScope)** account: one API key covers chat, speech recognition, cloud voices and web search. (OpenAI and others are supported too — pick one in the app's AI models.)

## 隐私与安全 · Privacy & security

- 全部在手机上运行，数据不离开设备。Everything runs on the phone; your data never leaves the device.
- 聊天、记忆、人格设定、API Key 存在手机加密保险箱（AES-256-GCM），密钥由 Android Keystore 硬件保护。
- 四个版本（普通 / 家庭 / 商店 / 官网版）的**权限与组件完全相同**，只差功能是否开放；完整权限清单见 App 内隐私政策。All four editions request exactly the same permissions and components; they differ only in which features are enabled.

## 升级 · Upgrading

官网版在 App 内提示新版本（数据来源 <https://en.seanmorning.com/app/version.json>）；也可以下载最新 APK 覆盖安装，数据全部保留；**不要先卸载再装**（卸载会清掉保险箱）。

Install over the old one — data is kept. **Do not uninstall first.**

## 联系 · Contact

| 想做什么 | 怎么找 | How |
|---|---|---|
| 提问 · 报 bug · 想读某本书 | [**seanmorning.app@gmail.com**](mailto:seanmorning.app@gmail.com) | Questions, bug reports or book requests |
| 反馈某条 AI 回复有问题 | App 里点该回复的 **⚑** | Tap **⚑** on that reply in the app |
| 看新书 / 听听 3 分钟讲书 | <https://seanmorning.com/> | The reading-notes website |
| 播客 | 小宇宙「肖恩的读书笔记」 | Xiaoyuzhou FM · 肖恩的读书笔记 |

📮 **[seanmorning.app@gmail.com](mailto:seanmorning.app@gmail.com)** · 中英文都行 · 一般 1–2 天内回复（App 内「⚑ 举报」的内容也会到这里）



---

© 2026 Sean Morning · **All Rights Reserved** · 个人开发，仅供个人学习自用；**禁止反编译、二次打包后再发行**。
📮 联系 · Contact：[seanmorning.app@gmail.com](mailto:seanmorning.app@gmail.com)
Reverse-engineering, repackaging or redistributing modified builds is not allowed.

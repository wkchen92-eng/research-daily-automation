<div align="center">

# 科研日报 Research Daily

**在 Windows 本地自动检索最新论文，用 AI 生成中文科研日报，并发送到邮箱或保存到 Obsidian。**

[![Release](https://img.shields.io/badge/Release-v3.6.0-2563eb?style=flat-square)](https://github.com/wkchen92-eng/research-daily-automation/releases/latest)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0f766e?style=flat-square)
![Deployment](https://img.shields.io/badge/Deployment-Local-334155?style=flat-square)
![API](https://img.shields.io/badge/API-使用用户自己的%20Key-f59e0b?style=flat-square)

[下载最新版](https://github.com/wkchen92-eng/research-daily-automation/releases/latest) · [下载安装包](https://github.com/wkchen92-eng/research-daily-automation/releases/download/v3.6.0/ResearchDaily-Setup-v3.6.0.exe) · [下载微信 ZIP 版](https://github.com/wkchen92-eng/research-daily-automation/releases/download/v3.6.0/ResearchDaily-v3.6.0-WeChat.zip) · [下载零基础指南](https://github.com/wkchen92-eng/research-daily-automation/releases/download/v3.6.0/USER_GUIDE.html)

</div>

![科研日报 V3.6.0 概览页面](docs/images/overview-v3.6.0.png)

## 它能做什么

科研日报面向需要持续跟踪论文的学生、研究人员和技术人员。用户选择研究方向并配置自己的 DeepSeek API Key 后，程序会在本机完成检索、筛选、分析和投递。

| 功能 | 说明 |
|---|---|
| 多领域论文检索 | 内置 AI、计算机、植物学方向，也可添加自己的主题和关键词 |
| 质量优先筛选 | 综合论文质量、期刊或会议声誉、证据完整度与主题相关性排序 |
| 多来源检索 | 使用 OpenAlex、Crossref 等公开学术来源，并进行 DOI、标题和历史记录去重 |
| AI 中文分析 | 使用用户自己的 DeepSeek API Key 生成核心发现、方法、创新点、局限和研究启发 |
| 邮件投递 | 支持 Gmail OAuth，也支持 Outlook、QQ、163、126、iCloud、Zoho 和企业 SMTP |
| 本地与 Obsidian | 日报可保存为 Markdown/HTML，并可直接写入用户指定的 Obsidian 目录 |
| 本地自动运行 | Windows 登录后启动；当天尚未成功时自动运行，成功后不会重复发送 |
| 诊断与恢复 | 提供运行记录、失败重试、全面诊断、配置备份和脱敏故障包 |
| 安全更新 | 内置官方更新源，自动核对版本、文件大小与 SHA-256 清单后才允许下载 |
| 可信度提示 | 综合多个学术来源标记撤稿、关注声明、预印本与论文版本关系 |

## 最快开始

1. 在 [Releases 页面](https://github.com/wkchen92-eng/research-daily-automation/releases/latest) 下载 `ResearchDaily-Setup-v3.6.0.exe`。
2. 双击安装并打开“科研日报”。
3. 在“模型与邮箱”中填写自己的 DeepSeek API Key，并点击连接测试。
4. 选择研究方向，填写收件邮箱并完成发件账户授权。
5. 在“输出设置”中选择本地或 Obsidian 保存目录。
6. 返回“概览”，先点击“只生成预览”。
7. 预览正常后点击“生成并发送”，最后运行一次“全面诊断”。

第一次使用建议同时打开[零基础新手指南](https://github.com/wkchen92-eng/research-daily-automation/releases/download/v3.6.0/USER_GUIDE.html)。指南从下载安装开始，逐步说明 API Key、邮箱、研究方向、Obsidian、诊断和常见错误。

## 自动运行方式

本地版不创建固定的“每天 08:00”云端任务，运行逻辑如下：

```text
Windows 用户登录
       ↓
科研日报后台启动
       ↓
检查今天是否已成功生成
   ├─ 已成功 → 不重复发送
   └─ 未成功 → 检索论文 → AI 分析 → 保存日报 → 发送邮件
```

电脑关机、用户未登录或网络断开时，本地程序无法执行。再次登录后，程序会检查当天状态并继续处理。

## 系统与账户要求

- 推荐：Windows 11 x64。
- 可安装：Windows 10 x64 1809 及以上版本，但建议升级到仍受支持的 Windows 版本。
- Windows 11 ARM64 仅通过 x64 模拟尽力兼容，尚未完成 ARM 实机认证。
- macOS、Linux、Android 和 iOS 目前不能安装此 Windows 版本；手机可以正常接收和阅读日报邮件。
- 需要可用的互联网连接、用户自己的 DeepSeek API Key，以及一个允许程序发信的邮箱账户。
- 使用 DeepSeek API 产生的费用由用户自己的账户承担，不会消耗发布者的额度。

## 邮箱说明

- **Gmail**：可以使用 Google OAuth；如果 OAuth 应用仍处于测试状态，授权令牌可能需要重新确认。
- **其他邮箱**：使用邮箱服务商提供的 SMTP 地址、端口和授权码。授权码通常不是邮箱登录密码。
- **收件邮箱**：不限于 Gmail，可以填写任何能够正常收信的地址。
- 配置完成后请先发送测试邮件，再执行正式日报。

## 隐私与安全

- DeepSeek API Key 和 SMTP 授权码保存在当前 Windows 用户的 Credential Manager 中。
- 本地服务只监听 `127.0.0.1`，不会主动开放到局域网或互联网。
- 配置备份不会包含 API Key、SMTP 授权码、Google OAuth 凭据或令牌。
- GitHub 发布包不包含开发者或任何用户的 API Key、邮箱令牌、邮箱地址和 Obsidian 私人路径。
- 诊断故障包会自动脱敏，但分享前仍建议用户自行检查压缩包内容。

## Windows 安全提示

V3.6.0 安装包目前未配置商业 Authenticode 代码签名，因此 Windows SmartScreen 可能显示“未知发布者”。请只从本仓库的 [Releases 页面](https://github.com/wkchen92-eng/research-daily-automation/releases/latest) 下载，并在需要时核对下面的 SHA-256。

| 文件 | SHA-256 |
|---|---|
| `ResearchDaily-Setup-v3.6.0.exe` | `9923D4C15A379248BE036264A72E7110B4243FDFC062A780DDDF4EEF449DC2AF` |
| `ResearchDaily-v3.6.0-WeChat.zip` | `585A7AD0B7822F3AA7A04A0AB8113A5649296A066DFBA3A2E0D675661AB3137D` |
| `USER_GUIDE.html` | `3371F37D5105324D3CE79B42A7E0247BF244AD18C6C3EDE1B708E561A79F7FA7` |

在 PowerShell 中校验下载文件：

```powershell
Get-FileHash .\ResearchDaily-Setup-v3.6.0.exe -Algorithm SHA256
```

## 升级与卸载

- **升级**：直接运行更高版本安装包。安装器会更新程序文件，并保留 `%LOCALAPPDATA%\ResearchDaily` 中的用户配置和历史数据。
- **应用内检查**：V3.6 内置官方仓库；只有安全清单验证成功时才允许自动下载，下载完成后仍由用户手动启动安装器。
- **升级后检查**：依次执行“刷新状态 → 全面诊断 → 只生成预览”。
- **卸载**：打开“Windows 设置 → 应用 → 已安装的应用 → 科研日报 → 卸载”。默认保留用户配置，方便以后恢复使用。
- 卸载或升级前，建议在“诊断和备份”中创建一次配置备份。

## 常见问题

<details>
<summary><strong>为什么没有每天 08:00 的固定任务？</strong></summary>

这是本地部署版本。固定时间任务要求电脑在对应时间开机并处于可运行状态，可靠性反而较差。当前版本随 Windows 登录启动，并在当天尚未成功时自动生成一次。
</details>

<details>
<summary><strong>为什么安装后没有收到邮件？</strong></summary>

先在“模型与邮箱”中执行 API 和邮箱测试，再运行“全面诊断”。常见原因包括网络超时、SMTP 授权码错误、Gmail OAuth 未完成、收件地址拼写错误或当天任务已成功而被幂等保护跳过。
</details>

<details>
<summary><strong>把安装包发给别人，会使用我的 DeepSeek 额度吗？</strong></summary>

不会。公开安装包不携带发布者的 Key。每位用户必须配置自己的 DeepSeek API Key，调用和费用记在用户自己的账户中。
</details>

<details>
<summary><strong>升级安装后配置会消失吗？</strong></summary>

正常覆盖升级会保留 `%LOCALAPPDATA%\ResearchDaily` 中的配置、数据库和授权文件。如果页面暂时显示 0%，先退出旧后台进程、重新打开程序并点击“刷新状态”。
</details>

<details>
<summary><strong>可以通过微信发送吗？</strong></summary>

建议直接分享本仓库的 Release 链接。需要发送文件时可使用 `ResearchDaily-v3.6.0-WeChat.zip`；接收者必须先完整解压，再运行其中的安装程序。
</details>

## 下载与反馈

- [查看所有版本](https://github.com/wkchen92-eng/research-daily-automation/releases)
- [下载 V3.6.0](https://github.com/wkchen92-eng/research-daily-automation/releases/tag/v3.6.0)
- [提交问题或建议](https://github.com/wkchen92-eng/research-daily-automation/issues)
- [故障排查与求助](SUPPORT.md) · [隐私说明](PRIVACY.md) · [安全说明](SECURITY.md) · [更新记录](CHANGELOG.md)

> 科研日报用于辅助发现和整理研究资料，AI 生成内容可能存在遗漏或错误。重要结论请回到论文原文和正式数据库核验。

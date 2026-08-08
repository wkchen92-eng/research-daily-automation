# 安全说明

## 获取安装包

只从本仓库的 Releases 页面下载。V3.6.0 尚未配置商业 Authenticode 签名，Windows 可能显示“未知发布者”；请核对 Release 中的 SHA-256 或 `SHA256SUMS.txt`。

## 本地安全边界

- 设置中心只监听本机回环地址 `127.0.0.1`。
- 每次启动生成随机本机会话令牌，并拒绝非本机 Host/Origin。
- DeepSeek Key 和 SMTP 授权码保存在当前 Windows 用户的 Credential Manager。
- 配置备份不包含 API Key、授权码、Google OAuth 凭据或令牌。

## 报告安全问题

请不要在公开 Issue 中粘贴 API Key、授权码、OAuth JSON、令牌、完整日志或私人路径。先在软件中导出脱敏故障包并自行复查，再通过仓库 Issue 说明问题；涉及未公开漏洞时，只描述影响和复现条件，并等待维护者提供私密沟通方式。

当前维护范围是 Windows 10 x64 1809+ 与 Windows 11 x64 本地版。

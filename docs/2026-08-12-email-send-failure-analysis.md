# 科研日报无法发送邮件 —— 报错原因分析（2026-08-12）

## 一、现象

2026-08-12 上午，科研日报自动任务失败，当日邮件未发送：

- 论文来源检索（Crossref / OpenAlex）全部失败；
- 生成的日报为“空报告”（0 篇候选）；
- Gmail 邮件发送失败，重试 5 次后标记失败；
- 后续多次自动运行均在极短时间内再次失败（约 0.2 秒），不再实际检索。

## 二、关键报错原文

### 1. 论文来源检索失败

```text
HTTPSConnectionPool(host='api.crossref.org', port=443): Max retries exceeded
with url: /journals/1545-5971/works?filter=from-pub-date...
(Caused by ProxyError('Unable to connect to proxy',
NewConnectionError("HTTPSConnection(host='127.0.0.1', port=7892):
Failed to establish a new connection:
[WinError 10061] 由于目标计算机积极拒绝，无法连接。")))
```

### 2. Gmail 邮件发送失败

```text
RuntimeError: 邮件发送未完成：failed；
HTTPSConnectionPool(host='oauth2.googleapis.com', port=443):
Max retries exceeded with url: /token
(Caused by ProxyError('Unable to connect to proxy',
NewConnectionError("HTTPSConnection(host='127.0.0.1', port=7892):
Failed to establish a new connection:
[WinError 10061] 由于目标计算机积极拒绝，无法连接。")))
```

## 三、原因链分析

### 1. `requests` 库会自动读取代理环境变量

科研日报用 Python `requests` 发送 HTTPS 请求。`requests` / `urllib3` 默认读取
`HTTP_PROXY` / `HTTPS_PROXY` 环境变量并使用其中的代理，无需代码显式指定。
本机用户环境变量为：

```text
HTTP_PROXY=http://127.0.0.1:7892
HTTPS_PROXY=http://127.0.0.1:7892
```

### 2. 代理客户端未运行 → 7892 端口无人监听

`127.0.0.1:7892` 由代理客户端 `D:\Yunyun\YunyunCore.exe`（云云）提供。
当天 11:26 科研日报启动时，该代理进程尚未运行（YunyunCore 11:54:47 才启动），
因此 7892 端口没有服务监听。

`WinError 10061（由于目标计算机积极拒绝，无法连接）` 表示：TCP 连接被目标
（此处是本机 7892 端口）拒绝，即端口没有进程在监听。这是“代理配置存在，
但代理服务未运行”的典型表现。

### 3. 失败传导链

```text
代理未运行
  ├─→ Crossref / OpenAlex 请求全部 ProxyError
  │     └─→ 0 篇候选 → 生成“空日报”
  └─→ Gmail OAuth 令牌刷新失败（oauth2.googleapis.com/token）
        └─→ 无法获得有效 access_token → Gmail API 发送失败
              └─→ 重试 5 次 → outbox 标记 failed → 邮件未发送
```

### 4. “快速失败”循环的机制

失败后，程序把当天的“空结果”写入 `domain_checkpoints`（检索检查点）。
之后的运行发现当天检查点已存在（状态 success、0 篇），便直接复用空结果、
不再实际发起检索，导致每次运行都在约 0.2 秒内失败。

## 四、检索佐证（公开资料）

通过技术检索确认了以下结论：

1. `requests.exceptions.ProxyError` + `WinError 10061` = 代码配置了代理，但代理
   未运行/不可达；常见解决办法是确认代理软件运行，或对不需要代理的域名设置
   `NO_PROXY` 直连。
   - 参考：阿里云开发者社区“ModelScope 报错分析”、CSDN“requests.exceptions.ProxyError
     HTTPSConnectionPool 解决办法”（检查系统代理设置）。
2. `requests` 库通过 `HTTP_PROXY` / `HTTPS_PROXY` / `NO_PROXY` 环境变量决定代理
   行为（Windows 下 `setx` 持久化环境变量即影响该行为）。
   - 参考：Enigma Proxy“Your Proxy Works on macOS and Breaks on Linux”；
     Stack Overflow“Python's request module returns a proxy error”。
3. google-auth 库在令牌过期时调用 `credentials.refresh(request)`，请求
   `oauth2.googleapis.com/token`；网络/代理失败会直接导致 Gmail 发送失败。
   - 参考：googleapis/google-auth-library-python issues #1602 / #1530。

## 五、修复与验证

### 修复措施

1. 在用户级 `NO_PROXY` 中加入可直接访问的数据源域名：
   `api.crossref.org, api.openalex.org, api.deepseek.com, api.unpaywall.org,
   www.ebi.ac.uk, eutils.ncbi.nlm.nih.gov, api.github.com`。
   → 代理未运行时，内容检索、AI 分析、更新检查仍可直连。
2. 确认代理客户端 YunyunCore 已运行，`127.0.0.1:7892` 可正常访问
   Google / Crossref / GitHub。
3. 重置数据源熔断状态（`source_circuits` → `closed`）、删除今日空结果检查点
   （`domain_checkpoints`）与空报告缓存，使程序重新实际检索。
4. 将正式报告写入待发送队列（`outbox` → `pending`），重新投递。

### 验证结果

- 重新检索：候选 123 篇，去重 24 篇，最终入选 8 篇；
- 正式运行 `local-real-2026-08-12` 状态 **success**；
- 邮件发送成功：`email_sent: 1`，Gmail message id `19ff56413ff9cde6`
  （2026-08-12 17:53:24，收件人 wkchen92@gmail.com）；
- 独立发送验证：同一凭据刷新 OAuth 令牌后调用 Gmail API 返回 200。

## 六、结论

本次“科研日报无法发送”的直接原因是：**代理客户端未运行导致
`127.0.0.1:7892` 不可用，而程序请求全部强制走该代理，进而引发 ProxyError，
最终使来源检索与 Gmail 发送全部失败**。修复后确认代理可用、检索恢复、
邮件发送成功。

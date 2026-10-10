# 用 Tailscale 让别的设备访问媒体浏览器

> 本文记录的是 2026-10-03 在一台 macOS（Mac mini）上把「媒体浏览器」接入 Tailscale
> 之后的实际做法和运维命令。机器名 / IP / 口令都写成占位符，换机器时替换即可。

## 1. 结论：走「Tailscale IP + 端口」直连，不用 `tailscale serve`

这台机器上装的是 **Mac App Store 版 Tailscale**（bundle id `io.tailscale.ipn.macsys`，
带 `com.apple.security.app-sandbox`）。App Store 版受沙盒限制，**不支持 serve / Funnel**：

- Tailscale 官方对比表里，`Supports services collection` 一列为
  **App Store = no**、Standalone = yes —— 见
  <https://tailscale.com/docs/concepts/macos-variants>
- 实测 `tailscale serve --bg 8777` 会**无限挂起**（`serve status` 始终是 `No serve config`）。
- 另外这个 tailnet 还没开 HTTPS 证书，`tailscale cert` 直接报
  `500 Internal Server Error: your Tailscale account does not support getting TLS certs`，
  而 `serve` 的 HTTPS 模式强依赖证书 —— 就算换成 Standalone 变体也得先去后台开这一项。

所以本方案不依赖任何 Tailscale 的「对外服务」功能，只用它提供的那张私有网络平面：
媒体浏览器本来就已经监听 `0.0.0.0:8777`，Tailscale 网段天然可达。

## 2. 访问地址

服务节点：`mac-mini`，tailnet 后缀 `你的tailnet.ts.net`。

| 用途 | 地址 |
| --- | --- |
| 手机 / 其它设备（推荐，名字稳定） | `http://mac-mini.你的tailnet.ts.net:8777/` |
| 同上，等价 IP 写法 | `http://100.x.x.x:8777/` |
| 需要「改目录 / 重新扫描」等写操作 | 在地址后加 `?t=你的口令` |

- **不带 token**：可以浏览、搜索、在浏览器里播放（服务器端实时转码）、批量下载原图原视频 —— 日常够用。
- **带 token**：额外解锁「改目录 / 重新扫描」等写操作，并会在浏览器里种一个 `mb_token`
  cookie，之后同一域名不用再带参数。
- 「弹本机 VLC / 看图工具 / 重命名 / 移动文件」这类接口**永远只对本机开放**，远程就算带
  token 也不放行 —— 因为它们的落点是服务器那台电脑的桌面和素材目录。

> `100.x` 的地址只在 Tailscale 网络内可达，不是公网暴露。前提是客户端也登录了同一个 tailnet。

## 3. 为了让「部署」站得住，改了这些地方

### 3.1 `config.json`：写死口令

原来 `lan: true` 但没配 `token`，程序每次启动都会随机生成一个（`hashlib.sha1(os.urandom(16))`），
重启一次书签就失效。现在写死：

```json
{
  "lan": true,
  "port": 8777,
  "token": "你的口令",
  "extra_roots": ["/Volumes/XCS_4T/个人生活"],
  "remote_roots": []
}
```

`config.json` 已在 `.gitignore` 里，口令不会被提交。换口令就改这个值再重启服务。

### 3.2 `media_browser.py`：让访问控制认得反向代理

`_client_local()` 原本只看 TCP 对端 IP。如果哪天启用本机反向代理（`tailscale serve`、
nginx 之类），所有请求的对端都会变成 `127.0.0.1`，于是**远程客户端会被误判成本机**，
拿到弹窗、重命名、移动文件这些本机专属权限。

现在：只有当直接对端确实是 loopback 时，才去读 `X-Forwarded-For`，并且**只取最后一段**
（Go 的 `ReverseProxy` 是追加真实来源，客户端自己伪造的值在前头）。非 loopback 的对端带
`X-Forwarded-For` 一律忽略，所以局域网客户端没法靠塞一个头把自己伪装成本机。

### 3.3 `media_browser.py`：启动横幅里显示 Tailscale 地址

原来横幅只认 `socket.gethostname()` 解析出来的地址，在这台机器上只有 `192.168.x.x`
（Wi-Fi 内网），**恰恰不是远程客户端该用的那个**。现在加了一个 `tailscale_ips()`：

- 先问 `tailscale ip -4`；CLI 不在 PATH 就试 macOS 的
  `/Applications/Tailscale.app/Contents/MacOS/Tailscale`，Windows 试默认安装路径。
- **不能盲信 CLI 的 stdout**：App Store 版在 launchd 这种后台上下文里连不上 GUI 时，
  会把 `The Tailscale GUI failed to start: ... (Tailscale.CLIError error 3.)` 打到 stdout
  上而退出码仍是 0 —— 第一版就是被这个坑到，横幅里打出了一整句报错当地址。
  所以现在逐行用 `ipaddress` 验成**合法的 100.64.0.0/10 地址**才算数。
- 都拿不到就退回去 grep `ifconfig` / `ipconfig` 的输出找 CGNAT 段地址 ——
  实测 launchd 下走的正是这条兜底路。

任何一步失败都只是少打一行提示，不会影响启动。效果：

```
  局域网   : http://192.168.x.x:8777/   ← 手机 / 别的电脑直接开这个
  Tailscale: http://100.x.x.x:8777/   ← 不在同一个 Wi-Fi 也能开（客户端要登录同一 tailnet）
```

### 3.4 `~/Library/LaunchAgents/com.xcs.media-browser.plist`：常驻 + 开机自启

登录即启动、进程挂掉自动拉起（`KeepAlive`），日志写在 `~/Library/Logs/media-browser/`。
命令行里带了 `--no-open`，免得每次开机都自己弹一个浏览器窗口。

## 4. 运维命令

```bash
U=$(id -u); LAB=gui/$U/com.xcs.media-browser

# 状态 / 进程号
launchctl print $LAB | grep -E "state|pid|runs"

# 重启服务
launchctl kickstart -k $LAB

# 临时停掉（重启后 / 下次登录还会回来）
launchctl kill SIGTERM $LAB

# 彻底停用（不再自启）
launchctl bootout $LAB
rm ~/Library/LaunchAgents/com.xcs.media-browser.plist

# 重新启用
launchctl bootstrap $U ~/Library/LaunchAgents/com.xcs.media-browser.plist

# 看日志
tail -f ~/Library/Logs/media-browser/media-browser.log
```

自检：

```bash
curl -s http://127.0.0.1:8777/api/ping            # 本机
curl -s -o /dev/null -w '%{http_code}\n' \
     http://mac-mini.你的tailnet.ts.net:8777/   # 走 tailnet
```

## 5. 可选升级：换成 HTTPS

想要 `https://mac-mini.你的tailnet.ts.net/` 这种带证书的干净地址，需要两步，
都做完了 `serve` 才可用：

1. **后台开启 HTTPS 证书**：<https://login.tailscale.com/admin/dns> →
   `HTTPS Certificates` → Enable。
   （这也是 `tailscale cert` 报 `does not support getting TLS certs` 的原因。）
2. **把 Tailscale 换成 Standalone 变体**（App Store 版永远不支持 serve）：
   从 <https://pkgs.tailscale.com/stable/#macos> 下载 `.pkg` 安装。
   注意官方要求：**先删掉现有的 `Tailscale.app`、清空废纸篓、重启 Mac**，再装另一个变体 ——
   两个变体同时存在会导致扩展起不来。

之后：

```bash
TS=/Applications/Tailscale.app/Contents/MacOS/Tailscale
$TS serve --bg --yes 8777
$TS serve status
```

配合 3.2 的补丁，走 serve 的远程客户端仍然会被正确判定为远程（只读 / 要 token），
不会因为请求来自 loopback 就拿到本机权限。

## 6. 已知的边角

- `/Volumes/XCS_4T/个人生活` 这块外置盘当前**没挂载**，程序会静默跳过它；
  想看那块盘上的东西，先把盘挂上再 `launchctl kickstart -k $LAB`。
- macOS 防火墙当前是关闭的，所以没有放行问题。若以后打开防火墙，需要在
  「系统设置 → 网络 → 防火墙 → 选项」里允许 Python 接受传入连接。
- Tailscale 的 `100.x` 地址通常长期不变，但换账号 / 重新注册节点可能会变；
  书签建议用 `*.ts.net` 的 MagicDNS 名字。

---
name: starpivot-phone-control
description: 通过 StarPivot（星枢）的本机 HTTP 网关，用 uid=2000 的 hdc shell 能力操控 HarmonyOS 手机——截屏、点击、滑动、输入、UI dump、进程/应用/文件/网络管理。含 30 秒上手代码、地址探测表、超时分档、踩坑清单。当需要操作鸿蒙手机、读取屏幕内容、自动化 App 操作，或排查星枢网关连不上时使用。
license: MIT
metadata:
  version: 1.2.7.30-hdctool
  package: com.starpivot.hdctool.xs
  upstream: https://github.com/XiotenStellar67/StarPivot
  platform: HarmonyOS NEXT / API 12+
whenToUse: 用户要在鸿蒙/HarmonyOS 上做截屏、点击、滑动、输入、shell、文件/进程/应用管理，或排查「星枢网关连不上」「越跑越慢后全超时」。也用于判断 StarPivot 能否跨卓易通 proot 容器被 DSH-Go 调用。
---

# 星枢（StarPivot）手机控制技能

## 这是什么

星枢是一个 HarmonyOS 应用，把系统的 **hdc shell（uid=2000，不是 root）** 能力封装成本机 HTTP 接口，让其他程序（AI / 脚本 / App）能操控手机。

```
调用方 (AI/脚本/App)  --HTTP-->  星枢网关 :18790  --hdcd-->  uid=2000 shell
```

**执行身份是 uid=2000 shell，不是 root。** 读不到 `/data/app`，改不了系统分区，但能：
截屏、模拟点击/滑动/按键/输入、dump UI 树、管理进程、管理应用、读写文件、查看网络。

| 项 | 值 |
|---|---|
| 仓库 | https://github.com/XiotenStellar67/StarPivot |
| 技能仓库 | https://github.com/mijumiju10086/starpivot-phone-control |
| 对应版本 | **1.2.7.30+**（包名 `com.starpivot.hdctool.xs`） |
| 许可证 | MIT |

---

## 附录 A：30 秒上手（新 AI 从这里开始）

```python
import json, urllib.request

BASE  = 'http://<手机IP或127.0.0.1>:18790'
TOKEN = '<星枢「接口」页的令牌，24 位十六进制>'

def call(path, body=None, timeout=60):
    data = json.dumps(body or {}).encode()
    h = {'Content-Type': 'application/json', 'Connection': 'close'}
    if path != '/v1/ping':
        h['X-StarPivot-Token'] = TOKEN
    req = urllib.request.Request(BASE + path, data=data, method='POST', headers=h)
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return json.loads(r.read().decode('utf-8'))

# 1) 探活：ping 免 token，看 broker 是否 true
print(call('/v1/ping'))                    # {'ok':True,'broker':True,...}

# 2) 确认真可用：ping 通不代表能用，必须跑一条 shell
print(call('/v1/shell', {'cmd': 'id'}))    # uid=2000(shell) 才对

# 3) 拿能力清单：caps 里每项把点号换成斜杠就是路径
caps = call('/v1/capabilities')['caps']
# 'screen.capture' → '/v1/screen/capture'

# 4) 读 UI 树拿坐标（不要靠猜）
tree = json.loads(call('/v1/ui/dump')['json'])

# 5) 点击
call('/v1/screen/tap', {'x': 640, 'y': 1200})
```

**四条铁律**（违反任一条会出问题）：

| # | 铁律 | 后果 |
|---|---|---|
| 1 | 每次请求带 `Connection: close` | 不带会挂死，服务端一连接一请求 |
| 2 | 客户端超时 ≥ 服务端档位（见「超时与稳定性」） | 超时太短会把网关串行队列堵死，需重启才能恢复 |
| 3 | 不要并发 | 网关串行执行，并发只会互相排队 |
| 4 | 坐标从 `ui/dump` 的 bounds 取 | 目测必错，尤其不同分辨率机型 |

---

## 第一步：确认网关已开启（最容易踩的坑）

**星枢的 HTTP 网关默认是关闭的。** 不开的话所有请求都会 `connection refused`。

让用户在星枢 App 里：
1. 打开「接口」页
2. 打开「HTTP 网关」开关
3. 复制「令牌」给 AI

`/v1/shell` 是**独立开关**，默认也关着。需要执行 shell 命令时，要单独打开。

---

## 附录 B：怎么找到网关地址

星枢监听 `0.0.0.0:18790`（端口可在 App「接口」页改）。按你的位置选地址：

| 你在哪 | 用哪个地址 | 说明 |
|---|---|---|
| 同一台手机上（App 内部 / 鸿蒙原生） | `http://127.0.0.1:18790` | 最快 |
| 电脑，USB 连着手机 | `hdc fport tcp:18790 tcp:18790` → `http://127.0.0.1:18790` | 需要 hdc 可用 |
| **电脑，走手机热点** | `http://192.168.43.1:18790` | **不插 USB 也能用**，手机热点网关固定为 `.1` |
| 卓易通 / proot 容器内 | 宿主 IP `172.17.11.1`（热点网桥） | 需在「接口」页开「局域网访问」并重启网关 |
| 同局域网其他设备 | `http://<手机局域网IP>:18790` | 需开「局域网访问」 |

> 💡 **电脑不插 USB 也能控制手机**：`HeadlessWorker` 监听 `0.0.0.0:18790`，走热点即可。
> 2026-12-08 实测：`hdc list targets` 为空时，`http://192.168.43.1:18790` 照样能 shell / ui.dump / capture。
> **判断「网关挂了」之前，先确认电脑连的是不是手机热点、用的哪个 IP。**

### hdc 也能走 TCP（不插 USB）

网关挂掉时的兜底通道。hdcd 在手机上监听 `0.0.0.0:<hdcPort>`（端口随机，见 App「设置」页或 preferences）：

```powershell
hdc tconn 192.168.43.1:46315     # 输出 Connect OK
hdc list targets                 # 变成 192.168.43.1:46315  TCP  Connected
hdc shell "..."                  # 之后就和 USB 一样用
hdc file send <本地文件> /data/local/tmp/xxx
```

2026-12-08 实测：网关被 `bm install` 打断后，靠这条通道救回来的。

### 令牌

- 24 位十六进制，存在 preferences，**不会变**
- 但**换包名 / 换版本会变**（各版本 preferences 独立）
- 读法：`hdc shell cat /data/app/el2/100/base/com.starpivot.hdctool.xs/haps/entry/preferences/starpivot` → 正则 `[0-9a-f]{24}`

### 鉴权规则

| 端点 | 需要 token |
|---|---|
| `/v1/ping` | ❌ 不用 |
| 其余全部 | ✅ 必须，否则 **401** |

> ⚠️ `ping` 通 ≠ 能用。`ping` 和 `capabilities` 是纯 JS 计算，通道卡死时照样返回 `ok:true`。
> **判断真可用，要测 `/v1/shell`。**

---

## 高效操控原则（最重要）

**不要采用「每步截图 + 看图猜坐标」的低效循环。** 那是把 AI 当人眼用，既慢又不准。

### 原则 1：优先读 UI 控件树，默认不截图

```python
# 正确：一次 dump，拿到全部控件文本 + 精确 bounds
call('/v1/shell', {'cmd': 'uitest dumpLayout -p /data/local/tmp/p.xml'})
call('/v1/file/read', {'path': '/data/local/tmp/p.xml'})
# 解析 XML，拿到 button/text 的 bounds → 中心点坐标
```

**只在两种情况下截图**：
- 纯图片内容（无文本节点可读）
- 布局异常，怀疑 UI 树与实际不符

### 原则 2：先过滤再输出，别把整个 XML 塞进上下文

`dumpLayout` 出来的 XML 常有 100KB+，直接读会把上下文吃光。**必须本地过滤**：

```python
import re, json

def parse_ui(xml_text):
    """从 dumpLayout XML 提取可点击控件 + 中心坐标，过滤掉噪声"""
    out = []
    for m in re.finditer(
            r'<node[^>]*?text="([^"]*)"[^>]*?type="([^"]*)"[^>]*?bounds="\[(\d+),(\d+)\]\[(\d+),(\d+)\]"',
            xml_text):
        text, ntype = m.group(1), m.group(2)
        x1, y1, x2, y2 = map(int, m.groups()[2:])
        if not text.strip():
            continue
        out.append({
            'text': text.strip()[:40],
            'type': ntype,
            'x': (x1 + x2) // 2,
            'y': (y1 + y2) // 2,
        })
    return out

# 用法：只把「有文字的控件」喂给模型
items = parse_ui(xml)
print(json.dumps(items[:40], ensure_ascii=False))
```

**过滤规则**（按优先级）：
1. 只要 `text` 非空的节点
2. 丢掉状态栏区域（`y < 120`）
3. 丢掉 `bounds` 面积为 0 的空容器
4. 丢掉 base64 / 超长文本（截断到 40 字符）

### 原则 3：沉淀常用操作函数，别每次拼底层命令

```python
class Phone:
    """星枢常用操作封装——一次写好，后面直接调"""

    def __init__(self, base, token):
        self.base = base
        self.token = token

    def _call(self, path, body=None, timeout=60):
        import json, urllib.request
        data = json.dumps(body or {}).encode()
        h = {'Content-Type': 'application/json', 'Connection': 'close'}
        if path != '/v1/ping':
            h['X-StarPivot-Token'] = self.token
        req = urllib.request.Request(self.base + path, data=data, method='POST', headers=h)
        with urllib.request.urlopen(req, timeout=timeout) as r:
            return json.loads(r.read().decode('utf-8'))

    def ui(self):
        """读一次 UI 树，返回控件列表（已过滤）"""
        self._call('/v1/shell', {'cmd': 'uitest dumpLayout -p /data/local/tmp/p.xml'})
        raw = self._call('/v1/file/read', {'path': '/data/local/tmp/p.xml'})
        return parse_ui(raw.get('out', ''))

    def tap_text(self, text, exact=False):
        """按文字点按钮——不用猜坐标"""
        for it in self.ui():
            if (it['text'] == text) if exact else (text in it['text']):
                self._call('/v1/screen/tap', {'x': it['x'], 'y': it['y']})
                return True
        return False

    def scroll_find(self, text, max_pages=5):
        """滑动找目标，找到就返回坐标"""
        for _ in range(max_pages):
            if self.tap_text(text):
                return True
            self._call('/v1/screen/swipe',
                       {'x1': 640, 'y1': 2000, 'x2': 640, 'y2': 700, 'duration': 300})
        return False

    def hide_keyboard(self):
        """收软键盘：点空白区，不要按 Back（Back 会退页面）"""
        self._call('/v1/screen/tap', {'x': 640, 'y': 400})

    def input_at(self, x, y, text):
        """点输入框 → 填字 → 检测是否被键盘遮挡"""
        import time
        self._call('/v1/screen/tap', {'x': x, 'y': y})
        time.sleep(1.2)          # 等键盘弹起
        self._call('/v1/screen/text', {'text': text})
```

---

## 端点速查（45 个接口，实测 26 个只读端点全通）

### 探活
`/v1/ping`（免 token，看 `broker` 字段）｜`/v1/capabilities`（能力清单）

### 屏幕（7）
| 端点 | body |
|---|---|
| `/v1/screen/capture` | `{"width":1600,"height":0}` → base64 JPEG |
| `/v1/screen/tap` | `{"x":400,"y":800}` |
| `/v1/screen/swipe` | `{"x1":400,"y1":2000,"x2":400,"y2":600,"duration":300}` |
| `/v1/screen/key` | `{"key":"Back"}` 或 `{"key":3}` |
| `/v1/screen/text` | `{"text":"内容"}` |
| `/v1/screen/wake` | `{}` |
| `/v1/screen/unlock` | `{"pin":"1234"}`（pin 可省略，回落本机保存值） |

键码：`3`=HOME `4`=BACK `187`=最近任务 `224`=电源 `66`=ENTER `67`=删除

### UI 树（1）
`/v1/ui/dump` → 完整控件树（含 bounds）

### Shell（1）
`/v1/shell` `{"cmd":"..."}` —— **默认关闭**，需在「接口」页手动开

### 进程（3）
`/v1/process/list` ｜ `/v1/process/detail` `{"pid":1}` ｜ `/v1/process/kill` `{"pid":1}`

### 应用（9）
`app/list` ｜ `app/detail` ｜ `app/start` `{"bundle":"...","ability":"EntryAbility"}` ｜ `app/stop` ｜ `app/install` `{"path":"..."}` ｜ `app/uninstall` ｜ `app/clean` ｜ `app/shared` ｜ `app/patch`

> 参数名是 **`bundle`**，不是 `bundleName`

### 文件（5）
`file/list` ｜ `file/read` ｜ `file/write` ｜ `file/remove` ｜ `file/base64`

### 设备（9）
`device` ｜ `device/udid` ｜ `device/storage` ｜ `device/params` ｜ `device/memory` ｜ `device/cpu` ｜ `device/cpufreq` ｜ `device/cluster` ｜ `device/top`

### 网络（4）
`net/sockets` ｜ `net/iface` ｜ `net/traffic` ｜ `net/http`

### 日志（4）
`log/events` ｜ `log/hilog` ｜ `log/crash` ｜ `log/crashDetail`

### 虚拟屏（6，实验性）
`vs/status` ｜ `vs/create` ｜ `vs/destroy` ｜ `vs/list` ｜ `vs/start` ｜ `vs/capture`

> **个人开发者拿不到 `ACCESS_VIRTUAL_SCREEN`（system_basic）**，`available` 恒为 false。
> 不要再试。替代：外接副屏 / 第二台设备 / 纯协议调用。

---

## 超时与稳定性

### 服务端分档超时（客户端要比它长）

| 端点 | 服务端 | 建议客户端 |
|---|---|---|
| app/list | 95s | 110s |
| app/install | 65s | 80s |
| device/memory | 50s | 65s |
| capture/shell/ui-dump/file-read | 35s | 50s |
| 默认 | 18s | 30s |

> ⚠️ **客户端超时绝不能短于服务端档位**。2026-12-08 实测：用 8s 客户端超时连打
> `capture` / `device/memory` / `screen/wake`，请求在服务端仍占着串行队列，客户端已断开，
> 结果 **18790 变成「TCP connect 成功但不回任何 HTTP」，30 分钟不自愈**，只能靠重启星枢恢复。
> 记住：worker 是**串行队列**，一个卡住的请求会堵住后面全部请求。

### 探测的正确姿势（别把网关打坏）

```python
# 1) 探活只用 ping，客户端超时 10s 足够（ping 是纯 JS 计算，不受队列影响）
# 2) 探到 ping 通之后，先跑一个 shell 小命令确认通道真的活着，再上重活
# 3) 每步之间留间隔；不要在循环里密集重试
# 4) 一旦出现「connect 成功但 recv 超时」，立刻停手 —— 这是队列堵死的信号
```

**判定「队列堵死」而不是「进程死了」**：

| 现象 | 含义 |
|---|---|
| `connect` 立刻成功，`recv` 超时 | 队列堵死（listen backlog 还在，accept 后的处理卡住） |
| `connect` 被 REFUSED | 进程真的死了 / 端口没监听 |
| `connect` 超时 | 网络层不通（热点断了、IP 变了） |

### 故障排查决策树

```
连不上
├─ ping 不通 → 网关没开 / 地址错 / 端口没转发
├─ ping 通但 broker:false → 星枢没连上 hdcd，去 App 点「连接」
└─ 只有 ping 和 capabilities 通，其余 401 → 缺 token
   （注意：401 不是超时。ping 免 token，所以「ping 通」不代表配上 token 了）

ping 通但什么都超时
├─ hdc shell echo X 立刻返回 → hdcd 健康，问题在星枢 → 重启星枢
└─ 也超时 → hdcd 挂了 → 重启无线调试或重插 USB，或用 hdc tconn IP:PORT
```

### 重启星枢

```sh
hdc shell aa force-stop com.starpivot.hdctool.xs
hdc shell aa start -a EntryAbility -b com.starpivot.hdctool.xs
# 等 8~10 秒
```

**不插 USB 时怎么重启**：网关本身堵死时唯一出路是人工。让用户：
「打开星枢 → 接口页 → 关掉 HTTP 网关再打开」，或「最近任务里划掉星枢重开」。

---

## 附录 C：怎么读工作状态

App「后台」页 / `background-status.json` 里有这些字段，**别误读**：

```json
{"running":true,"serving":true,"channel":"local","port":18790,
 "heartbeatAt":<ms>,"servedCount":166,"hotspotOk":25}
```

| 字段 | 含义 |
|---|---|
| `channel` | **`local` = 走本机 hdcd 通道（正常）**；`pc` = 电脑 broker；`none` = 没通道 |
| `heartbeatAt` | 每 2 秒更新。超过 6 秒没更新 = worker 离线 |
| `servedCount` | 累计处理的请求数，能涨说明在干活 |
| `hotspotOk` | 热点保活成功次数，防热点空闲断开 |

> ⚠️ **`channel:"local"` 不代表「主 App 在服务」**，它只说明通道类型。
> 判断 worker 是否在跑：看 `/v1/ping` 返回的 `keepAlive` 是否为空
> （worker 不申请长时任务 → 空；主 App 会填 `multiDeviceConnection`），
> 以及 `hilog` 里有没有 `[StarPivotWorker] API 网关已监听`。

---

## 附录 D：1.2.7.30 修复了什么（为什么建议 1.2.7.30+）

| # | 缺陷 | 现象 | 修复 |
|---|---|---|---|
| 1 | `isInstalled()` 用裸 `exec` 读 `bm dump` | 输出 20277 字节被 700ms 静默窗口截断，`entry_test` 被截在窗口外 → 界面报「设备上还没有后台模块」，而同一屏又显示「模块 entry_test · 1739 KB」，自相矛盾 | 改用 `execMarked()`，尾部带 `@@SPEND@@` 哨兵，见到才返回 |
| 2 | `isInstalled()` 的 `versionCode` 参数从未被使用 | 系统里有任意版本的 `entry_test` 就判「已就绪」，升级后旧 worker 永不替换 | 从 dump 抠 versionCode 逐项比对；不符则走重装 |
| 3 | `multiDeviceConnection` 未在 `module.json5` 声明 | `KeepAlive` 第一档必失败，`keepAlive` 字段恒为空 | `backgroundModes` 补齐三项 |
| 4 | `/v1/device/memory` 调 `hidumper --mem` | **45 秒超时、输出为空**，并占死串行队列 | 改 `free -m` + `/proc/meminfo`，0.12 秒返回 |
| 5 | `/v1/net/traffic` 调 `hidumper --net` | **30 秒超时**，连带把后续 `/v1/shell` 拖成「鉴权无响应」 | 加 `\| head -12` 消费输出，2.9 秒返回 |

实测（1.2.7.30，26 个只读端点）：全部通过。18.6 分钟混合负载 559 次请求，失败 0。

**已知边界**：worker 与主 App 同进程。`aa force-stop com.starpivot.hdctool.xs` 会连 worker 一起杀掉，网关随之断开。正常使用（后台驻留、不从最近任务划掉）不受影响。

---

## 踩坑清单

| # | 坑 | 说明 |
|---|---|---|
| 1 | 大响应拖死事件循环 | 已修（16KB ArrayBuffer 分片）。仍建议大文件走 shell 侧过滤 |
| 2 | 中文请求体卡死 | 已修（字节级解析） |
| 3 | 无位移命令白等 | 已修（`; echo; echo @@SPEND@@` 哨兵） |
| 4 | keep-alive 挂死 | 服务端一连接一请求，**必须 `Connection: close`** |
| 5 | 截屏 ok:false | 息屏/锁屏，先 `screen/wake` |
| 6 | `/v1/shell` 报「未开启」 | 「接口」页手动开 |
| 7 | 坐标不对 | 优先 dump 取 bounds，不要目测 |
| 8 | 卓易通容器连不上 | 需开「局域网访问」；容器 NAT 可能只到 `SYN_RECV` |
| 9 | 虚拟屏不可用 | 个人开发者无解，见「虚拟屏」一节 |
| 10 | 换版本 token 变 | 各版本 preferences 独立，取 token 要按当前包路径 |
| 11 | 客户端超时太短把网关打坏 | 8s 超时连打重端点 → 串行队列堵死，30 分钟不自愈。**必须按分档超时表** |
| 12 | 没插 USB 就以为网关挂了 | 走热点 `192.168.43.1:18790` 与 USB 无关。**先看 `ipconfig` 有没有 `192.168.43.x`** |
| 13 | uitest 僵死被误判成星枢故障 | `ps` 看 `uitest start-daemon` 的 TIME+；用 `/v1/process/kill` 杀掉即可，不用重启手机 |
| 14 | `bm install` 打断网关 | 安装自己会 force-stop 应用 → 网关瞬断（`WinError 10061`）。**这是预期**，等 10s 或 `aa start` 拉回。期间用 `hdc tconn IP:PORT` 兜底 |
| 15 | 装包后 `broker:false` | 装包重置了 App 与 hdcd 的会话。`aa force-stop` + `aa start` 一次即可恢复 |
| 16 | 覆盖安装会清掉 `entry_test` | `bm install` 主包会移除旧 worker 模块。装完必须补装 worker，否则「激活后台」无从拉起 |
| 17 | 长时任务反而挡住 worker | `multiDeviceConnection` 保活让主 App 无法被 `aa force-stop` 杀掉，端口不释放 → worker 被加载进主 App 现有进程。实测这个形态**仍然稳定**（12 分钟切后台零失败） |

---

## 安全边界

- 执行身份是 **uid=2000(shell)，不是 root**
- 读不到 `/data/app`，改不了系统分区
- `/v1/shell` 是最高权限端点，用完建议关掉
- 令牌等于手机控制权，不要泄露、不要提交到代码仓库
- 开 `0.0.0.0` 监听后同网段可探测端口（但仍需令牌）

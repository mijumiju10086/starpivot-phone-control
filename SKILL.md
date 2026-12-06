---
name: starpivot-phone-control
description: 通过 StarPivot（星枢）的本机 HTTP 网关，用 uid=2000 的 hdc shell 能力操控 HarmonyOS 手机——截屏、点击、滑动、输入、UI dump、进程/应用/文件/网络管理。当需要操作鸿蒙手机、读取屏幕内容、自动化 App 操作，或排查星枢网关连不上时使用。
license: MIT
metadata:
  version: 1.2.7.26-hdctool
  package: com.starpivot.hdctool.xs
  upstream: https://github.com/XiotenStellar67/StarPivot
  platform: HarmonyOS NEXT / API 12+
---

# 星枢手机控制技能

## 这是什么

星枢（StarPivot）是一个 HarmonyOS 应用，它把系统的 **hdc shell（uid=2000，不是 root）** 能力封装成本机 HTTP 接口，让其他程序能操控手机。

```
调用方 (AI/脚本/App)  --HTTP-->  星枢网关 :18790  --hdcd-->  uid=2000 shell
```

**执行身份是 uid=2000 shell，不是 root。** 读不到 `/data/app`，改不了系统分区，但能：
截屏、模拟点击/滑动/按键/输入、dump UI 树、管理进程、管理应用、读写文件、查看网络。

仓库：https://github.com/XiotenStellar67/StarPivot
本技能对应版本：**1.2.7.26-hdctool**（包名 `com.starpivot.hdctool.xs`）

---

## 第一步：确认网关已开启（最容易踩的坑）

**星枢的 HTTP 网关默认是关闭的。** 不开的话所有请求都会 `connection refused`。

让用户在星枢 App 里：
1. 打开 App
2. 切到 **「接口」** 页
3. 打开 **「HTTP 网关」** 开关
4. 在同一页找到 **访问令牌**（形如 24 位十六进制），复制备用

> 如果 AI 能直接操作手机（本技能已连接的情况下），可以先 `GET /v1/ping` 测试，通了说明网关已开。

---

## 第二步：确定端点地址

取决于谁在调用：

### A. 同设备上的鸿蒙 App
```
http://127.0.0.1:18790
```
前提：星枢默认只监听 `127.0.0.1`。

### B. 电脑（通过 USB）
```bash
hdc fport tcp:18790 tcp:18790
```
然后电脑上访问 `http://127.0.0.1:18790`。

### C. 局域网其他设备 / 卓易通容器
1. 先在星枢「接口」页打开 **「允许局域网/容器访问」**（切到 `0.0.0.0`）
2. 网关会重启，用手机的实际 IP 访问

卓易通容器特殊情况（实测）：
- 容器内的 `127.0.0.1` 是容器自己，连不上宿主
- 要连宿主网卡 IP：
  - 开热点时：`172.17.11.1`
  - 连 WiFi 时：`172.17.1.1`
  - 蜂窝：`172.17.0.1`（不一定可用）
- **不要写死单一 IP**，要循环探测：
  ```bash
  for H in 172.17.11.1 172.17.1.1 172.17.0.1; do
    echo "== $H =="
    curl -s -m 2 -X POST http://$H:18790/v1/ping
  done
  ```
- **已知限制**：容器 NAT 可能导致 TCP 只到 `SYN_RECV`（握手不回）。这时需要容器侧配合，或在卓易通开启文件共享。

---

## 第三步：发请求

### 基本格式
- 方法：**POST**
- Body：JSON
- 头：`X-StarPivot-Token: <令牌>`、`Content-Type: application/json`
- **必须 `Connection: close`** —— 服务端一连接只处理一个请求

### curl 示例
```bash
curl -X POST http://127.0.0.1:18790/v1/shell \
  -H "X-StarPivot-Token: <你的令牌>" \
  -H "Content-Type: application/json" \
  -H "Connection: close" \
  -d '{"cmd":"echo hello"}'
```

### Python 示例
```python
import json, urllib.request

BASE = "http://127.0.0.1:18790"
TOKEN = "<你的令牌>"

def call(path, body=None, timeout=40):
    data = json.dumps(body or {}, ensure_ascii=False).encode("utf-8")
    req = urllib.request.Request(
        BASE + path, data=data, method="POST",
        headers={
            "X-StarPivot-Token": TOKEN,
            "Content-Type": "application/json",
            "Connection": "close",
        })
    with urllib.request.urlopen(req, timeout=timeout) as r:
        return json.loads(r.read().decode("utf-8"))

print(call("/v1/ping"))
```

### 返回格式
```json
{"ok": true, "code": 0, "out": "hello\n", "err": ""}
```
- `ok: false` 时看 `error` 或 `err` 字段
- `code` 是 shell 退出码

---

## 端点速查（标准版 45 个 / VS 版 51 个）

> 两版包名、版本号完全一致，只能靠 `/v1/capabilities` 是否含 `vs.*` 区分（见踩坑 §9）。下表为标准版清单，VS 版另加 6 个 `/v1/vs/*`。

### 探活与能力
| 端点 | body | 说明 |
|---|---|---|
| `/v1/ping` | `{}` | **免令牌**。返回 `{ok, service, version, port, broker}` |
| `/v1/capabilities` | `{}` | 能力清单（纯本地计算，不碰设备） |

> **重要**：`ping` 通不代表能用。必须看返回的 `broker` 字段是否为 `true`。
> `/v1/ping` 和 `/v1/capabilities` 是纯 JS 计算，设备通道卡死时它们照样返回 `ok:true`。
> **判断真可用，要测 `/v1/shell` 或 `/v1/screen/capture`。**

### 屏幕操作（7）
| 端点 | body |
|---|---|
| `/v1/screen/capture` | `{"width":1600,"height":0}` → 返回 `base64`（JPEG） |
| `/v1/screen/tap` | `{"x":400,"y":800}` |
| `/v1/screen/swipe` | `{"x1":400,"y1":2000,"x2":400,"y2":600,"duration":300}` |
| `/v1/screen/key` | `{"key":"Back"}` 或 `{"key":3}` |
| `/v1/screen/text` | `{"text":"内容","replace":false}` 注入到当前焦点输入框 |
| `/v1/screen/wake` | `{}` 唤醒屏幕 |
| `/v1/screen/unlock` | `{"pin":"1234","mode":"pin"}`　// pin 可选，不传则用本机保存值 |

常用键码：`3`=HOME，`4`=BACK，`187`=最近任务，`224`=电源，`66`=ENTER，`67`=删除

**解锁铁律**：PIN 可通过 body 传入（`pin` 字段，优先）；未传则回落星枢 App「解锁」页保存的值；两处都没有时返回 `ok:false`（`"未提供 PIN…"`），不猜、不试。无界面的后台 worker / 第三方调用方一律在 body 里带 `pin`。

### UI 树（1）
| 端点 | body |
|---|---|
| `/v1/ui/dump` | `{"raw":false}` → 返回完整 XML/JSON 控件树，含 `bounds` 和 `text` |

**坐标铁律**：优先用 `ui/dump` 的 `bounds` 中心点，不要看截图估算。
`bounds` 格式 `[x1,y1][x2,y2]`，中心 = `((x1+x2)/2, (y1+y2)/2)`。

### Shell（1）
| 端点 | body |
|---|---|
| `/v1/shell` | `{"cmd":"ls /sdcard"}` |

**默认关闭**，需在「接口」页手动打开「允许第三方应用执行 shell」。
这是最高权限端点，等于把 shell 借给任何拿到令牌的本机应用。

### 进程（3）
`/v1/process/list` `{}` ｜ `/v1/process/detail` `{"pid":1234}` ｜ `/v1/process/kill` `{"pid":1234,"signal":"TERM"}`

### 应用（9）
| 端点 | body |
|---|---|
| `/v1/app/list` | `{"system":false}` |
| `/v1/app/detail` | `{"bundle":"com.example"}` |
| `/v1/app/start` | `{"bundle":"com.example","ability":"EntryAbility"}` |
| `/v1/app/stop` | `{"bundle":"com.example"}` |
| `/v1/app/install` | `{"path":"/data/local/tmp/x.hap","replace":true}` |
| `/v1/app/uninstall` | `{"bundle":"com.example"}` |
| `/v1/app/clean` | `{"bundle":"com.example"}` 清数据 |
| `/v1/app/shared` | `{"bundle":"com.example"}` 共享库清单 |
| `/v1/app/patch` | `{"bundle":"com.example"}` quickfix 状态 |

> 参数名是 **`bundle`**，不是 `bundleName`。

### 文件（5）
| 端点 | body |
|---|---|
| `/v1/file/list` | `{"path":"/data/local/tmp"}` |
| `/v1/file/read` | `{"path":"/data/local/tmp/a.txt"}` |
| `/v1/file/write` | `{"path":"...","content":"..."}` |
| `/v1/file/remove` | `{"path":"..."}` |
| `/v1/file/base64` | `{"path":"..."}` 读成 base64 |

### 设备（9）
| 端点 | body | 说明 |
|---|---|---|
| `/v1/device` | `{}` | 设备概要 |
| `/v1/device/udid` | `{}` | 设备 UDID |
| `/v1/device/storage` | `{}` | 存储容量 |
| `/v1/device/params` | `{}` | 系统参数 |
| `/v1/device/memory` | `{}` | 内存明细（超时 50s） |
| `/v1/device/cpu` | `{}` | CPU 负载 |
| `/v1/device/cpufreq` | `{}` | CPU 频率 |
| `/v1/device/cluster` | `{}` | CPU 簇信息 |
| `/v1/device/top` | `{}` | top 快照 |

### 网络（4）
`/v1/net/sockets` `{}` ｜ `/v1/net/iface` ｜ `/v1/net/traffic` ｜ `/v1/net/http` `{"url":"https://..."}`

### 日志（4）
`/v1/log/events` `{}` ｜ `/v1/log/hilog` `{"count":200}` ｜ `/v1/log/crash` ｜ `/v1/log/crashDetail` `{"id":"..."}`

---

## 超时（重要）

服务端按端点分档超时，客户端超时要比它长：

| 端点类型 | 服务端超时 | 建议客户端超时 |
|---|---|---|
| app/list | 95s | 110s |
| app/install | 65s | 80s |
| device/memory | 50s | 65s |
| screen/capture、shell、ui/dump、file/read | 35s | 50s |
| 默认 | 18s | 30s |

---

## 踩坑清单

### 1. 大响应拖死事件循环
**旧版问题（1.2.7.26-hdctool 已修）**：单次 HTTP 响应体超过约 50KB，ArkTS 事件循环会被堵住，之后所有碰设备的端点全部超时，只有 `ping`/`capabilities` 还能回。

本版已做 16KB `ArrayBuffer` 分片发送，实测 178KB 响应 217ms 完整返回。但**仍然建议**：
- 读大文件优先用 `/v1/shell` 跑 `head`/`grep` 在设备侧过滤，只回传需要的内容
- 或走 `hdc file recv` 直接拉（PC 场景）

### 2. 中文请求体卡死（已修）
旧版按字符数算 `Content-Length`，中文 body 时字节数不符，卡 15 秒。本版改字节级解析，正常。

### 3. 无位移命令白等（已修）
`rm`、`touch`、`tap` 这类无 stdout 的命令，旧版要等 20 秒空闲超时。本版用 `; echo; echo @@SPEND@@` 哨兵，约 100ms 返回。

### 4. keep-alive 会挂死
服务端**一个连接只处理一个请求**。必须 `Connection: close`，不要用连接池。

### 5. 截屏 `ok:false`
通常是息屏/锁屏。先 `/v1/screen/wake` 或 shell 跑 `power-shell wakeup`。
鸿蒙开发者模式**禁止自动解锁**，锁屏状态下 `aa start` 会报 `Error Code:10106102`。

### 6. `/v1/shell` 报「端点未开启」
在「接口」页打开 shell 开关。这是设计上的安全限制。

### 7. 坐标不对
真机分辨率通常 `1280×2832`。如果你在看缩略图，要换算。
**永远优先 dump 取 bounds，不要目测。**

### 8. 卓易通容器连不上
见上文「C. 局域网其他设备 / 卓易通容器」。核心是：容器 NAT 可能阻断 TCP，需容器侧配合。

### 9. 虚拟屏：做不出来，别再试

**定论**：个人开发者在 HarmonyOS 上做不出虚拟屏。

**判据**：`/v1/capabilities` 里有 `vs.*` 说明是 VS 版，但 `available` 恒为 `false`。

**原因**：`ACCESS_VIRTUAL_SCREEN` 是 `system_basic`，个人 profile 的 `allowed-acls` 恒为空。

**替代方案**：
1. 外接副屏（投屏到电脑/电视）—— 系统真多一个 display，`uitest -d <displayId>` 直打副屏，不占主屏
2. 第二台设备 —— 一台控、一台被控，最干净
3. 纯协议调用 —— 不走 UI，需逐个 App 适配

---

## 排查流程

### 连不上
```
1. ping 通吗？      → 不通：网关没开 / 地址错 / 端口没转发
2. broker 是 true？ → 不是：星枢没连上 hdcd，去 App 点「启动」
3. shell 通吗？     → 不通：事件循环卡死，重启星枢
```

### ping 通但什么都超时
```bash
# 判断是星枢卡死还是 hdcd 挂了
hdc shell echo HDC_ALIVE
```
- 立刻返回 → hdcd 健康，问题在星枢，重启星枢 App
- 也超时 → hdcd 挂了，重启无线调试或重插 USB

### 重启星枢
```bash
hdc shell aa force-stop com.starpivot.hdctool.xs
hdc shell aa start -a EntryAbility -b com.starpivot.hdctool.xs
# 等 8~10 秒
```

### 无线调试端口变了
`hdcd` 重启后端口会变（如 38343 → 38201 → 46315）。
星枢有自动全段扫描（32768~61000），但需要几秒。用 `hdc shell netstat -an | grep LISTEN` 看实际端口。

---

## 安全提醒

- **令牌等于手机控制权**，不要泄露、不要提交到代码仓库
- `/v1/shell` 是最高权限端点，用完建议关掉
- 开启 `0.0.0.0` 监听后，同网段设备能探测到端口（但仍需令牌）
- 星枢执行身份是 uid=2000，不是 root，无法绕过系统权限

---

## 附：常用操作模板

### 打开 App 并等它起来
```python
call("/v1/app/start", {"bundle": "com.example", "ability": "EntryAbility"})
time.sleep(3)
d = call("/v1/ui/dump")
# 从 d["json"] 里找目标控件
```

### 按文字点按钮
```python
import re, json
d = json.loads(call("/v1/ui/dump")["json"])
def find(text):
    def walk(n):
        a = n.get("attributes", {})
        if a.get("text") == text:
            b = a.get("bounds", "")
            m = re.match(r"\[(\d+),(\d+)\]\[(\d+),(\d+)\]", b)
            if m:
                x1, y1, x2, y2 = map(int, m.groups())
                return ((x1+x2)//2, (y1+y2)//2)
        for c in n.get("children", []):
            r = walk(c)
            if r: return r
        return None
    return walk(d)

pos = find("确定")
if pos:
    call("/v1/screen/tap", {"x": pos[0], "y": pos[1]})
```

### 截屏存盘
```python
import base64
r = call("/v1/screen/capture", {"width": 1000, "height": 0})
open("shot.jpg", "wb").write(base64.b64decode(r["base64"]))
```

### 输入文字（稳的做法）
```python
# 1. 先点击输入框让它获得焦点
call("/v1/screen/tap", {"x": 640, "y": 2650})
time.sleep(2)   # 等键盘弹起，中间不要 dump

# 2. 输入
call("/v1/screen/text", {"text": "要输入的内容"})

# 3. 收键盘：点空白区，不要按 Back
call("/v1/screen/tap", {"x": 640, "y": 800})
```

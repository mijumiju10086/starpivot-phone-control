---
name: starpivot-phone-control
description: 通过 StarPivot（星枢）的本机 HTTP 网关，用 uid=2000 的 hdc shell 能力操控 HarmonyOS 手机——截屏、点击、滑动、输入、UI dump、进程/应用/文件/网络管理。含 30 秒上手代码、地址探测表、超时分档、踩坑清单，以及「一次思考跑一整段脚本」的提速方法论（真机 78 步 106 秒）。当需要操作鸿蒙手机、读取屏幕内容、自动化 App 操作，或排查星枢网关连不上、手机端 AI 比电脑端慢时使用。
license: MIT
metadata:
  version: 1.2.7.38-hdctool
  package: com.starpivot.hdctool.xs
  upstream: https://github.com/XiotenStellar67/StarPivot
  platform: HarmonyOS NEXT / API 12+
whenToUse: 用户要在鸿蒙/HarmonyOS 上做截屏、点击、滑动、输入、shell、文件/进程/应用管理，或排查「星枢网关连不上」「越跑越慢后全超时」「手机端 AI 操控比电脑端慢很多」。也用于判断 StarPivot 能否跨卓易通 proot 容器被 DSH-Go 调用。
---

# 星枢（StarPivot）手机控制技能

> [!] 本版必读（2026-12-13 真机修订 · 提速硬规范）
>
> 下面 5 条都是**实测推翻了旧结论**，照旧写法会直接失败或慢 3–5 倍：
>
> | # | 旧写法（错 / 慢） | 正确写法（快且稳） | 依据 |
> |---|---|---|---|
> | 1 | `key 3` 当 HOME、`key 4` 当 BACK | **`key 1` 当 HOME、`key 2` 当 BACK**（3/4 是 Android 编号，按下去毫无反应）；**注意在虚拟屏（`displayId > 0`）里 `Home`/`Power`/`Sleep`（`1`/`3`/`18`/`2600`）全部硬拦截返回 `400`，回首页请用 `open` 或 `acts:"app 包名"`** | 真机实测 |
> | 2 | 用 `bundleName` 过滤子节点 | 见下方 `SP-FIX-BUNDLE-FILTER`；244 节点里只有 1 个带 bundleName | 真机实测 |
> | 3 | `sleep(2)` 或自写 `while ui/dump` 轮询等界面 | **严禁自写 `while ui/dump` 循环**（实测白耗 49–73 秒）！一律改用 **`/v1/ui/wait`**（`{"anyText":["搜索","消息"]}` 或不传 text 等节点稳定 ±1） | HiLog 实测 |
> | 4 | 点一次就 `dump` 一次、每步单开一轮对话 | **一条 `ui/act` 合并多步**（`{"steps":"taptext 搜索; wait 350; clear; text STAR; wait 500"}`）+ `/v1/ui/find` 精确找控件；减少模型往返次数（每次模型思考耗时 3–8 秒，占总耗时 82%） | HiLog 实测 |
> | 5 | 聊天回车直接发消息 / 容器内查 `app/list` 切回 | **搜索框用 `textenter`（或 `enter:true`）直接提交；QQ/微信等聊天框回车是换行，必须在 `ui/act` 末尾加 `taptext 发送`（或 `tapid sendBtn`）**。若你在卓易通容器（如 DSH Go）里运行，容器 App 不在 `app/list` 内，别遍历找自己切回 | 真机实测 |
>
> **【防过度思考·极速执行提示词】（可直接复制给任何正在操控手机的 AI 当系统提示）**：
>
> ```text
> 你在用手机自动化执行具体任务，不是在做研究。严格执行以下提速纪律：
> 1. 不要预写长篇计划、不要复述规则或工具文档，每次思考控制在 3 行以内，直接发工具调用。
> 2. 已知目标 App 包名时，第一步直接调用 REST `POST /v1/screen/virtual`（MCP 为 `star_screen_virtual`）传 `{"action":"open","bundle":"包名"}`（默认 auto_pip 自动弹画中画小窗，pipVisible:true 即小窗已真实可见），不要先调 app/list 查包名、不要先截图试探。
> 3. 建屏后作用域已自动锁在虚拟屏，后续 `ui/act` / `tap` / `swipe` / `ui/dump` **无需传 displayId**（显式 `displayId:0` 才操作物理主屏）。上一步返回的 lines 编号表直接用来点编号（acts 用 `c 编号`），只要回执 changed:true 就不要额外 dump 或截图反复确认。
> 4. 能确定的连续动作合并到一条 acts 字符串一次跑完（例：`{"acts":"w 搜索; u 300; x 蓝牙耳机; k enter"}`），不要一步一次对话往返。
> 5. 报错处理：先看返回的 hint 字段按提示改一次；同一个动作失败两次立刻换坐标点击或向用户求助，严禁连续重试 3 次同一动作（尤其严禁连按返回键试错）。
> 6. 虚拟屏里：禁用全局 Home / Power / Sleep 键（`1`/`3`/`18`/`2600` 及组合键一律返回 400），回首页用 open 或 `acts:"app 包名"`；若收到 409 且 virtualScreenEmpty:true，说明虚拟屏里的 App 已被退出，重新 open 即可，切勿继续点或按返回键。收到 409 锁屏说明请让用户解锁屏幕（不是缺 ACL）。
> ```

> **两个必读模板文件，写脚本前先看**：
> - `references/control-playbook.md` —— 正确写法硬模板（照着抄就能跑通，30–60 秒级完成）
- `references/virtual-screen-ai-guide.md` —— **虚拟屏 + 画中画小窗完整 AI 教程**（鸿蒙本机 / DSH-Go 容器 / 电脑三端地址、`open` 一步直达模板、`auto_pip`/`silent` 模式、作用域锁定、`acts` 副作用可见）
- `references/error-codes.md` —— **错误码完整速查表（AI 排障必读）**：HTTP 状态码、MCP `-32xxx` 码、400/404 具体文案、虚拟屏 `201/801/1400001`、画中画 `1300013`（宿主窗口未显示）/`1300034`、AMS `2097177`/`10104001`、BMS `9568xxx` 全系、SSRF `blocked-host` 与 `uitest` CLI 文本报错全收录
> - `references/uitest-facts-and-cross-project-lessons.md` —— uitest 事实表 + 7 个 GitHub 同类项目的可借鉴做法
>
> **核心提速四件套**（把 240 KB 交互压成 < 2 KB、把 20 轮对话压成 2–4 次）：
> - `/v1/ui/wait` `{"anyText":["搜索","消息"],"timeout":12000}` → 设备侧轮询等页面就绪（**1 次请求替代 10–20 次 `dump`**）
> - `/v1/ui/find` `{"text":"WLAN"}`（或 `{"id":"sendBtn"}`）→ 只回命中节点，**~113 B**
> - `/v1/ui/act` `{"steps":"tap 640 1400; wait 350; clear; text 你好; taptext 发送"}` → 多步连续执行 + 回新界面 `view`
> - `/v1/ui/dump` `{"mode":"text"}` → 仅回带文字/`id`/可点击控件清单（**~2 KB**，非必要别用全量 `{}` 240 KB）
>
> **2026-12-27 起的最快路径与虚拟屏能力（1.2.7.38 真机实测）**：
> - `POST /v1/ui/dump {"mode":"numbered"}` → 回 `seq` + `lines`（`3|Button|发送|640,2200|click`），一次 dump 拿编号；
> - `POST /v1/app/list {"namesOnly":true,"filter":"settings"}` → 轻量包名列表 + 60s 缓存（`bm dump -a` 80ms，**禁止**为了找包名反复拉全量 `-a -l`）；
> - `POST /v1/ui/act {"steps":"tap 3"}` → 15 秒内直接按编号点（动作后立即作废），**省掉一次 ~950ms 重 dump**；
> - `POST /v1/ui/act {"acts":"«click!511,413»«type!\"你好\"»"}` 或 `{"acts":"c 511,413; w 发送; u 300"}` → 超短动作串，token 降到原来的 1/5；
> - `POST /v1/screen/capture {"since":"last"}` → 没变化只回 `unchanged:true`，省掉 100–300KB base64；
> - **虚拟屏 + 画中画小窗**：签入 `ACCESS_VIRTUAL_SCREEN` ACL 后，用 `POST /v1/screen/virtual` 的 **`{"action":"open","bundle":"包名"}` 一步直达**（自动建屏或复用现有屏 → 启动目标 App → 等就绪 → **直接返回编号 UI 列表 `lines`**），再配 `mode` 切换 **`auto_pip`（自动小窗旁观）** 或 **`silent`（后台静默，绝不打断用户）**。
>
> **快慢双环（照 MiniSkydive 的 System 1 / System 2）**：
> - **快环**：已知终点动作 → `ui/act {"acts":"...","verify":false,"view":"none"}`，不等回读，一步 ~200–400ms；
> - **慢环**：需要确认结果 → `ui/act {"view":"diff"}` 或 `dump mode:"numbered"`，只在快环返回 `changed:false` / 找不到编号 / 弹未知框时升级；
> - **不要**每步都 dump：`tap N` 只在下发动作前用一次编号表；动作后表立即作废是刻意设计，别试图复用旧编号。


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
| 对应版本 | **1.2.7.38+**（包名 `com.starpivot.hdctool.xs`，53 个规范 HTTP 端点） |
| 许可证 | MIT |

---

## 常见错误码速览（完整版必读 `references/error-codes.md`）

> **排障第一步**：凡返回 JSON 里带 `hint` 字段，**直接按 `hint` 做**（网关已自动为已知底层错误附带修复建议）。
> **铁律**：HTTP 200 不一定业务成功（看 `ok` 与 `out` 里有没有 `error:`）；`uitest` 报 `Invalid display id.` 时退出码也是 0！

| 码 / 文本 | 含义 | 一句话处理 |
|---|---|---|
| `401` / `-32001` | 令牌缺失或不匹配 | 核对 `X-StarPivot-Token` 头与星枢「中枢」32 位令牌 |
| `409` `virtualScreenEmpty:true` | 虚拟屏内的 App 已被返回键退出成空白画布 | 重新调 `open`（带 `bundle`）或 `acts:"app 包名"`，**切勿继续按返回键** |
| `409` 处于锁屏/息屏状态（`err 201`） | 锁屏/息屏时系统拒绝建屏（**不是缺 ACL**） | 请用户点亮并解锁屏幕后再调 `open` |
| `403` + `err 201` / `ACCESS_VIRTUAL_SCREEN` | 解锁态仍报 `201`，包缺虚拟屏 ACL 签名权限 | 换带 `ACCESS_VIRTUAL_SCREEN` 的 Debug ACL 签名包（重试代码无效） |
| `400` 虚拟屏禁止全局按键 | 在虚拟屏发了 `Home`/`Power`/`Sleep`（`1`/`3`/`18`/`2600` 或组合键） | 整批已拦截零副作用；回首页改用 `open` 或 `acts:"app 包名"` |
| `403` + `blocked-host` | `/v1/net/http` 禁止访问内网/回环（SSRF 防护） | 调星枢本机接口请直接发 HTTP 到 `BASE`，别绕道 `/v1/net/http` |
| `404` 未找到应用 / 包名错 | `bundle` 写错或未安装 | 用 `POST /v1/app/list {"namesOnly":true,"filter":"关键词"}` 查真包名 |
| `404` 指定的 displayId 不存在 | 传了已销毁或不存在的 `displayId` | 去掉 `displayId` 调 `open` 让星枢自动建屏（当前作用域会自动锁定新屏） |
| `400` `displayId=0 是物理主屏` | 在 `open` 里传了 `displayId:0` | `open` 里省略 `displayId`；想点主屏请在 `ui/act` 里显式传 `displayId:0` |
| `400` `acts 解析失败` / `acts、flow 与 steps 互斥` | `acts` 格式错或参数混传 | 只传一个；用 `c x,y`（坐标）、`c 5`（编号5）、`w 文字`、`x 文本`、`k back`、`u 300` |
| `503` `gateway busy` / `-32002` / `-32003` | 队列满或排队超时（未执行） | 串行请求，等 1 秒单条重发 |
| `-32004` / `504` `gateway timeout` | 执行超时（`-32004` 时动作可能已部分执行！） | **先 `ui/dump` 或截图确认现场再决定下一步**，绝不盲目重发 tap/text |
| `2097177` | AMS 拦截后台自启动 | 改用 `POST /v1/screen/virtual` `open`（内置 uid=2000 shell + `--pi displayId` 绕过） |
| `10104001` | Ability 不存在（包名错 / Ability 名错 / `-m` 模块名错） | 别自己编 `-a` 或 `-m`；用 `open` 或 `aa start -b <包名> -a <bm查出的mainAbility>`（不带 `-m`） |
| `9568322` `not trusted app source` | `app_gallery` 市场包被拿去侧载 | **终局，别重试**；换 Debug ACL 包侧载 |
| `9568257` / `9568269` / `9568289` / `9568273` | pkcs7 签名不符 / 路径权限无效 / ACL 未获批 / 版本冲突 | `9568269` 可 `chmod 644` 重试；其余重签匹配证书或核对 profile |
| `1300013`（底层 `mainWindow is not shown` / WMS `1010`） | 星枢宿主窗口在后台未显示，系统拒绝创建 PiP（多数不是权限开关问题） | 用 `POST /v1/screen/virtual` `open`（会自动短暂拉起宿主窗口挂载小窗再切回原 App） |
| `1300034` | 与已有悬浮窗冲突 | 先 `destroy` 关旧小窗再 `open` |

---

## 附录 A：30 秒上手（新 AI 从这里开始）

```python
import json, urllib.request, urllib.error

# 本机直连 http://127.0.0.1:18790；卓易通容器内用 http://172.17.11.1:18790；电脑热点用 http://192.168.43.1:18790
BASE   = 'http://<手机IP或127.0.0.1>:18790'
TOKEN  = '<星枢「中枢」页的令牌，32 位十六进制>'
OPENER = urllib.request.build_opener(urllib.request.ProxyHandler({}))  # 禁用代理，防内网被劫持

def call(path, body=None, timeout=60):
    data = json.dumps(body or {}).encode('utf-8')
    h = {'Content-Type': 'application/json', 'Connection': 'close'}
    if path != '/v1/ping':
        h['X-StarPivot-Token'] = TOKEN
    req = urllib.request.Request(BASE + path, data=data, method='POST', headers=h)
    try:
        with OPENER.open(req, timeout=timeout) as r:
            return json.loads(r.read().decode('utf-8'))
    except urllib.error.HTTPError as e:
        # 失败响应同样是 JSON（含 error 与 hint），不要直接丢掉！
        return json.loads(e.read().decode('utf-8'))

# 1) 推荐首选：虚拟屏一步直达（自动建屏/复用小窗 -> 启动 App -> 直接回编号 UI 列表 lines）
r = call('/v1/screen/virtual', {'action': 'open', 'bundle': 'com.huawei.hmos.calculator'})
print(r.get('displayId'), r.get('pipVisible'), r.get('lines')[:5])

# 2) 在虚拟屏操作（作用域已自动锁定，无需传 displayId；回执自带 changed / mainScreenChanged / 新 lines）
r2 = call('/v1/ui/act', {'acts': 'w 1; w +; w 2; w ='})
print(r2.get('changed'), r2.get('lines')[:5])

# 3) 收尾销毁虚拟屏与小窗，作用域自动回主屏
call('/v1/screen/virtual', {'action': 'destroy'})

# 4) 如需显式读物理主屏 UI 树（注意：默认 mode 返回轻量 nodes，只有 mode:'json' 才有 'json' 字段！）
d_num = call('/v1/ui/dump', {'mode': 'numbered', 'displayId': 0})
print(d_num.get('lines')[:5])
# 需要原始完整 JSON 树时务必显式传 mode='json'：
# tree = json.loads(call('/v1/ui/dump', {'mode': 'json', 'displayId': 0})['json'])
```

**四条铁律**（违反任一条会出问题）：

| # | 铁律 | 后果 |
|---|---|---|
| 1 | 每次请求带 `Connection: close` | 不带会挂死，服务端一连接一请求 |
| 2 | 客户端超时 ≥ 服务端档位（见「超时与稳定性」） | 超时太短会把网关串行队列堵死，需重启才能恢复 |
| 3 | 不要并发 | 网关串行执行，并发只会互相排队 |
| 4 | 坐标从 `ui/dump` 的 bounds 取 | 目测必错，尤其不同分辨率机型 |

**第五条铁律（最容易忽略、代价最大）**：

| 5 | **一次思考跑一整段脚本，不要一步一步问** | 逐步对话 10 步要 40~90 秒；写成一段脚本只要 7~10 秒。详见「原则 0」 |

> 真机基准：78 步跨应用长任务链 **106 秒**（0.703 秒/步）。你的脚本如果跑同样步数要 5 分钟，问题在调用节奏，不在网关。

---

## 第一步：确认网关已开启（最容易踩的坑）

**星枢的 HTTP 网关默认是关闭的。** 不开的话所有请求都会 `connection refused`。

让用户在星枢 App 里（**1.2.7.31 起只有「中枢 / 终端 / 接入AI / 关于」四栏，网关相关全在「中枢」**）：
1. 切到「中枢」页
2. 打开「HTTP 网关」开关
3. 复制「令牌」给 AI

`/v1/shell` 是**独立开关**，默认也关着。需要执行 shell 命令时，在同一个「中枢」页里单独打开。
跨应用长任务（在微信/设置等外部应用里停留超过 ~20 秒）建议顺手点「中枢」页的 **「激活后台」**，见附录 E。

---

## 附录 B：怎么找到网关地址

星枢监听 `0.0.0.0:18790`（端口可在 App「中枢」页改）。按你的位置选地址：

| 你在哪 | 用哪个地址 | 说明 |
|---|---|---|
| 同一台手机上（App 内部 / 鸿蒙原生） | `http://127.0.0.1:18790` | 最快 |
| 电脑，USB 连着手机 | `hdc fport tcp:18790 tcp:18790` → `http://127.0.0.1:18790` | 需要 hdc 可用 |
| **电脑，走手机热点** | `http://192.168.43.1:18790` | **不插 USB 也能用**，手机热点网关固定为 `.1` |
| 卓易通 / proot 容器内 | 宿主 IP `172.17.11.1`（热点网桥） | 需在「中枢」页开「局域网访问」并重启网关 |
| 同局域网其他设备 | `http://<手机局域网IP>:18790` | 需开「局域网访问」 |

> 💡 **电脑不插 USB 也能控制手机**：`HeadlessWorker` 监听 `0.0.0.0:18790`，走热点即可。
> 2026-12-08 实测：`hdc list targets` 为空时，`http://192.168.43.1:18790` 照样能 shell / ui.dump / capture。
> **判断「网关挂了」之前，先确认电脑连的是不是手机热点、用的哪个 IP。**

> ⚠️ **容器网桥不需要 Wi-Fi，但需要星枢进程活着**。
> 2026-12-09 实测：手机 **只开个人热点、Wi-Fi 关闭** 时，`ifconfig` 里 `anco-wlan1` 依然挂着 `172.17.11.1`，
> 容器 `172.17.11.2` 到宿主的 ping 仍为 `1 ms` 0% 丢包。此时若 `172.17.11.1` / `192.168.43.1` **全部超时**，
> 根因几乎都是 **星枢主进程在后台被系统冻结**（`/proc/<pid>/cgroup` 为 `1:freezer:/Frozen`，
> 内核 `Recv-Q` 里堆着已握手但没人读的请求），**不是「关 Wi-Fi 断桥」**。
> 处置：`aa start -a EntryAbility -b com.starpivot.hdctool.xs` 拉回前台，或按附录 E 开「激活后台」。

### hdc 也能走 TCP（不插 USB）

网关挂掉时的兜底通道。hdcd 在手机上监听 `0.0.0.0:<hdcPort>`（端口随机，见 App「中枢」页或 preferences）：

```powershell
hdc tconn 192.168.43.1:46315     # 输出 Connect OK
hdc list targets                 # 变成 192.168.43.1:46315  TCP  Connected
hdc shell "..."                  # 之后就和 USB 一样用
hdc file send <本地文件> /data/local/tmp/xxx
```

2026-12-08 实测：网关被 `bm install` 打断后，靠这条通道救回来的。

### hdc 端口从哪来：必须开「无线调试」

- `hdcd` 只在 **开发者选项 → 无线调试已开启** 时才在 `127.0.0.1` / `0.0.0.0` 上开 TCP 端口；
  **只开「USB 调试」不开「无线调试」，本机回环上没有任何 hdc 端口**，星枢必然连不上。
- 部分机型在「既没连 Wi-Fi、也没开个人热点」时会灰掉「无线调试」。此场景**开个人热点**即可点亮它
  （热点不要求能上外网，连一个无外网的路由器 Wi-Fi 同样可以）。
- 首次连接会弹「始终允许此设备调试」，点一次即可，之后不需要电脑参与配对。

### 令牌

- **1.2.7.33 起是 32 位十六进制**（CSPRNG 生成）；1.2.7.32 及更早是 24 位。两种都认：正则 `[0-9a-f]{24,32}`
- 存在**应用级 files**（不再是 preferences）：`/data/app/el2/100/base/<包名>/files/api-config.json` 的 `token` 字段
- **换包名 / 换版本会变**（各版本数据独立）；1.2.7.33 起弱令牌（历史默认值 / 过短 / 全同字符）会被自动换成新的 32 位
- 读法：`hdc shell cat /data/app/el2/100/base/com.starpivot.hdctool.xs/files/api-config.json`

### 鉴权规则

| 端点 | 需要 token |
|---|---|
| `/v1/ping`（仅回环 127.0.0.1，默认） | ❌ 不用，返回 `ok/service/version/port/broker/keepAlive` |
| `/v1/ping`（**开了「局域网访问」= 0.0.0.0 时**） | ❌ 免 token，但**只回** `{"ok":true,"service":"starpivot"}`；要全字段必须带 token |
| 其余全部 | ✅ 必须，否则 **401** |

> ⚠️ `ping` 通 ≠ 能用。`ping` 和 `capabilities` 是纯 JS 计算，通道卡死时照样返回 `ok:true`。
> **判断真可用，要测 `/v1/shell`。**

> 💡 **`ping` 的 `keepAlive` 字段从 1.2.7.33 起才有意义**：
> `"dataTransfer"` = 后台托管已挂上长时任务；`""` = 没挂上（前台模式，或申请失败）。
> 判断后台是不是真的被托管，看这个字段比看进程列表可靠。

---

## 高效操控原则（最重要，先读完这节再动手）

**不要采用「每步截图 + 看图猜坐标」的低效循环。** 那是把 AI 当人眼用，既慢又不准。

---

### 原则 0：**一次思考跑一整段脚本 —— 这是快与慢的唯一天壤之别**

这是 2026-12-09 真机对照测出来的最大差距，**比其它所有优化加起来都重要**。

| 做法 | 10 步操作的真实耗时 | 原因 |
|---|---|---|
| **逐步对话**（每步一次模型思考 + 一次工具调用） | **40~90 秒**，还容易在第 4 步跑偏 | 每轮思考 3~8 秒；每轮都要把 UI 树重新读进上下文 |
| **一段脚本连续跑**（一次思考 → 一次 `pwsh`/`python` 执行 10~78 步） | **7~10 秒** | 网络往返 ~0.7 秒/步，模型只思考一次 |

实测基准（VYG-AL30，`http://192.168.43.1:18790`）：
**78 步跨应用长任务链（含设置页后台驻留 35 秒）= 106.39 秒，单步 0.028~1.581 秒，平均 0.703 秒。**

**所以正确姿势永远是**：

```
想清楚要做什么 → 一次性写出整段 Python → 跑一次 → 只看失败项 → 定点修
```

```python
# ✅ 正确：一个脚本里跑完「切tab→点输入框→输文本→执行→验证→清屏→切下一个tab」
steps = [
    ('tap 终端',      '/v1/screen/tap',  {'x': 496, 'y': 2618}, None),
    ('dump 终端',     '/v1/ui/dump',     {},                    '执行'),
    ('tap 输入框',    '/v1/screen/tap',  {'x': 514, 'y': 587},  None),
    ('输入命令',      '/v1/screen/text', {'text': 'uname'},      None),
    ('收起键盘',      '/v1/screen/key',  {'key': 'Back'},       None),
    ('点执行',        '/v1/screen/tap',  {'x': 1113, 'y': 587}, None),
    ('验证结果',      '/v1/ui/dump',     {},                    '完成 · exit 0'),
]
for name, path, body, expect in steps:
    c, d, dt = post(path, body, timeout=35)
    ok = c == 200 and d.get('ok') is True
    if expect:
        ok = ok and expect in json.dumps(d, ensure_ascii=False)
    print(f'[{"PASS" if ok else "FAIL"}] {name} {dt:.3f}s')
    time.sleep(0.5)
```

```python
# ❌ 错误：每步都单独问一次模型
call('/v1/screen/tap', {'x': 496, 'y': 2618})   # ← 然后停下来等模型回复
call('/v1/ui/dump')                              # ← 再停下来等模型回复
```

**四条配套纪律**（都是真机踩出来的）：

1. **脚本里自带验证，不靠肉眼**。每步带一个 `expect` 断言，打印 `PASS/FAIL`，你只看失败那几行。
2. **失败不中断整条链**。用 `try/except` 包住单步，记 FAIL 继续跑，最后统一看汇总——否则一处 FAIL 就要重跑 78 步。
3. **UI 树只在脚本内解析，不要 dump 出来给模型看**。`ui/dump` 常 80~180KB，喂进上下文既慢又碎。
   脚本里 `json.loads` 后只 `print` 命中的 3~5 个控件即可。
4. **一次批量 = 一个 `pwsh` / `python` 进程**。进程启动开销 (~0.3s) 远比一次模型思考 (3~8s) 便宜，别省。

> **手机端 AI 慢的具体表现与解法**：
> 如果它一次只发一个请求、每步都要读整棵 UI 树、还要截图判断——
> 那不是星枢慢（网关本身 0.03~1.5 秒/次），是**调用节奏**慢。
> 让它按上面这个模板改成「一次思考跑一段」，速度立刻与电脑端拉平。

### 原则 1：优先读 UI 控件树，默认不截图

```python
# 正确：一次 dump，拿到全部控件文本 + 精确 bounds
call('/v1/shell', {'cmd': 'uitest dumpLayout -p /data/local/tmp/p.xml'})
call('/v1/file/read', {'path': '/data/local/tmp/p.xml'})
# 解析 XML，拿到 button/text 的 bounds → 中心点坐标
```

**只在三种情况下截图**：
- 纯图片内容（无文本节点可读）
- 布局异常，怀疑 UI 树与实际不符
- **要确认「当前前台到底是哪个 App」**（见原则 6，这是最容易翻车的地方）

### 原则 2：先过滤再输出，别把整个 XML 塞进上下文

`dumpLayout` 出来的 XML 常有 100KB+，直接读会把上下文吃光。**必须本地过滤**。

> **更硬的规矩：把 UI 树解析写在脚本里，只 print 你要的那几行。**
> `/v1/ui/dump` 在真机上返回 80~180KB（星枢自己的首页 112KB、系统设置 169KB）。
> 一旦这坨东西进了模型上下文，光读它就要好几秒，而且后续每轮都会重复计费——
> 这比网络往返慢一个数量级。对照做法：
>
> ```python
> # ✅ dump 在脚本里消化，只 print 命中项（注意必须显式传 mode='json' 才返回 'json' 字段；默认返回轻量 'nodes'）
> d = call('/v1/ui/dump', {'mode': 'json'})
> tree = json.loads(d['json'])
> hits = find_text(tree, ['中枢', '终端', '接入AI', '关于'])   # 只返回这 4 条
> print(hits)          # 150 字节进上下文
> ```
>
> ```python
> # ❌ 把整棵树 print 出来，让模型自己找
> print(json.dumps(tree, ensure_ascii=False))    # 112KB 进上下文，每轮重复
> ```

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
2. 丢掉状态栏区域（如 `y2 <= real_h * 0.045`）
3. 丢掉 `bounds` 面积为 0 的空容器
4. 折叠 base64 / 超长文本（如含 `iVBOR` 或 `==` 且长度 > 60 替换成 `<base64_img>`，其余截断到 40 字符）
5. 按 `(y1, x1)` 从上到下、从左到右排序输出
6. **只取前 N 条**（N=20~40）。真机实测：一个页面有文字的控件 60~200 个，
   但真正要点的往往在前 40 条里；全量喂进去纯属浪费上下文

**`find_text` —— 最常用的一行工具**（比 `parse_ui` 更省，直接按关键词命中）：

```python
def find_text(tree, keywords, exact=False, min_y=0, max_y=99999):
    """在 UI 树里按文本找控件，返回 [{text, x, y, type, bounds}]。
    keywords: 字符串或列表；exact=False 时用子串匹配。"""
    if isinstance(keywords, str):
        keywords = [keywords]
    out = []

    def walk(n):
        if not isinstance(n, dict):
            return
        a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n
        t = str(a.get('text', '') or a.get('description', '') or '').strip()
        b = a.get('bounds') or ''
        if t and b:
            hit = (t in keywords) if exact else any(k in t for k in keywords)
            if hit:
                m = re.match(r'\[(-?\d+),(-?\d+)\]\[(-?\d+),(-?\d+)\]', b)
                if m:
                    x1, y1, x2, y2 = map(int, m.groups())
                    if (x2 - x1) > 0 and (y2 - y1) > 0 and min_y <= (y1 + y2) // 2 <= max_y:
                        out.append({'text': t[:40], 'type': a.get('type', ''),
                                    'x': (x1 + x2) // 2, 'y': (y1 + y2) // 2, 'bounds': b})
        for c in n.get('children') or []:
            walk(c)

    walk(tree)
    return out
```

> ⚠️ **`attributes` 兼容坑**（2026-12-09 实测踩到）：星枢 `/v1/ui/dump` 的节点
> **有些带 `attributes` 字典，有些是扁平结构（`text`/`bounds` 直接挂在节点上）**。
> 只按 `node['attributes']['text']` 取会漏掉一半控件，表现为「明明看到了却报 node not found」。
> 上面 `find_text` 里的 `a = n.get('attributes') if isinstance(...) else n` 就是为这个写的，**别删**。
> 同理解析 bounds 时必须校验 `x2>x1 and y2>y1`，否则会拿到大量 0 面积容器。

> `/v1/ui/dump` 返回的是 **JSON 树**（不是 XML），结构是
> `{"ok":true,"size":N,"json":"<嵌套 JSON 字符串>"}`。
> 它比 `uitest dumpLayout` 快（实测 1.2–2.0s vs 3–5s）且已结构化，
> **优先用它**；`dumpLayout` 只在需要 XML 属性（如 `scrollable`）时用。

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

    def fg(self):
        """当前前台 bundle（命中多个取第一个）—— 每次点击前都该看一眼"""
        d = self._call('/v1/ui/dump', {'mode': 'json'})
        tree = json.loads(d['json'])
        out = []
        def walk(n):
            if not isinstance(n, dict):
                return
            a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n
            b = a.get('bundleName')
            if b and b not in out:
                out.append(b)
            for c in n.get('children') or []:
                walk(c)
        walk(tree)
        return out

    def ui(self, bundles=None):
        """读一次 UI 树，返回控件列表（已过滤）
        bundles: 只保留这些 bundle 的节点，避免读到别的 App 的残留树"""
        d = self._call('/v1/ui/dump', {'mode': 'json'})
        tree = json.loads(d['json'])
        out = []
        def walk(n):
            if not isinstance(n, dict):
                return
            # 节点有两种形态：带 attributes 字典 / 扁平（text、bounds 直接挂节点上）
            a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n
            # [SP-FIX-BUNDLE-FILTER] 实测：设置页 244 个节点里只有 1 个带 bundleName，
            # 其余都是空串。原来的 `not in bundles` 会把空串判定为"不属于目标"，
            # 于是 95% 的控件被跳过 —— 按本文原样写，几乎拿不到任何可点目标。
            # 正确做法：空 bundleName 一律放行，只有"明确属于别的 App"才剪掉。
            _bn = a.get('bundleName') or ''
            if bundles and _bn and _bn not in bundles:
                for c in n.get('children') or []:
                    walk(c)
                return
            t = (a.get('text') or '').strip()
            b = a.get('bounds') or ''
            if t and b:
                m = re.match(r'\[(-?\d+),(-?\d+)\]\[(-?\d+),(-?\d+)\]', b)
                if m:
                    x1, y1, x2, y2 = map(int, m.groups())
                    if (x2 - x1) > 0 and (y2 - y1) > 0:
                        out.append({'text': t[:40], 'x': (x1 + x2) // 2, 'y': (y1 + y2) // 2})
            for c in n.get('children') or []:
                walk(c)
        walk(tree)
        return out

    def tap_text(self, text, exact=False, bundle=None):
        """按文字点按钮——不用猜坐标
        返回 (ok, before_fg, after_fg)，after != before 通常代表跳转成功"""
        fg_before = self.fg()
        for it in self.ui([bundle] if bundle else None):
            if (it['text'] == text) if exact else (text in it['text']):
                self._call('/v1/screen/tap', {'x': it['x'], 'y': it['y']})
                time.sleep(0.8)
                return True, fg_before, self.fg()
        return False, fg_before, fg_before

    def scroll_find(self, text, max_pages=5, bundle=None):
        """滑动找目标，找到就点它"""
        for _ in range(max_pages):
            ok, _, _ = self.tap_text(text, bundle=bundle)
            if ok:
                return True
            self._call('/v1/screen/swipe',
                       {'x1': 640, 'y1': 2000, 'x2': 640, 'y2': 700, 'duration': 300})
            time.sleep(0.6)
        return False

    def hide_keyboard(self):
        """收软键盘：优先点安全空白区；若要发 Back 必须先确认输入法确实弹出（见下方 Phone.dismiss_kb）"""
        self._call('/v1/screen/tap', {'x': 640, 'y': 400})

    def input_at(self, x, y, text):
        """最小输入原语；正式填表请用「配方 3」（含点后二次 dump 重定位与回读校验）"""
        self._call('/v1/screen/tap', {'x': x, 'y': y})
        time.sleep(1.2)          # 等键盘弹起
        self._call('/v1/screen/text', {'text': text})
        time.sleep(0.5)
```

### 原则 4：每次操作都要有「验证闭环」

**「命令返回 200」不等于「操作生效」。** 今天实测：点击事件发出去、接口返回
`{"ok":true}`，但界面毫无变化——因为点在了错误的位置（元素坐标算错 20px）。

每类操作的标准验证方式：

| 操作 | 怎么确认真的生效 |
|---|---|
| 点击按钮 | 再 dump 一次，看目标页的标志文本出现了 / 前台 bundle 变了 |
| 输入文本 | 回读输入框的 `text` 属性，逐字比对 |
| 滑动 / 翻页 | dump 前后内容 diff，看首行文本变了 |
| 启动 App | `fg()` 返回的 bundle 里出现目标包名 |
| shell 命令 | 看 `out` 非空且 `code === 0`（`code:0` 但 `out` 空通常是命令本身没输出，不是失败） |

```python
def tap_and_verify(phone, text, expect_marker, tries=3):
    """点一个按钮并确认跳转成功"""
    for i in range(tries):
        before = phone.fg()
        ok, _, after = phone.tap_text(text)
        if not ok:
            time.sleep(1.0)          # 可能在动画中，等一下重试
            continue
        # 方法一：前台变了
        if after != before:
            return True
        # 方法二：页面上出现了期望的文本
        if any(expect_marker in it['text'] for it in phone.ui()):
            return True
        time.sleep(1.0)
    return False
```

### 原则 5：坐标换算——**这是最容易错的地方，务必按公式算**

星枢的点击接口吃的是**手机物理像素**。而你要点的坐标可能来自三个不同来源，
单位完全不一样：

| 来源 | 单位 | 换算到手机物理像素 |
|---|---|---|
| `/v1/ui/dump` 的 `bounds` | **手机物理像素** | 直接用，不换算 ✅ |
| `/v1/screen/capture` 返回的图 | 图上像素 | `手机物理 = 图上像素 × (手机宽 / 图宽)` |
| `uitest dumpLayout` 的 XML | 手机物理像素 | 直接用 |

**`/v1/screen/capture` 的正确用法**：传 `{"width": W}` 时，服务端会把图缩放到
宽 `W`，高度按比例。要拿手机真实分辨率，用 `/v1/device` 里的尺寸，或直接
`capture` 不传 width（返回原始尺寸）。

```python
# 例：手机上点击，坐标来自一张 720 宽的截图
SHOT_W = 720                  # 你截图时用的宽度
REAL_W = 1280                 # 手机物理宽度（/v1/device 或 capture 原始尺寸）
def shot_to_real(x, y):
    s = REAL_W / SHOT_W
    return int(x * s), int(y * s)

rx, ry = shot_to_real(300, 666)
call('/v1/screen/tap', {'x': rx, 'y': ry})
```

> ⚠️ **永远优先用 `/v1/ui/dump` 的 bounds**，它已经是物理像素，不存在换算问题。
> 只有「UI 树里根本没有这个元素（纯图片、Canvas 自绘）」时才退回截图 + 换算。

**最省事的做法：根本不截图，也就没有换算是**。

```python
# ✅ 好：直接从 dump 拿坐标点
hits = find_text(tree, '执行', exact=True)
call('/v1/screen/tap', {'x': hits[0]['x'], 'y': hits[0]['y']})
```

```python
# ❌ 差：截图 → 看图 → 估算坐标 → 换算 → 点
shot = call('/v1/screen/capture', {'width': 720})['base64']
# ... 模型看图估坐标、算缩放比 ...
```

截图路径的真实代价：**一张 720p JPEG ≈ 60~100KB base64**，进上下文要好几秒，
而 `find_text` 只返回 **~120 字节**。同等信息量，成本差 500~800 倍。

**什么时候才必须截图**：纯图片界面（验证码、图表）、Canvas 自绘游戏、
`ui/dump` 返回的树里完全没有目标文本且已确认不是解析问题。

**桌面浏览器的 DPI 陷阱**（如果你在电脑上用 CDP / 鼠标操控网页，跟星枢无关，
但坐标计算同样会错）：Windows 缩放下 `GetWindowRect` 是物理像素，
`window.screenX` 是 CSS 像素，两者差一个缩放倍数。用 `物理宽 / CSS 宽` 反推。

### 原则 6：读到的 UI 树可能不是你以为的那个 App

**这是实战中最坑的一条。** `/v1/ui/dump` 返回的是**整个系统的窗口树**，
不只当前前台 App——它会包含桌面（`com.ohos.sceneboard`）、输入法、
悬浮导航等多个 bundle 的节点，而且**上一次用过、还在后台的 App 也可能残留**。

今天的真实翻车：我连续 dump 到 QQ 的界面（`com.tencent.mqq`），
但截图看到的是星枢——因为星枢刚启动，还没完全盖住 QQ 的窗口层。

**正确做法**：

```python
# 1) 先确认前台，再决定读什么
def foreground_app(phone):
    """取最上层真正在显示的 App"""
    fgs = phone.fg()
    # 桌面/输入法/悬浮导航不是「前台 App」，过滤掉
    skip = {'com.ohos.sceneboard', 'com.huawei.hms.floatingnavigation',
            'com.bytedance.hm.doubaoime'}
    real = [b for b in fgs if b not in skip]
    return real[0] if real else (fgs[0] if fgs else None)

# 2) 只读目标 App 的节点
ui = phone.ui(bundles=['com.starpivot.hdctool.xs'])
```

**启动 App 后不要立刻 dump**，要等到前台真的切过去：

```python
def launch_and_wait(phone, bundle, ability='EntryAbility', timeout=10):
    phone._call('/v1/app/start', {'bundle': bundle, 'ability': ability})
    t0 = time.time()
    while time.time() - t0 < timeout:
        if bundle in phone.fg():
            time.sleep(0.8)          # 让首帧渲染完
            return True
        time.sleep(0.5)
    return False
```

### 原则 7：处理挡路的弹窗（权限 / 更新 / 广告）

新装的 App、每次启动都可能弹东西，挡住你的目标元素。**每次操作前扫一遍**：

```python
BLOCKERS = [
    # (按钮文字, 说明)
    ('允许',       '权限弹窗'),
    ('仅在使用中允许', '定位权限'),
    ('确定',       '通用确认'),
    ('同意',       '用户协议'),
    ('跳过',       '引导页'),
    ('暂不更新',    '更新提示'),
    ('以后再说',    '各种推迟'),
    ('关闭',       '广告 / 插屏'),
    ('我知道了',    '提示'),
]

def dismiss_blockers(phone, bundle=None, max_rounds=3):
    """扫掉挡路弹窗，返回关掉了几个"""
    closed = 0
    for _ in range(max_rounds):
        hit = False
        items = phone.ui([bundle] if bundle else None)
        for b in BLOCKERS:
            for it in items:
                if it['text'] == b[0] or (b[0] in it['text'] and len(it['text']) < 12):
                    phone._call('/v1/screen/tap', {'x': it['x'], 'y': it['y']})
                    time.sleep(0.8)
                    closed += 1
                    hit = True
                    break
            if hit:
                break
        if not hit:
            break
    return closed
```

> ⚠️ **「确定」这个词要小心**：在删除确认、卸载确认里也有「确定」。
> 只在你明确知道当前是权限/引导场景时用它，别在危险操作页面无脑点。

### 原则 8：UI 树里没有的元素怎么办

**判断顺序**（从便宜到贵）：

1. **稍等再 dump**：动画/加载中，元素还没渲染进去 → 1 秒后重试
2. **先滚动**：元素在屏幕外，`bounds` 可能是负值或超出屏幕
3. **检查 `bounds` 是否被截断**：`y2 > 2832` 说明超出屏幕，要先滑上来
4. **点父容器**：很多自定义控件的可点击区域在父节点，`text` 在子节点
5. **截图换算坐标**：只有纯图片/Canvas 才走这条
6. **`/v1/shell` + `uitest`**：最后手段，直接用 `uitest uiInput click x y`

```python
def find_or_wait(phone, text, timeout=6, bundle=None):
    """等元素出现，支持自动滚动"""
    t0 = time.time()
    while time.time() - t0 < timeout:
        items = phone.ui([bundle] if bundle else None)
        for it in items:
            if text in it['text']:
                return it
        time.sleep(0.6)
    return None
```

### 原则 9：批量操作要限速，别把网关打爆

星枢是**串行队列**，并发只会互相排队；而客户端超时设太短会把队列堵死（见「超时与稳定性」）。

**但「限速」不等于「慢慢来」——正确节奏是 0.4~0.6 秒间隔，不是 2 秒。**

2026-12-09 真机实测参考（VYG-AL30）：

| 操作 | 实测耗时 | 建议间隔 |
|---|---|---|
| `/v1/ping` | 0.03~0.05 s | 0 |
| `/v1/shell`（短命令） | 0.12~0.25 s | 0.3 s |
| `/v1/screen/tap` / `key` / `text` | 0.38~0.60 s | 0.5 s |
| `/v1/ui/dump`（80~180KB） | 1.0~1.9 s | 0.4 s |
| `/v1/screen/capture` 720p | 0.68~1.05 s | 0.5 s |
| `/v1/device` | 0.20~0.36 s | 0.3 s |

> 结论：**78 步带 0.5 秒间隔，总耗时 106 秒（平均 0.7 秒/步）**。
> 如果你的脚本跑同样步数要 5 分钟以上，问题一定在「每步都跟模型对话」，不在限速。

```python
# 推荐节奏
time.sleep(0.5)
```

```python
# ❌ 两个极端都是错的

# 极端一：连发不等待，超时还设很短 → 队列堵死 30 分钟
for i in range(20):
    call('/v1/screen/capture', {'width': 800}, timeout=3)

# 极端二：每步 sleep 2~3 秒「求稳」 → 78 步白等 4 分钟
for step in steps:
    do(step)
    time.sleep(2.5)
```

---

### 原则 10：**长任务链要能断点续跑，别一次崩了全重来**

78 步的链，第 40 步失败就全废，非常浪费。真机做法：

```python
log = []

def step(name, path, body, expect=None, timeout=35, retries=1):
    """单步执行：失败不抛异常，记 FAIL 继续；支持一次重试"""
    global log
    last = None
    for attempt in range(retries + 1):
        try:
            c, d, dt = post(path, body, timeout=timeout)
            ok = (c == 200 and d.get('ok') is True)
            if expect and ok:
                ok = expect in json.dumps(d, ensure_ascii=False)
            if ok:
                log.append({'name': name, 'ok': True, 's': round(dt, 3)})
                print(f'[PASS] {name} {dt:.3f}s', flush=True)
                return d
            last = f'code={c} ok={d.get("ok")}'
        except Exception as e:
            last = f'{type(e).__name__}: {e}'
        if attempt < retries:
            time.sleep(0.8)
    log.append({'name': name, 'ok': False, 'detail': last})
    print(f'[FAIL] {name} {last}', flush=True)
    return None

# 跑完再看汇总，只看失败项
for name, path, body, expect in STEPS:
    step(name, path, body, expect)
failed = [r for r in log if not r['ok']]
print(f'\n=== {len(log)-len(failed)}/{len(log)} PASS ===')
for r in failed:
    print(' FAIL:', r['name'], '|', r['detail'])
```

**三条铁律**：

1. **单步失败不中断**。用上面的 `step()` 包住，一口气跑完再看汇总。
2. **每步之间 `time.sleep(0.5)`**，既是限速也是给界面留渲染时间。
3. **修的时候只重跑失败的**。把 FAIL 的步骤单独抽出来跑，不要整条链重来。

> 反面教材（真实踩过）：脚本里第 12 步 `raise`，导致后面 66 步全没跑，
> 还以为「网关挂了」，实际是脚本自己崩了。

---

### 完整的最小可用工具类

把上面所有原则合成一个可直接用的类：

```python
import json, re, time, urllib.request, random

SKIP_BUNDLES = {'com.ohos.sceneboard', 'com.huawei.hms.floatingnavigation',
                'com.bytedance.hm.doubaoime'}

class Phone:
    def __init__(self, base, token, real_w=1280, real_h=2800):
        self.base = base
        self.token = token
        self.real_w = real_w
        self.real_h = real_h

    # ── 通道 ──────────────────────────────────────────────
    def _call(self, path, body=None, timeout=None):
        if timeout is None:
            timeout = {'/v1/app/list': 110, '/v1/app/detail': 110,
                       '/v1/device/memory': 65, '/v1/screen/capture': 50,
                       '/v1/shell': 50, '/v1/ui/dump': 50}.get(path, 35)
        data = json.dumps(body or {}).encode()
        h = {'Content-Type': 'application/json', 'Connection': 'close'}
        if path != '/v1/ping':
            h['X-StarPivot-Token'] = self.token
        req = urllib.request.Request(self.base + path, data=data, method='POST', headers=h)
        with urllib.request.urlopen(req, timeout=timeout) as r:
            return json.loads(r.read().decode('utf-8'))

    def alive(self):
        """真探活：ping 通 + shell 能跑"""
        try:
            p = self._call('/v1/ping', timeout=10)
            if not p.get('ok'):
                return False
            s = self._call('/v1/shell', {'cmd': 'echo 1'})
            return s.get('code') == 0
        except Exception:
            return False

    # ── 状态 ──────────────────────────────────────────────
    def fg(self):
        try:
            tree = json.loads(self._call('/v1/ui/dump', {'mode': 'json'})['json'])
        except Exception:
            return []
        out = []
        def walk(n):
            if not isinstance(n, dict):
                return
            a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n
            b = a.get('bundleName')
            if b and b not in out:
                out.append(b)
            for c in n.get('children') or []:
                walk(c)
        walk(tree)
        return out

    def foreground_app(self):
        real = [b for b in self.fg() if b not in SKIP_BUNDLES]
        return real[0] if real else None

    def ui(self, bundle=None):
        try:
            tree = json.loads(self._call('/v1/ui/dump', {'mode': 'json'})['json'])
        except Exception:
            return []
        out = []
        status_y = int(self.real_h * 0.045)
        def walk(n):
            if not isinstance(n, dict):
                return
            # 扁平 / 带 attributes 两种节点形态都要吃
            a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n
            # [SP-FIX-BUNDLE-FILTER] 同前：空 bundleName 必须放行，否则整棵树被剪空。
            _bn = a.get('bundleName') or ''
            if bundle and _bn and _bn != bundle:
                for c in n.get('children') or []:
                    walk(c)
                return
            t = (a.get('text') or '').strip()
            b = a.get('bounds') or ''
            if t and b:
                m = re.match(r'\[(-?\d+),(-?\d+)\]\[(-?\d+),(-?\d+)\]', b)
                if m:
                    x1, y1, x2, y2 = map(int, m.groups())
                    if (x2 - x1) > 0 and (y2 - y1) > 0 and y2 > status_y:
                        clean = '<base64_img>' if (len(t) > 60 and ('iVBOR' in t or '==' in t)) else t[:40]
                        out.append({'text': clean, 'type': a.get('type', ''),
                                    'x': (x1 + x2) // 2, 'y': (y1 + y2) // 2,
                                    'x1': x1, 'y1': y1, 'x2': x2, 'y2': y2})
            for c in n.get('children') or []:
                walk(c)
        walk(tree)
        out.sort(key=lambda it: (it['y1'], it['x1']))
        return out

    # ── 操作 ──────────────────────────────────────────────
    def tap(self, x, y):
        return self._call('/v1/screen/tap', {'x': int(x), 'y': int(y)})

    def tap_text(self, text, exact=False, bundle=None, verify=None):
        """点文字，返回 (ok, before_fg, after_fg)"""
        before = self.fg()
        for it in self.ui(bundle):
            if (it['text'] == text) if exact else (text in it['text']):
                self.tap(it['x'], it['y'])
                time.sleep(0.8)
                return True, before, self.fg()
        return False, before, before

    def swipe_up(self, times=1, y_from=2000, y_to=700, dur=300):
        for _ in range(times):
            self._call('/v1/screen/swipe',
                       {'x1': self.real_w // 2, 'y1': y_from,
                        'x2': self.real_w // 2, 'y2': y_to, 'duration': dur})
            time.sleep(0.6)

    def input_text(self, text):
        return self._call('/v1/screen/text', {'text': text})

    def key(self, name):
        return self._call('/v1/screen/key', {'key': name})

    def launch(self, bundle, ability='EntryAbility', timeout=10):
        self._call('/v1/app/start', {'bundle': bundle, 'ability': ability})
        t0 = time.time()
        while time.time() - t0 < timeout:
            if bundle in self.fg():
                time.sleep(0.8)
                return True
            time.sleep(0.5)
        return False

    def shot_to_real(self, x, y, shot_w):
        s = self.real_w / shot_w
        return int(x * s), int(y * s)

    def has_keyboard(self):
        """检查下半屏是否真的渲染出了软键盘按键（不只看 bundleName，避免误判后台输入法窗口）"""
        kb_y = int(self.real_h * 0.55)
        bottom_texts = {it['text'] for it in self.ui() if it['y'] > kb_y}
        return bool({'换行', '点击说话'} & bottom_texts) or {'Q', 'W'}.issubset(bottom_texts)

    def dismiss_kb(self):
        """确认键盘真的弹出后才发 Back 收起，避免无键盘时误返回上一页"""
        if self.has_keyboard():
            self.key('Back')
            time.sleep(0.5)
            return True
        return False

    # ── 组合 ──────────────────────────────────────────────
    def dismiss_blockers(self, bundle=None, rounds=3):
        BLOCKERS = ['允许', '仅在使用中允许', '同意', '跳过',
                    '暂不更新', '以后再说', '我知道了']
        n = 0
        for _ in range(rounds):
            hit = False
            for it in self.ui(bundle):
                for b in BLOCKERS:
                    if it['text'] == b or (b in it['text'] and len(it['text']) < 12):
                        self.tap(it['x'], it['y'])
                        time.sleep(0.8)
                        n += 1
                        hit = True
                        break
                if hit:
                    break
            if not hit:
                break
        return n

    def wait_text(self, text, timeout=6, bundle=None):
        t0 = time.time()
        while time.time() - t0 < timeout:
            for it in self.ui(bundle):
                if text in it['text']:
                    return it
            time.sleep(0.6)
        return None
```

---
---

## 常见任务配方（照抄即可）

这一节是**可直接运行的完整流程**，不是片段。每个配方都自带验证闭环。

### 配方 1：打开任意 App 并等到界面就绪

```python
phone = Phone(BASE, TOKEN, real_w=1280)

if not phone.launch('com.huawei.hmos.settings'):
    raise RuntimeError('启动失败，检查包名是否正确')

# 扫掉可能的权限/引导弹窗
closed = phone.dismiss_blockers(bundle='com.huawei.hmos.settings')
print(f'关掉 {closed} 个弹窗')

# 确认界面真的出来了
if not phone.wait_text('WLAN', timeout=8, bundle='com.huawei.hmos.settings'):
    print('警告：没找到 WLAN，dump 一下看看实际有什么')
    print([it['text'] for it in phone.ui(bundle='com.huawei.hmos.settings')][:20])
```

### 配方 2：按文字点一个按钮并确认跳转

```python
def safe_tap(phone, text, expect, bundle=None, retries=3):
    """点 text，确认页面上出现 expect"""
    for i in range(retries):
        ok, before, after = phone.tap_text(text, bundle=bundle)
        if not ok:
            # 找不到，可能在屏幕外
            phone.swipe_up()
            time.sleep(0.8)
            continue
        time.sleep(1.0)
        if after != before:
            return True, f'前台切换 {before} -> {after}'
        if phone.wait_text(expect, timeout=3, bundle=bundle):
            return True, f'找到标志文本 {expect}'
    return False, '重试耗尽'

ok, why = safe_tap(phone, 'WLAN', 'WLAN', bundle='com.huawei.hmos.settings')
print(ok, why)
```

### 配方 3：在输入框里填文字并回读验证（含键盘顶飞重定位）

```python
def _find_input(phone, hint, bundle=None, max_y=None):
    for it in phone.ui(bundle):
        if max_y is not None and it['y'] > max_y:
            continue
        if hint in it['text'] or ('TextInput' in it['type'] and not it['text']):
            return it
    return None

def fill_input(phone, placeholder_or_label, text, bundle=None, retries=2):
    """找框(防贴边) → 点框唤键盘 → 二次 dump 重定位 → 上半区避让滑动 → 输入 → 收焦点回读"""
    W, H = phone.real_w, phone.real_h
    upper_y = int(H * 0.55)

    for _ in range(retries):
        target = _find_input(phone, placeholder_or_label, bundle)
        if not target:
            return False, '找不到输入框'

        # 横向贴边被截断时，先滑回屏幕中央再重找
        if target['x1'] > int(W * 0.85) or target['x2'] < int(W * 0.15):
            x_from = int(W * 0.8) if target['x1'] > int(W * 0.85) else int(W * 0.2)
            x_to = int(W * 0.3) if target['x1'] > int(W * 0.85) else int(W * 0.7)
            phone._call('/v1/screen/swipe',
                        {'x1': x_from, 'y1': target['y'], 'x2': x_to, 'y2': target['y'], 'duration': 300})
            time.sleep(0.6)
            target = _find_input(phone, placeholder_or_label, bundle) or target

        # 1) 先点唤起键盘；绝对不要直接用点击前的旧坐标输字（布局会被顶起）
        phone.tap(target['x'], target['y'])
        time.sleep(0.9)

        # 2) 二次 dump，只在上半区重新定位；若被键盘挡住，仅在上半区小幅上滑露出
        box = _find_input(phone, placeholder_or_label, bundle, max_y=upper_y)
        if not box:
            phone._call('/v1/screen/swipe',
                        {'x1': W // 2, 'y1': int(H * 0.45), 'x2': W // 2, 'y2': int(H * 0.25), 'duration': 300})
            time.sleep(0.6)
            box = _find_input(phone, placeholder_or_label, bundle, max_y=upper_y)
        if not box:
            continue

        phone.tap(box['x'], box['y'])
        time.sleep(0.3)
        phone.input_text(text)
        time.sleep(0.5)

        # 3) 收起键盘/焦点（先检测键盘再 Back，失败则点顶部安全空白区），防止遮挡下方提交按钮
        if not phone.dismiss_kb():
            phone.tap(W // 2, int(H * 0.08))
            time.sleep(0.4)

        # 4) 回读校验
        if any(text in it['text'] for it in phone.ui(bundle)):
            return True, '回读成功'
    return False, '回读失败，文字可能没进到框里'

print(fill_input(phone, '搜索', '测试'))
```

### 配方 4：滑动找列表里的某一项

```python
def find_in_list(phone, keyword, bundle=None, max_swipes=8):
    """在长列表里找一项，返回 (found, item)"""
    seen = set()
    for i in range(max_swipes):
        items = phone.ui(bundle)
        for it in items:
            if keyword in it['text']:
                return True, it
        # 记录当前首屏特征，判断是否滑到底了
        head = tuple(sorted(x['text'] for x in items[:5]))
        if head in seen:
            return False, '到底了，没找到'
        seen.add(head)
        phone.swipe_up()
        time.sleep(0.7)
    return False, '滑动次数耗尽'

found, info = find_in_list(phone, '开发者选项', bundle='com.huawei.hmos.settings')
```

### 配方 5：截屏并判断界面类型

```python
import base64

def snap(phone, width=720):
    """截屏，返回 (bytes, 缩放比)"""
    r = phone._call('/v1/screen/capture', {'width': width})
    raw = base64.b64decode(r['base64'])
    return raw, width

def is_screen_on(phone):
    """用截屏大小粗判是否息屏（息屏图通常极小）"""
    try:
        r = phone._call('/v1/screen/capture', {'width': 200})
        b = base64.b64decode(r['base64'])
        return len(b) > 2000
    except Exception:
        return False

# 息屏就先唤醒
if not is_screen_on(phone):
    phone._call('/v1/screen/wake')
    time.sleep(1.5)
```

> 截屏返回的是 **JPEG**（`FFD8FF` 开头），不是 PNG。
> 存盘时扩展名用 `.jpg`，否则部分看图工具会报格式错误。

### 配方 6：批量操作时保持网关健康（单回合批处理连招）

确定性的连续动作（如「填字 → 收键盘 → 下滑 → 点提交 → 打印新界面」）应放进**同一次 Python 脚本调用**里跑完，减少模型来回思考耗时；同时每步之间通过 `SafeBatcher` 留 `0.5~1.0s` 节奏，避免把星枢单通道队列打满：

```python
import random, time

class SafeBatcher:
    """批量操作，自带限速和健康检查"""
    def __init__(self, phone, gap=(0.5, 1.0), check_every=15):
        self.phone = phone
        self.gap = gap
        self.check_every = check_every
        self.n = 0

    def step(self, fn, *a, **kw):
        self.n += 1
        if self.n % self.check_every == 0:
            if not self.phone.alive():
                raise RuntimeError(f'第 {self.n} 步后网关失去响应，停止')
        r = fn(*a, **kw)
        time.sleep(random.uniform(*self.gap))
        return r

batcher = SafeBatcher(phone)
for app in ['com.huawei.hmos.settings', 'com.huawei.hmos.calendar']:
    batcher.step(phone.launch, app)
```

### 配方 7：诊断「点了没反应」

按这个顺序排查，**每一步都要 dump 确认**：

```python
def diagnose_tap_failure(phone, text, bundle=None):
    print('1) 元素在哪？')
    items = phone.ui(bundle)
    hit = [it for it in items if text in it['text']]
    print(f'   命中 {len(hit)} 个: {[(h["text"], h["x"], h["y"]) for h in hit]}')
    if not hit:
        print('   → UI 树里没有这个元素，见「原则 8」')

    print('2) 坐标在屏幕范围内吗？')
    real_h = 2832
    for h in hit:
        if h['y'] > real_h or h['y'] < 0:
            print(f'   → {h["text"]} 的 y={h["y"]} 超出屏幕，需要先滚动')
        if h['x'] > 1280 or h['x'] < 0:
            print(f'   → {h["text"]} 的 x={h["x"]} 超出屏幕')

    print('3) 有没有别的元素盖在上面？')
    for h in hit[:1]:
        # 点这个位置，用 elementFromPoint 的思路查栈顶
        print(f'   点 ({h["x"]},{h["y"]}) 之前先看 fg={phone.fg()}')

    print('4) 点完有什么变化？')
    before = phone.fg()
    if hit:
        phone.tap(hit[0]['x'], hit[0]['y'])
        time.sleep(1.2)
        after = phone.fg()
        print(f'   前台: {before} -> {after}')
        print(f'   页面文本变了没: {[i["text"] for i in phone.ui(bundle)][:8]}')
```

### 配方 8：系统设置里的常见路径

```python
SETTINGS_PATHS = {
    'WLAN':        ['WLAN'],
    '蓝牙':         ['蓝牙'],
    '应用管理':      ['应用', '应用管理'],
    '开发者选项':    ['系统', '开发者选项'],       # 需先开启
    '电池':         ['电池'],
    '存储':         ['存储'],
    '显示':         ['显示和亮度'],
    '关于本机':      ['关于手机', '关于本机'],
}

def goto_setting(phone, name):
    """进设置里的某一项（一级或两级）"""
    if not phone.launch('com.huawei.hmos.settings'):
        return False
    phone.dismiss_blockers(bundle='com.huawei.hmos.settings')
    for step in SETTINGS_PATHS.get(name, [name]):
        ok, _, _ = phone.tap_text(step, bundle='com.huawei.hmos.settings')
        if not ok:
            # 可能要先滑
            if not phone.wait_text(step, timeout=2, bundle='com.huawei.hmos.settings'):
                phone.swipe_up()
                time.sleep(0.7)
                ok, _, _ = phone.tap_text(step, bundle='com.huawei.hmos.settings')
        if not ok:
            return False
        time.sleep(1.2)
    return True
```

---
## 端点速查（53 个接口，实测 26 个只读端点全通）

### 探活与自检
`/v1/ping`（免 token，看 `broker` 字段）｜`/v1/capabilities`（能力清单）｜`/v1/doctor`（`{}` 或 `{"capture":false}`，一键分层自检 `channel uid=2000` → `display` → `ui/dump` → `capture`）

### UI 读取与操作（2026-12-13 新增，强烈推荐）

| 端点 | body | 返回 | 载荷/耗时 |
|---|---|---|---|
| `/v1/ui/find` | `{"text":"WLAN"}` 或 `{"id":"createNote"}`（匹配 text/originalText/description/hint/id） | `{"ok":true,"count":1,"nodes":[{t,x,y,ty,c,id}]}` | **~113 B** / ~700ms |
| `/v1/ui/act` | `{"steps":"tap 640 1400; wait 400; clear; text 你好","waitMs":600}` | `{"ok":true,"done":[...],"view":{...}}` | ~700 B / ~1150ms |
| `/v1/ui/wait` | `{"text":"WLAN","timeout":10000}` 或 `{"anyText":["发送","搜索"]}`（不传 text 则等到节点数稳定 ±1） | `{"ok":true,"found":true,"elapsedMs":...,"view":{...}}` | ~150 B–2 KB |
| `/v1/ui/dump` | `{"mode":"text"}` | 文字+语义标签+可点图标 `id` 清单（不含 `checked`） | ~2 KB / ~820ms |
| `/v1/ui/dump` | `{}` | 完整节点树（含 `checked`、所有布局容器 `bounds`） | ~240 KB / ~820ms |

`steps` 语法：`tap X Y` / `longtap X Y` / `doubletap X Y` / `taptext 文本` / `tapid 控件id` / `clear` / `key 1\|2\|18\|2054\|2055` / `swipe X1 Y1 X2 Y2 [速度]` / `text 一段文字` / `textenter 一段文字` / `wait MS`（50–5000ms），分号分隔；`waitMs` 可调结尾等待（0–5000ms，默认 320）。`taptext`/`tapid` 在设备端实时查控件并点击（未命中 250ms 后重扫一次），适合打字后直接点击「发送/搜索」。

### 屏幕（7）
| 端点 | body |
|---|---|
| `/v1/screen/capture` | `{"width":720,"height":0,"since":"last","displayId":1000}` → base64 JPEG（偶发 502 重试 3–4 次；传 `displayId` 定向截虚拟屏；也兼容 `/v1/screen/shot`、`/v1/screenshot`） |
| `/v1/screen/tap` | `{"x":400,"y":800,"displayId":1000}`（可选 `"type":"long"` 长按 / `"double"` 双击） |
| `/v1/screen/swipe` | `{"x1":400,"y1":2000,"x2":400,"y2":600,"duration":200,"displayId":1000}`（`duration` 单位 ms，默认 `200`，内部按 `距离 / 秒数` 换算为 `uitest` 所需的 `px/s` 速度） |
| `/v1/screen/key` | `{"key":"Back","displayId":1000}` 或 `{"key":2}`（退格 `{"key":"2055","count":10}`；也支持组合键 `"2072 2017"`） |
| `/v1/screen/text` | `{"text":"内容","clear":true,"enter":true,"displayId":1000}`（`clear:true` 全选清空；`enter:true` 输完按回车提交，支持 `\n` 换行；无焦点也会返回 ok:true，输入后必回读校验） |
| `/v1/screen/wake` | `{}` |
| `/v1/screen/unlock` | `{"pin":"<本机保存的解锁PIN，可省略>"}`（pin 可省略，回落本机保存值） |

键码（鸿蒙 ≠ Android）：`1`=HOME `2`=BACK `18`=电源 `2600`=休眠 `2054`=ENTER `2055`=退格删除（**不要用 Android 的 3/4/66/67**；在虚拟屏 `displayId > 0` 上 `Home`/`Power`/`Sleep` 及包含它们的组合键一律硬拦截返回 `400`）

### UI 树（1）
`/v1/ui/dump` → 默认返回轻量紧凑文本 `{"ok":true,"count":N,"nodes":[...]}`（传 `{"mode":"numbered"}` 返回 `lines` 编号表；**只有显式传 `{"mode":"json"}` 才返回 `{"ok":true,"size":N,"json":"<嵌套 JSON 字符串>"}`**！）
>
> **节点结构**：
> ```json
> {"attributes": {"text":"...", "bounds":"[x1,y1][x2,y2]",
>                 "type":"Button", "bundleName":"com.xxx", "clickable":"true"},
>  "children": [...]}
> ```
>
> **注意三点**：
> 1. `bounds` 是**手机物理像素**，中心点 = `((x1+x2)//2, (y1+y2)//2)`，不用换算
> 2. 树里只有极少数节点带 `bundleName`（实测 244 节点里仅 1 个），**切勿丢弃 `bundleName` 为空的子节点**（见「SP-FIX-BUNDLE-FILTER」）；找控件优先 `/v1/ui/find`
> 3. 实测耗时 ~820ms，比 `uitest dumpLayout`（3–5s）快，**优先用它**

### Shell（1）
/v1/shell` `{"cmd":"..."}` —— **默认关闭**，需在「中枢」页手动开

> 1.2.7.31 起命令拼接做了加固：首尾多余的 `;` 会被剥掉，且本机 hdcd 通道用**换行**分隔
> 结束哨兵 `echo @@SPEND@@`。所以 `cmd` 末尾带 `# 注释`、写 `;` 开头的片段都不会再卡到 30 秒超时。
> 反过来，**不要把 `@@SPEND@@` 当成普通字符串打进业务命令**，会被当成结束标记提前截断。

> 返回 `{"ok":true,"code":0,"out":"...","err":"..."}`
> `code:0` 但 `out` 为空 ≠ 失败，很多命令本身没有输出。
> 判失败要看 `code !== 0` 或 `err` 非空。

### 进程（3）
`/v1/process/list` ｜ `/v1/process/detail` `{"pid":1}` ｜ `/v1/process/kill` `{"pid":1}`

### 应用（9）
`app/list` ｜ `app/detail` ｜ `app/start` `{"bundle":"...","ability":"EntryAbility"}` ｜ `app/stop` ｜ `app/install` `{"path":"..."}` ｜ `app/uninstall` ｜ `app/clean` ｜ `app/shared` ｜ `app/patch`

> 参数名是 **`bundle`**，不是 `bundleName`
>
> `app/start` 的 `ability` 可省略——星枢会自动查该包的主 Ability。
> 省略后如果启动失败，再显式指定。

### 文件（5）
`file/list` ｜ `file/read` ｜ `file/write` ｜ `file/remove` ｜ `file/base64`

### 设备（9）
`device` ｜ `device/udid` ｜ `device/storage` ｜ `device/params` ｜ `device/memory` ｜ `device/cpu` ｜ `device/cpufreq` ｜ `device/cluster` ｜ `device/top`

### 网络（4）
`net/sockets` ｜ `net/iface` ｜ `net/traffic` ｜ `net/http`

### 日志（4）
`log/events` ｜ `log/hilog` ｜ `log/crash` ｜ `log/crashDetail`

### 虚拟屏与画中画小窗（1.2.7.38+，需 `ACCESS_VIRTUAL_SCREEN` ACL）

**已实测跑通**（需 AGC 获批并将 `ohos.permission.ACCESS_VIRTUAL_SCREEN` 签入 `.p7b`；无 ACL 包返回 `201 → 403`）。

> **AI 首选写法（一次调用拿到界面，避免分多步摸索几分钟）**：
> ```python
> # 一步到位：建屏（若已有小窗自动复用）→ 启动目标 App → 等渲染出节点 → 直接返回 lines 编号列表
> r = call('/v1/screen/virtual', {
>     'action': 'open',
>     'bundle': 'com.huawei.hmos.settings',   # 目标应用包名（必填）
>     'mode': 'auto_pip',                     # auto_pip=自动弹/复用画中画小窗旁观；silent=后台静默不打断用户
> })
> did = r['displayId']                        # 后续操作传这个 displayId！
> print(r['lines'][:5])                       # ['1|Text|设置|84,191', '4|Text|WLAN|...', ...]
>
> # 下一步直接用编号点击（nodeTable 已自动按 displayId 隔离刷新），或传坐标：
> call('/v1/ui/act', {'steps': 'tap 1', 'displayId': did, 'verify': False})
> # 完事清理：
> call('/v1/screen/virtual', {'action': 'destroy'})
> ```
> MCP 客户端对应工具名为 `star_screen_virtual`，参数与上面 JSON 完全一致。

- **两种模式（`mode` 参数，也可在 App「中枢 → 虚拟屏（实验）」界面切换默认值）**：
  | `mode` | 效果 | 适用场景 |
  |---|---|---|
  | **`auto_pip`**（API/MCP 默认） | AI 通过 API/MCP 调虚拟屏时**不传 `mode` 也默认自动弹出画中画小窗**（除非显式传 `mode:"silent"`）；即使宿主窗口在后台未显示，也会自动短暂挂载后切回原前台应用（基于 `@ohos.PiPWindow`，免新 `SYSTEM_FLOAT_WINDOW` ACL）；**若小窗已开着直接复用当前屏幕（`reused:true`）**，不闪断、AI 操作直接落在用户正在看的小窗里。切去其他 App 小窗仍悬浮在屏幕角落。 | 用户想盯着 AI 干活、看它在虚拟屏里点什么 |
  | **`silent`** | **完全不弹小窗、不拉星枢到前台**，AI 在虚拟屏后台安静操作，只回传 `lines` 编号 UI 列表。 | 用户正在别的 App 聊天/办事，不想被打断 |

- **MCP 档位与按键安全（最新真机实测修复）**：`star_screen_virtual` 在 `full` 和 `core` 档均已内置；回执含 **`pipVisible:true/false`**（真实查询系统窗口树核实小窗可见，不是只看内存标志）。`k back`/`key 2` 内部统一用数字 4 槽 `uitest uiInput keyEvent 2 0 0 <did>` 注入，并在按键前自动把焦点从小窗收回虚拟屏；**虚拟屏硬拦截全局 `Home`/`Power`/`Sleep`（`1`/`3`/`18`/`2600` 及组合键一律整批 `400`、`done:[]`、`lastKeyCommand:""`、带 `blockedKey` 与 `hint`）**，回首页请用 `open` 或 `app <包名>`。虚拟屏为空（App 被退出）时 `ui/act` 返回 `409` 拦截防误触主屏；锁屏/息屏态 `open` 触发 `err 201` 时返回 `409` 解锁提示（不再误报缺 ACL）。完整教程见 `references/virtual-screen-ai-guide.md`。
- **接口全参数**（`POST /v1/screen/virtual` / MCP `star_screen_virtual`）：
  - `action`：`open`（推荐，一步建屏+启动+返回 `lines` 与 `seq`）/ `create` / `launch` / `status` / `list` / `destroy` / `frame` / `surface` / `restore_surface`
  - `mode`：`"auto_pip"` | `"silent"`（API/MCP 不传时默认 `"auto_pip"` 自动开小窗；显式传 `"silent"` 才静默并关闭残留小窗）
  - `bundle`、`ability`（可选）、`displayId`（可选指定屏 ID）、`width`（默认 720）、`height`（默认 1280）、`density`（默认 2.0）、`unique`、`replace`、`waitMs`
  - `open` / `create` / `launch` 返回中附带 `note` 字段与 `targetScope`，**建屏后作用域自动锁定，后续无需再传 `displayId`**（传 `displayId:0` 才显式操作物理主屏，回执 `targetScope:"main"`）。
  - **自动容错（防 AI 卡住重试）**：
    1. 传了不存在的 `displayId`（如瞎猜 `999`）→ 统一返回 HTTP `404` 并带 `hint`；
    2. 空白虚拟屏上调用 `ui/dump` → `2.5s` 内快速失败并明确提示先 `open`/`launch` 应用（物理主屏 `displayId:0` 保留完整 `15s` 超时）；
    3. 后台托管（`entry_worker`）退后台后受 HarmonyOS AMS 后台自启动拦截（`startoption permission error 2097177`）时，星枢**自动回退 `uid=2000` shell 执行 `aa start -b <bundle> -a <短名/原名> -m <moduleName> --pi ohos.aafwk.param.displayId <did>`**，已真机实测绕过拦截并把应用直接渲染进虚拟屏；
    4. `launch` 自动从 `bm dump -n` 解析目标应用真实 `moduleName`（避免 `entry_worker` Context 把本模块名塞进 `Want` 导致 `16000001`）并优先尝试短名 Ability（部分系统应用只注册短名如 `CalculatorAbility`）。

---

## 超时与稳定性

### 服务端分档超时（客户端要比它长）

| 端点 | 服务端 | 建议客户端 |
|---|---|---|
| app/list | 95s | 110s |
| app/install | 65s | 80s |
| device/memory | 25s | 30s |
| capture/shell/ui-dump/file-read | 35s | 50s |
| 默认 | 18s | 30s |

> ⚠️ **客户端超时绝不能短于服务端档位**。2026-12-08 实测：用 8s 客户端超时连打
> `capture` / `device/memory` / `screen/wake`，请求在服务端仍占着串行队列，客户端已断开，
> 结果 **18790 变成「TCP connect 成功但不回任何 HTTP」，30 分钟不自愈**，只能靠重启星枢恢复。
> 记住：worker 是**串行队列**，一个卡住的请求会堵住后面全部请求。
>
> 冻结（`sleep(10)` 实测 34/163 秒）与性能基线见 **附录 H**；完整实测数据见
> `references/dsh-go-container-and-ops-lessons.md`。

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
「打开星枢 → 中枢页 → 关掉 HTTP 网关再打开」，或「最近任务里划掉星枢重开」。

---

## 附录 C：怎么读工作状态

App「中枢」页 / `background-status.json` 里有这些字段，**别误读**：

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
> （worker 不申请长时任务 → 空；主 App 在 1.2.7.31 起优先填 `dataTransfer`，
> 失败才退到 `multiDeviceConnection`），
> 以及 `hilog` 里有没有 `[StarPivotWorker] API 网关已监听`。

---

## 附录 E：后台冻结与「激活后台」（1.2.7.31 重点）

### 现象

星枢主进程被人切到别的 App 后，约 **20~25 秒**会被系统冻结，表现为**所有 HTTP 请求全部超时**
（`connection refused` 或连上但无响应），而解锁、`ping` 之类看似「服务还活着」的判断全部失真。

原生证据（2026-12-09 真机实测，VYG-AL30 / 7.0.0.111）：

```
/proc/<pid>/cgroup  ->  1:freezer:/Frozen
hilog resource_schedule_service/SUSPEND_MANAGER:
  MaliciousContinuousTaskActivityCheckStopInner uid: 20020484, ret: 0
  Freeze pid: <pid> success.  NORMAL_FREEZE_AFTER_DOZE
```

冻结时的网络特征（很容易被误判成「网线/热点断了」）：容器 `172.17.11.2 -> 172.17.11.1:18790`
的 TCP 已经握手成功，但每条连接的内核 `Recv-Q` 里堆着 163~181 字节没人读，
而 `0.0.0.0:18790` 仍是 `LISTEN`。**内核在收包、进程不读包 = 进程被冻，不是网络问题。**

### 根因

| 保活档位 | 手机端表现 |
|---|---|
| `multiDeviceConnection` | 无真实分布式会话时，切后台 ~21s 就被 `MaliciousContinuousTaskActivityCheck` 撤回并冻结 |
| `dataTransfer` | 有持续刷新即可长期存活；实测后台 45 秒仍 `ERR_HAS_CONTINUOUS_TASK`（跳过冻结），`/v1/ping` 维持 `0.027~0.091s` |
| `taskKeeping` | 普通应用拿不到 ACL，直接失败 |

1.2.7.31 已把 `MODES` 与 `module.json5` 的 `backgroundModes` 都调整为 **`dataTransfer` 优先**，
并订阅 `backgroundTaskManager.on('continuousTaskCancel')`：系统一旦撤回，界面立刻如实显示
「系统已撤回长时保活（reason N），跨应用长任务请激活后台」，不再假装「运行中」。

> `reason 1` = `USER_CANCEL`（常驻通知被划掉/取消）。**用户手动划掉那条通知，主 App 的保活就没了**，
> 这是纯前台模式无法绕过的边界。

### 结论与操作

| 场景 | 该怎么做 |
|---|---|
| 只是在星枢内点几下、偶尔切出去 < 15s | 开着「系统后台保活」即可 |
| 要在微信/设置/其它 App 里连续停留 > 20s | **先点「中枢」页「激活后台」**，由 `entry_worker` 独立进程托管 `18790` |
| 收到「系统已撤回长时保活」 | 重新点一次「系统后台保活」开关，或直接「激活后台」 |

> ⚠️ **1.2.7.33 起「激活后台」的形态变了**（详见附录 G）：
> 主界面会**自己退出**，由随包的 `entry_worker`（无窗口 UIAbility + `dataTransfer` 长时任务）接管 18790。
> 激活成功后 `keepAlive` 应当变成 `"dataTransfer"`——**空串才是不正常**（只有旧版才恒为空）。

---

## 附录 F：9568322 —— 内嵌 worker 装不上（`not trusted app source`）

### 现象

「中枢」页 → 后台托管 → 点「激活后台」，报：

```
激活失败：工作模块安装被拒：<时间> /data/local/tmp/starpivot-worker-<sha前12>.hap
error: failed to install bundle.
code:9568322
error: signature verification failed due to not trusted app source.
| 第3路：<同样的输出，一字不差>
```

**关键特征：三路重试（裸装 / `-d` / `-d -u 100`）输出完全相同。** 看到这个就该停手，
不要再加参数试第四次 —— 这不是参数问题。

### 定位步骤（照做，5 分钟出结论）

```bash
# 1) 从安装包或 release 目录取出内嵌 worker
python -c "import zipfile,io; z=zipfile.ZipFile(r'StarPivot-<ver>.hap'); io.open('w.hap','wb').write(z.read('resources/rawfile/starpivot-worker.hap'))"

# 2) 用签名工具导出它的 profile（不需要手机！）
java -jar hap-sign-tool.jar verify-app -inFile w.hap -outCertChain cc.cer -outProfile pf.p7b

# 3) 看 app-distribution-type —— 这一行就是答案
```

`pf.p7b` 里是 JSON，关键三个字段：

| 字段 | 值 | 含义 |
|---|---|---|
| `type` | `release` / `debug` | debug 会带 `debug-info.device-ids` 白名单 |
| `app-distribution-type` | **`app_gallery`** / `os_integration` / 空 | `app_gallery` = **只允许应用市场安装** |
| `bundle-info.bundle-name` | 包名 | 必须与主包一致 |

### 根因

| 环节 | 事实 |
|---|---|
| 应用内 `bm install` 的调用者 | `bm` 命令行，uid 2000 → 属**侧载通道** |
| worker 的 profile | `app-distribution-type: app_gallery`，`device-ids: []` |
| BMS 判定 | `app_gallery` 的包只认「由应用市场安装」，侧载 → **9568322 not trusted app source** |
| 为什么 `-d` 无效 | `-d` 只是让 bms 按 debug 规则验 pkcs7，**不改变 profile 的分发类型** |
| 为什么包本身没坏 | `hap-sign-tool verify-app` 在电脑上跑是 `Verify success` |

对照：debug 包内嵌的 worker 是 `type: debug` + `device-ids: ['<你的 UDID>']`，
所以**只在白名单设备上**能侧载成功 —— 这就是「自己机器好使、别人手机全挂」的全部原因。

> ⚠️ **从应用市场装的主 HAP 即使被重签，`resources/rawfile/` 里的 worker 仍是原始字节**，
> 签名不会跟着变。所以这个坑**一定会在所有真实用户身上复现**，不是偶发。

### 这个坑为什么必然出现（架构层）

`entry_test` 来自 `entry@ohosTest` target，是**测试模块**：

```json5
// entry/src/ohosTest/module.json5
"name": "entry_test",
"type": "feature",
"deliveryWithInstall": true,
"process": ":worker",
"testRunner": { "name": "OpenHarmonyTestRunner", ... }
```

- 测试模块**不能随 .app 经应用市场分发**（`build-profile.json5` 的 `modules` 里只有 `entry`，
  `.app` 里也只有 `entry-default.hap`）。
- 所以 worker 唯一的安装途径就是运行时 `bm install` —— 正好撞上系统最严的信任检查。
- worker 还硬依赖 `@kit.TestKit`：`delegator.getAppContext()` 拿 Context、
  `Driver.create()` 拉起 `uitest start-daemon` 维持后台存活。这两处让它无法简单改成普通模块。

### 三个方向（按代价排序）

| 方向 | 做法 | 代价 / 风险 |
|---|---|---|
| **A. 改为随包分发** | `entry_test` 改造成正式 `feature` 模块，打进同一个 `.app`（`deliveryWithInstall: true`），由应用市场一起装，**彻底删掉 `bm install`** | 需去掉 `testRunner`、另给 Context 来源、`Driver.create()` 那套后台维持要重做。唯一治本 |
| **B. 承认限制** | 普通用户只用主进程 `dataTransfer` 保活；「激活后台」标注为开发者/自签设备专用 | 零改动，但公众拿不到跨应用长任务 |
| **C. 只补提示** | 把 `9568322` 加进 `WorkerInstaller.ets:532` 的 `trustRoot` 正则，给出可读原因 | 止血，不解决 |

代码现状（`WorkerInstaller.ets`）：

```ts
const badRe: RegExp = /\bfail|error|denied|not\s+allow|9568/i;   // 能捕获 9568322
const trustRoot: boolean = /9568257|pkcs7|verify\s+pkcs7/i.test(insOut);  // 认不出 9568322
```

9568322 落到 `badRe` 但 `trustRoot` 判 false → 用户只看到原始 dump，没有任何可操作提示。

---

## 附录 D：1.2.7.30 / 1.2.7.31 修复了什么（为什么建议 1.2.7.31+）

| # | 缺陷 | 现象 | 修复 |
|---|---|---|---|
| 1 | `isInstalled()` 用裸 `exec` 读 `bm dump` | 输出 20277 字节被 700ms 静默窗口截断，`entry_test` 被截在窗口外 → 界面报「设备上还没有后台模块」，而同一屏又显示「模块 entry_test · 1739 KB」，自相矛盾 | 改用 `execMarked()`，尾部带 `@@SPEND@@` 哨兵，见到才返回 |
| 2 | `isInstalled()` 的 `versionCode` 参数从未被使用 | 系统里有任意版本的 `entry_test` 就判「已就绪」，升级后旧 worker 永不替换 | 从 dump 抠 versionCode 逐项比对；不符则走重装 |
| 3 | `multiDeviceConnection` 未在 `module.json5` 声明 | `KeepAlive` 第一档必失败，`keepAlive` 字段恒为空 | `backgroundModes` 补齐三项 |
| 4 | `/v1/device/memory` 调 `hidumper --mem` | **45 秒超时、输出为空**，并占死串行队列 | 改 `free -m` + `/proc/meminfo`，0.12 秒返回 |
| 5 | `/v1/net/traffic` 调 `hidumper --net` | **30 秒超时**，连带把后续 `/v1/shell` 拖成「鉴权无响应」 | 加 `\| head -12` 消费输出，2.9 秒返回 |

实测（1.2.7.31，26 个只读端点）：全部通过。2026-12-09 真机 78 步跨应用长任务链 78/78 通过（106.39s，单步 0.028~1.581s，平均 0.703s），收尾 `CLOSE_WAIT = 0`。

### 1.2.7.31 追加修复

| # | 缺陷 | 现象 | 修复 |
|---|---|---|---|
| 6 | `multiDeviceConnection` 被系统判恶意活动 | 切后台 ~21s 被 `MaliciousContinuousTaskActivityCheckStopInner` 撤回并 `Freeze pid` | `MODES` / `backgroundModes` 改 **`dataTransfer` 优先**，配套 4 分钟 `updateBackgroundRunning` 刷新 |
| 7 | 保活被撤后界面仍显示「运行中」 | UI 与真实状态脱节，排除故障时被误导 | 订阅 `continuousTaskCancel`，`reassert()` 失败即通知 UI；`onPageShow` 先对账再刷新 |
| 8 | `execMarked` 只去尾部 `;` | 末尾 `# 注释` 或**前导** `;` 会让 `echo @@SPEND@@` 被吞，卡满 30s 超时 | 首尾 `;` 全剥 + 本机 hdcd 用换行分隔哨兵 |
| 9 | 「终端」页 `runTerm()` 拼接 | 注入 `; echo xxx` 与内部 `cd ...;` 拼成 `; ;`，语法错等满 30s | 剥首尾 `;`，全空直接提示不发命令 |
| 10 | 「接入AI」页 AI 卡片 | 只有 DSH GO + 一张含糊的「千问」 | 拆成两栏：DSH GO 主卡 + 「TODAY / Coze / Gemini / GPT」敬请期待 2×2 网格 |

**已知边界**：worker 与主 App 同进程。`aa force-stop com.starpivot.hdctool.xs` 会连 worker 一起杀掉，网关随之断开。正常使用（后台驻留、不从最近任务划掉）不受影响。

### 1.2.7.32 —— 9568322 定位式修复

起因：从应用市场装的版本点「激活后台」必然报 `9568322 not trusted app source`，
旧代码用一个 `trustRoot: boolean` 判不出来，拼空串，用户只看到原始 dump；
且三条降级命令在该场景下输出一字不差，白等 3×60 秒。

| # | 缺陷 | 修复 |
|---|---|---|
| 11 | `trustRoot` 用布尔量装多类原因 | 换成 `InstallVerdict.ets` 的**错误码规则表**：`9568322 / 9568257 / 9568269 / 9568289 / 9568273` 各有一条「做了什么 / 为什么不行 / 该怎么办」，命不中明说「未收录」，不猜 |
| 12 | 三路穷举重试 | 改为**读包内 profile 再决定**：`scanProfile()` 扫 HAP 尾部的签名块明文，取 `app-distribution-type`。`app_gallery` → 传输前就拒绝；`debug` → 单条 `bm install -d`；其余 → 单条裸装。全表只有 `9568269` 允许原地补 `chmod 644` 重跑一次 |
| 13 | debug profile 不带 `-d` 会报 9568257 | 命令由 profile 类型决定：`kind==='debug'` 带 `-d`，`release` 必须不带。这是可推导的，不是试出来的 |
| 14 | 回显说失败就当失败 | 抛错前先问系统（`bm dump` 查 `entry_test` + versionCode）。成功回显文案不是稳定契约，**以 dump 为准** |
| 15 | 状态文件坏了 = 未运行 | `StatusLoad` 三态：`missing / ok / broken / oversize / unreadable`。`status` 只在 `ok` 时非 null，界面单独显示「状态文件异常」 |
| 16 | `online()` 分不清「冻结」和「已死」 | 新增 `liveness()`：心跳新鲜 → 0 次网络；心跳过期但**端口还能握手 = 进程在、被冻结**；握手被拒 = 真没了。带 5 秒节流 + 9 秒保鲜 + 在途去重，按 1.5 秒轮询调不会打爆 |

**发布版的行为变化（重要）**：`app_gallery` 的 worker 现在**在传输前就被拒绝**，
文案直说「普通用户不需要这个功能，系统后台保活已覆盖；跨应用长任务受平台分发策略限制」。
不再假装重试。开发者自签包（debug profile）行为不变。

> 实测判据（2026-12-09，两包各 1.1 MB）：
> release 包内嵌 worker → `kind=release / dist=app_gallery` → **拒绝**；
> debug 包内嵌 worker → `kind=debug / dist=（未声明）` → **放行，命令带 `-d`**。

---

## 附录 G：1.2.7.33 真机实测结论（2026-12-11，VYG-AL30 / 7.0.0.130）

> 这一节全部来自真机，不是推断。凡与上文冲突，以本节为准。

### G1 激活后台的时序（变了）

| 时刻 | 发生什么 |
|---|---|
| t=0 | 点「激活后台」：主界面**先让出 18790**（`api.stop()`） |
| t≈0.4s | 主界面自己 `terminateSelf()` 退出（这是正常退出，不是崩溃） |
| t≈3s | 随包 `entry_worker` 的 `WorkerAbility` 启动，读配置 → bind 18790 |
| t≈3–4s | 可以正常调接口；`/v1/ping` 的 `keepAlive` 应变为 `"dataTransfer"` |

**所以：点完激活不要立刻发请求，等 3~4 秒**（或轮询 ping 到 `keepAlive` 非空）。

### G2 判活只认 `/v1/ping`，**绝不要用 `aa start` 探活**

`aa start ... WorkerAbility` 命中已存在实例时会走热重建：**停旧 core → 等它退净 → 重建**，
期间 18790 会中断 **0.3~2 秒**。拿它当心跳会把服务反复打断。

```bash
# ✅ 正确
curl -s -X POST http://127.0.0.1:18790/v1/ping -d '{}'
# ❌ 错误：不要用它做“确保在跑”
hdc shell aa start -b <包名> -a WorkerAbility -m entry_worker
```

### G3 连接被拒要重试

切换/重建窗口内会出现 `connection refused`。按 **500ms × 2 次** 重试即可，不要直接判「网关挂了」。

### G4 系统限制：主界面一退出，sceneboard 会清整包进程

真机日志：

```
Kill Reason:ClearSession ... callingProcessName=com.ohos.sceneboard ... bundleName=com.starpivot.hdctool.xs
```

主界面 Ability 终止后，桌面（sceneboard）会把这个包的**所有**进程清掉，连刚起的 `:worker` 一起杀。
所以顺序必须是「**先退主界面，延时再起 worker**」——1.2.7.33 已内置 3 秒延时，不要自己改成 0。

### G5 长时任务保活真实边界（2026-12-28 实测更新）

`dataTransfer` 每 5 分钟更新一次通知进度（API 26.0.1 上心跳正常执行）。但在星枢作为本地空闲 HTTP 网关、缺乏真实大流量传输时，HarmonyOS `resource_schedule_service` 的 `TASK_DETECTION` 仍可能在 **~7–8 分钟后**触发系统撤回：

```
TASK_DETECTION: [CheckRecord:108] dataTransfer check fail. uid 20020516
[SP-WORKER] 长时任务被系统撤回：id=… reason=2（1=用户取消 2=系统撤回 3=删通知 4=速率过低 11=违规使用 12=进度未更新）
```

撤回后系统会冻结后台进程（表现为 TCP `connect` 成功但 `recv` 超时、`CLOSE_WAIT` 积压）；此时需要用户切回星枢点「激活后台」或由调试侧 `aa start -b com.starpivot.hdctool.xs -a WorkerAbility` 重新唤醒。撤回或捕获 `9800005` 时星枢已自动清理定时器并置空 `/v1/ping` 的 `keepAlive`。

### G6 并发上限：>4 返回 503 是**设计**

网关内部串行队列，`pending >= 4` 时立即 `503 {"code":503,"error":"gateway busy"}`。
实测：`ui/dump` 并发 8 → 4 成功 + 4×503；`ping` 并发 50 全通（p95 ≈ 89ms）。
**别把这当成故障**；大响应请串行 2~3 并发。

### G7 热点保活：现在能自证

状态文件里两个字段：

| 字段 | 含义 |
|---|---|
| `hotspotRounds` | 已尝试轮数（每 45 秒一轮） |
| `hotspotOk` | 其中成功的轮数 |
| `hotspotPeer` | 最近一次 ping 通的对端（正常应为 `172.17.11.2`） |

真机实测：修复后 `hotspotRounds:14 / hotspotOk:14 / hotspotPeer:172.17.11.2`。
**修之前是 `1/0`** —— 原因是设备侧 shell 会把命令回显，而哨兵写在命令里被回显命中，
导致 `KA_0` 永远匹配不到。现在 `hotspotOk` 不再上涨就说明对端真的不可达（热点没开/容器没起）。

> ⚠️ 系统在**没有客户端连热点**时会自动关热点，这不是应用能对抗的；保活只在「有设备连着」时有效。

### G8 心跳是什么（排查用）

worker 每 **2 秒**把一份 JSON 写到：

```
/data/app/el2/100/base/<包名>/files/background-status.json
```

| 字段 | 含义 |
|---|---|
| `heartbeatAt` | 最后写入时刻；主界面看**6 秒内**有更新 = 在线 |
| `running` / `serving` / `state` | 在跑 / 端口已绑 / serving·waiting·error·finished |
| `round` | 本轮实例标识，防止旧进程的心跳被当成本轮成功 |
| `port` / `servedCount` / `channel` | 监听端口 / 已服务数 / local·pc·none |
| `hotspot*` | 见 G7 |

**典型故障**：`running=true` 但 `heartbeatAt` 不再推进 = 进程被系统冻结（事件循环停摆，文件写不动）。

## 附录 H：实战运维（冻结判定 / 自指死锁 / 基线）

> 全部来自真机实测。完整原始数据见 `references/dsh-go-container-and-ops-lessons.md`。

### H1 先判「是不是被冻结了」——5 秒判定法

纯本地计时，不碰网络：

```python
import time
t = time.time(); time.sleep(10); print(time.time() - t)
```

| 结果 | 含义 |
|---|---|
| 10.0 秒 | 正常 |
| 34 秒 / 163 秒 | **进程被系统挂起过**（不仅仅"慢"） |

**三个症状同时出现即可判定冻结**：
1. 命令发出去没反应；
2. 切回调用方界面，积压的命令瞬间一起执行；
3. 用户在目标 App 那边看着「什么都没发生」。

**它会间歇发生**（实测 12-06/07 正常、12-08 上午卡、12-10 又卡、12-11 消失）。
**别因为「昨天好好的」就排除冻结。**

已经排除的假设（不要再绕回去）：内存不足、热点/WiFi 断、`uitest` 坏了、目标 App 卡、常驻通知被划掉。

### H2 绝不用网关去操作星枢自己

用 `/v1/shell` 发 `aa start <星枢包名>` 想看它界面 —— **三次都把网关当场搞死**：
网关正在处理这条命令，而命令要重启网关本身 = 自指死锁。

- ❌ `aa start` / `aa force-stop` 星枢自己
- ❌ 用点击去点星枢自己的按钮
- ✅ 让用户手动切过去，自己只读 UI 树

### H3 两套通道各管一段

| 通道 | 环境 | 能做 | 不能做 |
|---|---|---|---|
| 星枢 `/v1/shell` | 鸿蒙 uid=2000 | `uitest` / `aa` / `bm` / 文件 / 截屏 | 看不到容器里的安卓文件系统；不能给安卓 App 授权 |
| 安卓侧 `android_shell` | Shizuku / ADB | `pm` / `appops` / `am` / `dumpsys` | 碰不到鸿蒙原生应用 |

例：要让文件管理器读 `Android/data`，只能走安卓侧 `pm grant` / `appops set`；**星枢做不到**。

### H4 重应用冷启：轮询前台，别固定 sleep

中国移动冷启实测 **10~40 秒**，内存紧张时更久，且 **pid 会变**。

```python
for i in range(12):
    time.sleep(4)
    if foreground(dump()) == BUNDLE:
        break
```

**前台判据**：`dumpLayout` 的 JSON 里文档顺序就是 z-order，**第一个 `bundleName` 是前台**
（桌面是 `com.ohos.sceneboard`）。

### H5 性能基线（回归对比用，1.2.7.32 实测）

| 操作 | 耗时 |
|---|---|
| ping / capabilities | 0.02 s |
| device | 0.19 s |
| shell ×8 | 0.06~0.08 s |
| device/memory | 0.13 s |
| process/list | 0.19 s |
| app/list | 0.52 s |
| ui/dump（≈97 KB） | 1.38 s |
| capture（width=1000） | 1.41 s |

**19 项验证清单**（新版本回归时跑一遍）：

```
ping / capabilities / device
shell echo
shell ×8（看抖动）
device/memory、process/list
app/list
ui/dump
capture width=1000
截图后立刻再 ping + shell   ← 这条最有价值
```

**最后一条是核心判据**：截图之后 `ping` 不再是毫秒级，说明网关已经被拖住（该停手了）。

### H6 最容易犯的六个误判

| 你以为 | 真相 |
|---|---|
| 「服务端对令牌头大小写敏感」 | 网关卡死，两种写法都超时 —— 别在协议细节上编故事 |
| 「截图接口有 bug」 | 客户端超时太短，把串行队列堵死了 |
| 「热点关了所以断」 | 进程被系统冻结 |
| 「悬浮窗压住前台」 | 用户切回来跟你说话，前台自然是调用方 |
| 「要打开容器把调用方拉前台」 | 按 Home 就够，别多做 |
| 缩略图量坐标直接点 | 少了 1.28 倍换算 |

## 踩坑清单

| # | 坑 | 说明 |
|---|---|---|
| 1 | 大响应拖死事件循环 | 已修（16KB ArrayBuffer 分片）。仍建议大文件走 shell 侧过滤 |
| 2 | 中文请求体卡死 | 已修（字节级解析） |
| 3 | 无位移命令白等 | 已修（`; echo; echo @@SPEND@@` 哨兵） |
| 4 | keep-alive 挂死 | 服务端一连接一请求，**必须 `Connection: close`** |
| 5 | 截屏 ok:false | 息屏/锁屏，先 `screen/wake` |
| 6 | `/v1/shell` 报「未开启」 | 「中枢」页手动开 |
| 7 | 坐标不对 | 优先 dump 取 bounds，不要目测 |
| 8 | 卓易通容器连不上 | 需开「局域网访问」；容器 NAT 可能只到 `SYN_RECV` |
| 9 | 虚拟屏建屏报 403 / err 201 | 安装包未签入 `ACCESS_VIRTUAL_SCREEN` ACL；换带 ACL 的包后直接用 `star_screen_virtual` `open`（详见 `references/virtual-screen-ai-guide.md`） |
| 10 | 换版本 token 变 | 各版本 preferences 独立，取 token 要按当前包路径 |
| 11 | 客户端超时太短把网关打坏 | 8s 超时连打重端点 → 串行队列堵死，30 分钟不自愈。**必须按分档超时表** |
| 12 | 没插 USB 就以为网关挂了 | 走热点 `192.168.43.1:18790` 与 USB 无关。**先看 `ipconfig` 有没有 `192.168.43.x`** |
| 13 | uitest 僵死被误判成星枢故障 | `ps` 看 `uitest start-daemon` 的 TIME+；用 `/v1/process/kill` 杀掉即可，不用重启手机 |
| 14 | `bm install` 打断网关 | 安装自己会 force-stop 应用 → 网关瞬断（`WinError 10061`）。**这是预期**，等 10s 或 `aa start` 拉回。期间用 `hdc tconn IP:PORT` 兜底 |
| 15 | 装包后 `broker:false` | 装包重置了 App 与 hdcd 的会话。`aa force-stop` + `aa start` 一次即可恢复 |
| 16 | 覆盖安装会清掉 `entry_test` | `bm install` 主包会移除旧 worker 模块。装完必须补装 worker，否则「激活后台」无从拉起 |
| 17 | 长时任务反而挡住 worker | `multiDeviceConnection` 保活让主 App 无法被 `aa force-stop` 杀掉，端口不释放 → worker 被加载进主 App 现有进程。**1.2.7.31 起主保活已换 `dataTransfer`**，此坑降级；真要重启仍建议先在界面关网关再 force-stop |
| 18 | **dump 到的 UI 不是当前前台** | 树里混着桌面/输入法/后台 App 的节点；启动 App 后立刻 dump 可能还是旧界面。**先 `fg()` 确认，再按 bundleName 过滤，启动后等前台切过去** |
| 19 | **接口返回 200 但界面没反应** | 「命令发出去」≠「操作生效」。点击可能落在错误坐标（元素算偏 20px 就点空）或被弹窗挡住。**每次操作后 dump 复查**——见「原则 4」 |
| 20 | **截图坐标直接当点击坐标用** | `capture` 返回图的尺寸可能被你缩放（传了 `width`），和手机物理像素不是 1:1。**必须按 `REAL_W / SHOT_W` 换算**，或干脆只用 `ui/dump` 的 bounds |
| 21 | **`text` 为目标却点了父容器** | 很多自定义控件的 `text` 在子节点、可点区域在父节点。**点不中时试试点 bounds 面积更大的祖先** |
| 22 | **`/v1/app/start` 后立刻 dump 拿不到新界面** | 首帧未渲染完。要轮询 `fg()` 直到目标 bundle 出现，再 `sleep(0.8)` 等布局稳定 |
| 23 | **`code:0` 但 `out` 为空被误判失败** | `shell` 里 `mkdir`、`rm` 这类成功但无输出的命令就是这样。**只看 `code !== 0` 才算失败** |
| 24 | **点输入框后直接输文字，结果输空或输错框** | 弹出软键盘会顶起并重排页面，点击前的旧坐标作废。**必须点框后重新 `ui()` 在上半区定位，再 `input_text` 并回读验证**（见配方 3） |
| 25 | **软键盘挡住底部提交按钮** | 提交前先调用 `dismiss_kb()` 探测是否仍在输入态（底部出现输入法键位再发 `Back`），**不要无条件发 `Back`**，否则无键盘时会误退上一页 |
| 26 | **窄标签 / 贴边控件总点不中** | 如单选框 `"A."` 太窄可向右偏移点击正文区（如 `x2 + int(real_w * 0.15)`）；控件贴左右边缘被截断时先横向滑回屏幕中央再点 |
| 27 | **PC 端 `HTTP_PROXY` 把手机 IP 也代理掉** | 环境里设了 `HTTP_PROXY=http://127.0.0.1:7897` 且 `NO_PROXY` 不含 `192.168.43.1` / `172.17.11.1` 时，请求会走代理并在 ~10s 报 `502`。**Python 用 `urllib.request.build_opener(urllib.request.ProxyHandler({}))`，curl 用 `--noproxy '*'`** |
| 28 | **容器网桥全超时却怪「关了 Wi-Fi」** | 只开热点、关 Wi-Fi 时 `anco-wlan1 (172.17.11.1)` 仍在线、`ping 172.17.11.2` 仍 `1ms`。全超时的真凶是主进程被冻结（`1:freezer:/Frozen`），见附录 E。**先查 cgroup，再谈网络** |
| 29 | **只开「USB 调试」不开「无线调试」** | 本机 `127.0.0.1` 上不会有任何 hdc TCP 端口，星枢必然连不上。无线调试在某些状态下需要「个人热点」或任意 Wi-Fi 才可点亮，但**不要求能上外网** |
| 30 | **手机端 AI 比电脑端慢十倍** | 典型症状：一次只发一个请求、每步都要重新 dump 整棵 UI 树、还要截图判断。**根因是调用节奏，不是网关**（网关实测 0.03~1.5 秒/次）。解法见「原则 0」：一次思考跑一整段脚本 |
| 31 | **把 UI 树 / 截图 base64 直接喂给模型** | `/v1/ui/dump` 80~180KB、720p 截图 base64 60~100KB。一次进上下文就要好几秒，且后续每轮重复计费。**必须脚本内解析、只 print 命中项（~120 字节）** |
| 32 | **`attributes` 兼容坑导致「明明看到却找不到」** | 星枢 dump 树的节点**有的是 `{attributes:{text,bounds}}`，有的是扁平 `{text,bounds}`**。只读 `node['attributes']` 会漏掉一半控件，报 `node not found` 但你截图明明看见了。**取值一律 `a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n`** |
| 33 | **长任务链一步崩掉、后面全没跑** | 脚本里某步 `raise`，结果 78 步只跑完 12 步，还误判成「网关挂了」。**单步必须 try/except 包住，记 FAIL 继续，最后统一看汇总**（原则 10） |
| 34 | **`sleep(2~3s)` 求稳反而把 5 分钟跑成 10 分钟** | 真机 78 步带 0.5 秒间隔只要 106 秒。间隔超过 1 秒纯属浪费，界面 0.4~0.6 秒就渲染完了 |
| 35 | **「激活后台」报 9568322 `not trusted app source`，且三路重试全同一句** | 详见附录 F。这不是包坏了，是**内嵌 worker 的 profile 分发类型不对**：`app-distribution-type: app_gallery` 的包只能由应用市场安装，应用内 `bm install` 属侧载通道，必被拒。`-d` / `-d -u 100` 改变不了分发类型，所以三路输出一字不差。**先解 profile 看 distribution-type，再决定往哪查** |
| 36 | **`mode:"text"` 找不到开关状态和无文本 FAB 按钮** | `mode:"text"` 不含 `checked` 属性且会略过无文本图标/FAB（比例估算容易偏差百余像素）。读开关或点 `+`/图标按钮需用完整 `dump {}` 或 `/v1/ui/find` 查 `id` |
| 37 | **`/v1/screen/text` 无焦点也返回 `ok:true`** | 没激活输入框时静默空打。固定套路：点框 → `key 2055`（退格）清旧词 → `screen/text` → `dump` 校验输入框文本等于目标词后再提交 |
| 38 | **连续切重应用后偶发「假死」** | 症状：截图能出图、dump 有节点，但点击全无反应。判据：点已知可跳转控件后 dump 不变；恢复：`app/stop` → `app/start` 冷重启 |
| 39 | **红包/领券弹窗的 `✕` 不在右上角** | 常在弹窗**下方居中或外侧**；切勿误点「立即领取/全部收下」，点前先 `dump`/`capture` 确认无浮层遮住底层按钮 |
| 40 | **`key 2`（BACK）偶发丢失** | 按下后若界面未变化应再补按一次；强制登录拦截只关弹层报 `BLOCKED` |
| 41 | **内容流搜索前 3 条混入广告** | 视频/图文社区搜索列表前几条常带「广告/立即下载」标记，统计结果时需剔除 |

---

## 安全边界

- 执行身份是 **uid=2000(shell)，不是 root**
- 读不到 `/data/app`，改不了系统分区
- `/v1/shell` 是最高权限端点，用完建议关掉
- 令牌等于手机控制权，不要泄露、不要提交到代码仓库
- 开 `0.0.0.0` 监听后同网段可探测端口（但仍需令牌）

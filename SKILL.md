---
name: starpivot-phone-control
description: 通过 StarPivot（星枢）本机 HTTP 网关，用 uid=2000 的 hdc shell 能力操控 HarmonyOS 手机——截屏、点击、滑动、输入、UI dump、进程/应用/文件/网络管理，以及虚拟屏（画中画小窗/静默）隔离操作。含 30 秒上手代码、并发地址探测、完整 acts 语法、计算器真机示例、错误码速查与提速方法论。当需要操作鸿蒙手机、读取屏幕内容、自动化 App 操作，或排查星枢网关连不上时使用。
license: MIT
metadata:
  version: 1.2.7.38-hdctool
  package: com.starpivot.hdctool.xs
  upstream: https://github.com/XiotenStellar67/StarPivot
  platform: HarmonyOS NEXT / API 12+
whenToUse: 用户要在鸿蒙/HarmonyOS 上做截屏、点击、滑动、输入、shell、文件/进程/应用管理、虚拟屏隔离运行 App，或排查「星枢网关连不上」「越跑越慢后全超时」「手机端 AI 操控比电脑端慢很多」。
---

# 星枢（StarPivot）手机控制技能

**执行身份是 uid=2000 shell（不是 root）**：可截屏、模拟点击/滑动/按键/输入、dump UI 树、管理进程/应用/文件/网络；读不到 `/data/app`，改不了系统分区。

> 技能仓库：`https://github.com/mijumiju10086/starpivot-phone-control`（`SKILL.md` + `references/`）。
> 上游星枢源码：`https://github.com/XiotenStellar67/StarPivot`。

## 0. 零上下文 AI 必读：5 条提速铁律

1. **不要预写长篇计划、不要复述规则**，每次思考控制在 3 行以内，直接发工具调用。
2. **已知包名直接 `open`**：`POST /v1/screen/virtual {"action":"open","bundle":"<包名>"}`（默认 `auto_pip` 自动弹小窗，`pipVisible:true` 即小窗真实可见；要完全不打扰用户显式传 `"mode":"silent"`）。不要先查 `app/list`、不要先截图。
3. **建屏后作用域自动锁定**：后续 `ui/act`、`tap`、`swipe`、`key`、`dump` 不传 `displayId` 均落在该虚拟屏；**虚拟屏活动期间，显式传 `displayId:0` 的写操作及 `action:"scope","displayId":0` 一律硬拦截返回 `409 mainScreenBusy:true`**（只读 `capture`/`find` 仍可读主屏；要写主屏请先 `destroy`）。`open` 回执自带 `lines` 编号表，直接用，别反复 `dump`/截图。
4. **一条 `acts` 串完确定动作**：例 `i keyCode_16; i keyCode_1; i keyCode_2; i keyCode_12; i keyCode_3; i keyCode_18`（计算器 12+3=15）；减少模型往返（每次思考 3–8s，占总耗时 80%+）。
5. **遇错只看 `hint` 改一次**：同一动作失败两次立刻换坐标或报告用户，**严禁连按返回键试错**。若 `409 virtualScreenEmpty:true` 说明虚拟屏里的 App 被退出了，重新 `open`；若 `409` 提示锁屏/息屏，请用户解锁后再试（不是缺 ACL）。
6. **硬止损（防埋头空转）**：同一目标超过 **3 步未实质推进**，或连续失败 **2 次**，或 `/v1/ping` 超时，**立刻先用 1 句话向用户汇报当前卡点与已完成进度**，禁止在长对话里闷头烧 token。新任务建议开新对话，推理档用低/中档（长对话 >200K token + 高推理档会严重拖慢每步响应）。

## 1. 30 秒上手（完整可照抄脚本）

```python
import json, urllib.request, urllib.error, concurrent.futures

PORT = 18790
# 令牌只放进程内，绝不打印、不提交仓库：从手机
# /data/app/el2/100/base/com.starpivot.hdctool.xs/files/api-config.json 读 token
TOKEN = '<32位纯十六进制令牌>'
OP = urllib.request.build_opener(urllib.request.ProxyHandler({}))

def ping(host, timeout=0.8):
    try:
        req = urllib.request.Request(f'http://{host}:{PORT}/v1/ping',
            data=b'{}', method='POST',
            headers={'Content-Type': 'application/json', 'Connection': 'close'})
        with OP.open(req, timeout=timeout) as r:
            return json.loads(r.read().decode())
    except Exception:
        return None

# 并发短超时探测（0.8s），不是逐个串行死等 15s
hosts = ['172.17.11.1', '172.17.1.1', '172.17.0.1', '127.0.0.1']
with concurrent.futures.ThreadPoolExecutor(max_workers=len(hosts)) as ex:
    alive = [h for h, r in zip(hosts, ex.map(ping, hosts)) if r and r.get('ok')]
BASE = 'http://' + (alive[0] if alive else '172.17.11.1') + ':' + str(PORT)

def call(path, body=None, timeout=60):
    data = json.dumps(body or {}).encode()
    headers = {'Content-Type': 'application/json', 'Connection': 'close',
               'X-StarPivot-Token': TOKEN}  # 只有纯 token，别粘中文说明/空格/引号
    req = urllib.request.Request(BASE + path, data=data, method='POST', headers=headers)
    try:
        with OP.open(req, timeout=timeout) as r:
            return json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        return json.loads(e.read().decode())

print(call('/v1/ping'))
print(call('/v1/screen/virtual', {'action': 'status'}))
```

### 虚拟屏计算器真机可跑例（123 + 456 = 579）

```python
r = call('/v1/screen/virtual', {'action': 'open', 'bundle': 'com.huawei.hmos.calculator'})
# 回执 lines 已带 #id，运算符按钮 text 为空，必须用 i keyCode_*（或编号表 t N），不能用 w +
acts = ('i keyCode_16; i keyCode_1; i keyCode_2; i keyCode_3;'
        ' i keyCode_12; i keyCode_4; i keyCode_5; i keyCode_6; i keyCode_18')
print(call('/v1/ui/act', {'acts': acts}))
print(call('/v1/ui/dump', {'mode': 'numbered'}))   # 显示 579
print(call('/v1/screen/virtual', {'action': 'destroy'}))
print(call('/v1/screen/virtual', {'action': 'status'}))  # active:false, screenId:-1
```

- **必须先点 AC（`i keyCode_16`）**：后台计算器 Ability 会复用，静默打开时经常残留旧式/旧值；`clear` 是 Ctrl+A+Delete，对计算器表达式框只会逐字退格，不能一次清空。
- `keyCode_0..9` 是数字；`keyCode_12` 是 `+`；`keyCode_18` 是 `=`（跨两行的大按钮）；`keyCode_16` 是 AC。运算符 `Button` 的 `text`/`description` 为空，`w +` 必报「未找到控件」。
- 销毁后复核 `status.active === false` 且画中画小窗已消失。

### 虚拟屏作用域：为什么 AI 还会点到主屏

- `open` 成功后作用域自动锁定：网关把 `displayId` 记在进程内存 + 应用级 `active-vs-scope.json`。**虚拟屏活动期间，所有写操作（`tap`/`swipe`/`key`/`text`/`ui/act`/`ui/wait`/`ui/dismiss`/`ui/record`/`app/start`/`app/startwait`/`app/stop`）及 `action:"scope","displayId":0` 只要显式传 `displayId:0`，一律返回 `409 mainScreenBusy:true` 硬拦截**；要操作物理主屏必须先 `destroy` 虚拟屏。
- 判断锁没锁住看回执：`targetScope` 必须是 `virtual_auto_scope`（或显式时 `virtual_explicit`）；`status` 里看 `scopeLocked:true` 且 `scopeDisplayId > 0`。
- 一旦回执 `targetScope:"main"` 就是作用域失效：**立即重新 `open`，禁止在主屏继续点**。新版网关在作用域屏瞬时不可见时会 150ms 重试，确认不了就回 `404 displayId 不存在或已被销毁`，绝不静默落主屏。
- 常见踩坑：① `destroy` 之后再操作（作用域已解锁）；② 只调 `app/start` 没先 `open`（普通启动不建屏）；③ 误传 `displayId:0`（写操作现已硬拦 `409 mainScreenBusy:true`，勿重试）；④ 网关从主界面进程切到 `:worker` 时旧版会丢作用域（新版靠 `active-vs-scope.json` + 存活校验续上）。

## 2. 网关地址与鉴权

| 场景 | 首选地址 | 说明 |
|---|---|---|
| 个人热点（卓易通容器 / 电脑） | `http://172.17.11.1:18790` | 实测最稳 |
| Wi-Fi 局域网 | `http://172.17.1.1:18790` | 备选 |
| 蜂窝数据 | `172.17.0.1` | 多半不通 |
| 手机本机直连 | `http://127.0.0.1:18790` | 容器内 `127.0.0.1` 指向容器自己，不是手机 |

- **只有 `/v1/ping` 免令牌**；`/v1/capabilities` 等其余接口均需 `X-StarPivot-Token`。
- 令牌是 **32 位纯十六进制（[0-9a-fA-F]{32}）**，从手机 `/data/app/el2/100/base/com.starpivot.hdctool.xs/files/api-config.json` 的 `token` 字段读取，或星枢「中枢」页复制；**单独一行，只放纯 token**，严禁把中文说明/空格/引号粘进请求头。401 的 `hint` 会提示这一点。
- PC 端设了 `HTTP_PROXY` 时，务必用 `urllib.request.build_opener(urllib.request.ProxyHandler({}))` 或 `curl --noproxy '*'`，否则手机 IP 被代理掉报 502。
- 探测用 `/v1/ping` + 0.8s 并发短超时；连到但 recv 超时说明网关队列堵死，先停手，别密集重试。
- `/v1/shell` 默认关闭，需用户在「中枢」页手动开启；`guardOn` 白名单开启时还需 `X-StarPivot-Caller`。
- **容器与客户端实测（2026-12-29）**：DSH-Go 首次或重装后需在星枢「接入AI → 接入 DSH GO → 一键打开所需功能」开启 `listenAll:true` 并重启后台托管绑定 `0.0.0.0:18790`；Cube Agent 等客户端会对聊天框内连续 32 位 hex 令牌脱敏替换成占位符，且长期前台驻留可能触发系统冻结星枢后台（拉回前台约 28ms 恢复）。

## 3. 核心 API 速查

### 虚拟屏 `/v1/screen/virtual`

| action | 说明 |
|---|---|
| `open` | 一步建屏/复用 → 启动 `bundle` → 等就绪 → 直接返回编号 `lines`；默认 `mode:"auto_pip"`，显式 `mode:"silent"` 才静默。`pipVisible` 会校验 `boundScreenId === currentScreenId` 且 WMS 真实可见；若建屏时宿主窗口在后台（`1300013`）回 `pipVisible:false` + `pipWarning`；若检测到另一进程残留的旧小窗会额外回 `stalePipDetected:true`（新版星枢主界面已通过轻量 `vsWatchTimer` 自动关闭旧小窗）。默认复用现有屏；`replace:true` 或自定义 `width/height/density` 强制新建 |
| `status` / `list` | 查当前 `active`、`screenId`、`surfaceBound`、`pipVisible`；不触发隐式绑定 |
| `destroy` | 先停 PiP 小窗、再销毁虚拟屏、清作用域锁；回执 `pipStopped:true/false` 如实核验 WMS（若仍检测到跨进程残留旧小窗则回 `pipStopped:false` + `stalePipDetected:true`） |
| `scope` / `frame` / `surface` / `restore_surface` | 作用域与 Surface 底层操作 |

- `displayId:0` 是物理主屏；`open` 里传 `displayId:0` 返回 400。
- **虚拟屏硬拦截全局 Home/Power/Sleep**（`1`/`3`/`18`/`2600` 含前导零、大小写、组合键），HTTP `400`、`done:[]`、`blockedKey`，防止切回主屏桌面/锁屏；`k back` 会被网关转成数字 4 槽 `keyEvent 2 0 0 displayId` 定向注入。回首页用 `open` 或 `acts:"app <包名>"`。
- 锁屏/息屏时建屏失败 `err 201`，网关区分后回 `409` 提示解锁，不是缺 ACL；解锁态仍报 `201` + `ACCESS_VIRTUAL_SCREEN` 才是签名缺 ACL，必须换带 `ACCESS_VIRTUAL_SCREEN` 的 Debug ACL 签名包（重试代码无效）。

### UI 操作

| 端点 | 用法 |
|---|---|
| `/v1/ui/dump` | `mode:"text"` 轻量文本（默认）；`mode:"numbered"` 返 `seq`+`lines`（`3\|TextInput\|...\|#id`）；`mode:"json"` 全树，超 48000 字符返回 `413`（`ok:false, truncated:true`，**勿裸 `json.loads`**）。虚拟屏活动时 `displayId:0` 返回 `409 mainScreenBusy:true`（防卡死队列） |
| `/v1/ui/find` | `{"text":"..."}` 或 `{"id":"..."}`，只回命中节点（~113 B），回执统一带 `targetScope`/`displayId` |
| `/v1/ui/act` | `acts` / `steps` / `flow` 三选一；返回 `changed`、`targetScope`、`lines`、`view`。批量失败即停，回 `done`、`error`、`stopped:true`，别重放整批 |
| `/v1/ui/wait` | `{"anyText":["搜索","消息"],"timeout":12000}` 或等节点稳定，**绝不自写 `while dump` 轮询** |
| `/v1/ui/dismiss` | 弹窗自愈（不点允许） |
| `/v1/screen/capture` | `{"since":"last"}` 无变化只回 `unchanged:true`；回执统一带 `targetScope`/`displayId`（只读 `capture`/`ui/find` 显式传 `displayId:0` 仍可读主屏；写操作及 `ui/dump` 传 `displayId:0` 会被硬拦 `409 mainScreenBusy:true`）；`width` 缩放后坐标必须按 `REAL_W/SHOT_W` 换算 |
| `/v1/app/list` | `{"namesOnly":true,"filter":"settings"}` 轻量包名 + 60s 缓存 |

### `acts` 完整语法

| 简写 | 含义 |
|---|---|
| `c` / `click` / `tap` | `x,y` 坐标点击（如 `c 640,1400`） |
| `t` / `n` / `tapn` | 按 `numbered` 编号点击（如 `t 3`；**不要传 `x,y`**；编号表 **60s** 内有效，动作后会清空，失效报错会明示「过期/越界/跨屏/已执行动作」） |
| `i` / `tapid` | 按控件 `id` 点击（运算符等无文字按钮必须用这个） |
| `w` / `taptext` | **仅按控件文字**点击（无文字按钮会报「未找到控件」） |
| `x` / `type` | 向焦点输入框输入文本 |
| `xe` / `textenter` | 输入并回车（搜索框提交；聊天框回车是换行，须末尾再加 `taptext 发送`） |
| `k` / `key` | `back` / `enter` / `del` 等按键（鸿蒙 BACK=`2`、HOME=`1`，不是 Android 3/4） |
| `s` / `swipe` | 滑动 `x1,y1,x2,y2,duration` |
| `u` / `wait` | 等待毫秒 |
| `wt` / `waittext` | 等待指定文字出现 |
| `a` / `app` | 启动包名（虚拟屏作用域下会定向拉进该屏） |
| `clear` / `cls` | 清空输入框 |

- `steps` 是长写法：`taptext 搜索; wait 350; clear; text STAR; wait 500`。
- `view` 可选 `full`/`diff`/`none`/`numbered`；终点动作已知可传 `verify:false` 省 ~0.7s。

## 4. 提速与稳定性

- **一次思考跑一整段脚本**：把「切页→点输入框→输文本→执行→验证→清屏」写在一个 Python 脚本里，而不是每步单开一轮对话（真机 78 步 106 秒 vs 每步对话 10 分钟+）。
- **服务端分档超时**：device≈0.2s、ui/find≈1s、ui/act+verify≈1.5s、verify:false≈0.4–0.8s；常规客户端超时 15s，shell/截图 ≥30s。
- **后台冻结**：低流量约 7–8 分钟可能被系统 `TASK_DETECTION` 撤回；先在星枢「中枢」页点「激活后台」，或用 `hdc shell aa start -b com.starpivot.hdctool.xs -a WorkerAbility` 唤醒。判活只认 `/v1/ping`，**不要用 `aa start` 探活**（它会重建 core 并销毁刚建的虚拟屏）。
- **并发上限**：>4 返回 `503` 是设计，不是故障；业务请求串行。
- **响应精简**：脚本内解析 UI 树、只 print 命中项；取值一律 `a = n.get('attributes') if isinstance(n.get('attributes'), dict) else n`（节点有扁平/嵌套两种格式）。

## 5. 错误码速览（完整版见 `references/error-codes.md`）

| 码 / 文本 | 处理 |
|---|---|
| `401` / `-32001` | 令牌缺失或不匹配；核对纯十六进制 token |
| `400` 虚拟屏全局键 | `Home/Power/Sleep` 被拦截，改用 `open` 或 `app <包名>` |
| `400` `acts 解析失败` | `acts`/`steps`/`flow` 混传或语法错 |
| `400` `acts/steps 不能传给 /v1/screen/virtual` | 动作请调 `POST /v1/ui/act`（`/v1/screen/virtual` 只收 `action`） |
| `400` `不支持 app 字段` | `open` 请改用 `bundle` 传完整应用包名 |
| `403` `blocked-host` | `/v1/net/http` SSRF 防护；直连 `BASE` 别绕道 |
| `404` 指定 displayId 不存在 | 去掉 `displayId` 重新 `open` |
| `409` `mainScreenBusy:true` | 活动虚拟屏存在时，`displayId:0` 的写操作、`action:"scope","displayId":0` 和 `dump displayId:0` 一律被硬拦；省略 `displayId` 或先 `destroy` 虚拟屏 |
| `409` `virtualScreenEmpty:true` | 虚拟屏内 App 被退出，重新 `open` |
| `409` 锁屏/息屏 | 请用户解锁，不是缺 ACL |
| `413` `truncated:true` | `mode=json` 超 48000 字符；改 `numbered`/`text`/`ui/find` |
| `503` / -32002 / -32003 | 队列满或排队超时，串行等 1s 重发 |
| `504` / -32004 | 执行超时，动作可能已部分的执行；**先 dump 确认现场再决定**，绝不盲重发 tap/text |
| `2097177` / `10104001` | AMS 后台拦截 / Ability 不存在；用 `open` 或查真实 mainAbility |
| `9568322` | 内嵌 worker 签名分发类型不对，终局别重试，换 Debug ACL 包 |
| `1300013` / `1300034` | PiP 宿主窗口未显示 / 悬浮窗冲突；用 `open` 或先 `destroy` |

## 6. 更新 Skill（GH 直连与 codeload 兜底）

```python
import urllib.request, tarfile, io, os
OP = urllib.request.build_opener(urllib.request.ProxyHandler({}))
url = 'https://codeload.github.com/mijumiju10086/starpivot-phone-control/tar.gz/refs/heads/main'
data = OP.open(url, timeout=60).read()   # git clone 偶发 GnuTLS recv error (-110) 时用这个
with tarfile.open(fileobj=io.BytesIO(data), mode='r:gz') as tf:
    for m in tf.getmembers():
        if '/' in m.name and m.isfile():
            out = os.path.join('F:/ai信息/.dsh/skills/starpivot-phone-control',
                               *m.name.split('/')[1:])
            os.makedirs(os.path.dirname(out), exist_ok=True)
            with open(out, 'wb') as f:
                f.write(tf.extractfile(m).read())
```

## 7. 延伸阅读

- `references/control-playbook.md`：正确写法硬模板
- `references/virtual-screen-ai-guide.md`：虚拟屏 + 画中画小窗完整教程
- `references/error-codes.md`：错误码完整速查
- `references/dsh-go-container-and-ops-lessons.md`：DSH-Go 容器与运维教训
- `references/uitest-facts-and-cross-project-lessons.md`：uitest 事实表
- `references/archive-release-notes.md`：1.2.7.30–1.2.7.33 历史发布与真机实测归档

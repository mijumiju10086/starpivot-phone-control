---
name: starpivot-phone-control
description: 通过 StarPivot（星枢）本机 HTTP 网关，用 uid=2000 的 hdc shell 能力操控 HarmonyOS 真机（计算器、QQ、微信、设置、图库、查电量/WiFi/亮屏时间、截图、点击、滑动、输入、UI dump、后台小屏/虚拟屏隔离运行）。**在 DSH-Go / 安卓容器里，凡用户要求「用手机/打开计算器/QQ/微信/设置/查手机状态/发消息撤回/后台偷偷运行/别打扰我」，必须优先走本技能——容器自带的 apps/screen/android_shell 看不到鸿蒙原生 App！** 含 10 秒速查卡、并发地址探测、acts 语法、错误码与防死循环铁律。
license: MIT
metadata:
  version: 1.2.7.38-hdctool
  package: com.starpivot.hdctool.xs
  upstream: https://github.com/XiotenStellar67/StarPivot
  platform: HarmonyOS NEXT / API 12+
whenToUse: 凡用户用日常话要求操作手机或查手机信息——如「用手机计算器算一下」「打开QQ/微信/设置/图库」「看看电量/WiFi/系统版本/亮屏时间」「别打扰我刷手机在后台偷偷做」「建个小屏/虚拟屏」「截图看屏幕上啥」「发消息再撤回」，或安卓容器自带工具报「找不到计算器/无障碍未开启/读不到屏幕」，或排查星枢网关连不上、慢、超时时，都必须优先触发本技能。
---

# 星枢（StarPivot）手机控制技能

**执行身份是 uid=2000 shell（不是 root）**：可截屏、模拟点击/滑动/按键/输入、dump UI 树、管理进程/应用/文件/网络；读不到 `/data/app`，改不了系统分区。

> 技能仓库：`https://github.com/mijumiju10086/starpivot-phone-control`（`SKILL.md` + `references/`）。
> 上游星枢源码：`https://github.com/XiotenStellar67/StarPivot`。

## 0. 零上下文 AI 必读：极速速查卡与提速铁律

### 0.0 通用 10 秒速查卡（**先看这 6 条，不要盲探！**）

1. **地址并发探测（0.8s）+ 不可达硬止损**：容器/热点 `172.17.11.1:18790` → 容器网卡 `172.17.0.1:18790` → PC fport `127.0.0.1:18790` → Wi-Fi `172.17.1.1:18790`（`POST /v1/ping` 免令牌）。**容器内 `127.0.0.1` 是容器自己，不是手机！** **若全部超时/不可达，说明星枢进程被系统冻结或未开启后台托管：严禁 fallback 到容器 `apps`/`screen` 或翻 `/proc/net/route` / `fib_trie`，直接 1 句话停下请用户点开一下星枢唤醒（或检查「后台托管」）。**
2. **令牌防死循环铁律**：优先读 `~/.cache/starpivot/token.txt`（或本次对话用户提供的 32 位纯 hex 令牌）。若返回 **`401`**：**严禁 `find /`、严禁翻 `.dsh/storages` / `.mnemon` / 环境变量猜令牌！**（容器内永远读不到鸿蒙 `/data/app/.../api-config.json`！）直接 1 句话停下请用户在星枢点「复制令牌」发给你；一旦验证新令牌返回 `200`，**立刻覆盖写回 `~/.cache/starpivot/token.txt`**，避免下个对话重复踩坑。
3. **唯一虚拟屏入口**：**所有虚拟屏操作只走 `POST /v1/screen/virtual` + `body.action`**（`open` / `create` / `status` / `list` / `destroy`）。**严禁探测 `/v1/vs/*` 或 `/v1/screen/virtual/*`**（实测全 404）。
4. **模式判定（默认主屏！）**：用户提到「虚拟屏 / 建屏 / 小屏 / 隔离 / 在后台偷偷 / 别打扰我刷手机」→ **VS 模式**（第 1 步直达 `POST /v1/screen/virtual {"action":"open","bundle":"...","mode":"silent"}`，**同一任务全程复用同一个屏，拿到最终结果后再统一 `destroy` + `status` 复核，严禁每试一次就 `destroy` 重建！**）；**否则一律 MAIN 模式**（先 1 次 `action:"status"` 确认无活动虚拟屏且 `ok:true`，再用 `POST /v1/ui/act {"acts":"a <包名>; u 800"}` 主屏启动，**不建屏、不销毁**）。
5. **核心 5 端点 + 别多调 `ui/dump`**：`/v1/screen/virtual`、`/v1/ui/act`（`acts`）、`/v1/ui/dump`（**必传 `"mode":"numbered"`**，默认 `mode:"json"` 超 48KB 报 `413`！）、`/v1/ui/find`、`/v1/screen/capture`。**关键：`/v1/ui/act` 在 `acts` 或虚拟屏下默认已返回最新编号 `lines`（字段名是 `lines`，不是 `dump`/`text`！），严禁每次 `ui/act` 后再紧跟多余的 `ui/dump`！** 计算器结果直接从 `lines` 的 **`#id_global_exp`**（或 `#id_first_text`）读取。启动 App 直接用 `acts:"a <包名>"`，不要猜 `aa start -a EntryAbility/MainAbility`（会报 10104001/404）。常用包名：`QQ=com.tencent.mqq`、`计算器=com.huawei.hmos.calculator`、`设置=com.huawei.hmos.settings`、`微信=com.tencent.wechat`、`图库=com.huawei.hmos.photos`。不要先调 `/v1/app/list`、`/v1/status` 或截图。
6. **短思考 + `acts` 速写 + 1:1 坐标 + 计算器键表**：每次思考 ≤ 2 行短句，不写英文长段推理。常用 `acts`：`a <包名>`（启动）、`t N`（点编号）、`tap x y` / `longtap x y`、`i <id>`（按 id 点）、`x <文本>`（输入）、`clear`（清空）、`u 300`（等待 ms）、`k back`（返回）、`s x1 y1 x2 y2`（滑动），分号串联一次性发出！坐标 1:1 原生像素，严禁缩放或验证分辨率。**计算器 `keyCode` 全表（必先 `i keyCode_16` 清零，结果明显不对先清零重算！）**：`0–9=keyCode_0..9`、`%=10`、`.=11`、`+=12`、`÷=13`、`×=14`、`-=15`、`C/AC=16`、`⌫=17`、`==18`。

### 0.1 QQ 发消息+撤回标准模板（**默认主屏；仅用户明确要求时才建虚拟屏**）

**模式判定（必须先做）**：用户消息明确提到「虚拟屏 / 建屏 / 隔离运行 / 不打扰主屏」→ `VS=True`；否则 `VS=False`（默认），直接操作主屏，**不建屏、不销毁**（仅允许一次 `action:"status"` 做路由安全检查，`status` 失败同样停止）。

**第 1 个工具调用就发下面这段脚本，不要先探测、不要先查 app/list、不要先截图、不要先读文档摘要：**

```python
import os, json, re, urllib.request, urllib.error, concurrent.futures

# ===== 仅当用户明确要求"虚拟屏/建屏隔离"时置 True；默认 False = 直接主屏 =====
VS = False

TOK_FILE = os.path.expanduser('~/.cache/starpivot/token.txt')
TOKEN = open(TOK_FILE).read().strip() if os.path.exists(TOK_FILE) else ''
if len(TOKEN) != 32:
    raise RuntimeError('缺少有效 32 位令牌：请在星枢点「复制令牌」发给我（不要 find / 搜容器）')
PORT  = 18790
OP = urllib.request.build_opener(urllib.request.ProxyHandler({}))

def _ping(host):
    try:
        req = urllib.request.Request(f'http://{host}:{PORT}/v1/ping', data=b'{}', method='POST',
            headers={'Content-Type': 'application/json', 'Connection': 'close'})
        with OP.open(req, timeout=0.8) as r:
            return host if json.loads(r.read().decode()).get('ok') else None
    except Exception:
        return None

# 关键：容器内 127.0.0.1 是容器自己！按 容器/热点 -> 容器网卡 -> PC fport -> Wi-Fi 顺序并发探测
with concurrent.futures.ThreadPoolExecutor(max_workers=4) as ex:
    alive = [h for h in ex.map(_ping, ['172.17.11.1', '172.17.0.1', '127.0.0.1', '172.17.1.1']) if h]
if not alive:
    raise RuntimeError('星枢网关不可达（可能被系统冻结）：请点开一下星枢唤醒并确认已开启「后台托管」；禁止 fallback 到容器 apps/screen 或查 /proc/net/route')
BASE = f'http://{alive[0]}:{PORT}'

def call(path, body=None, timeout=30):
    req = urllib.request.Request(BASE + path,
        data=json.dumps(body or {}).encode(), method='POST',
        headers={'Content-Type': 'application/json',
                 'Connection': 'close', 'X-StarPivot-Token': TOKEN})
    try:
        with OP.open(req, timeout=timeout) as r:
            return json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        return json.loads(e.read().decode())
    # URLError/TimeoutError 不捕获，交由 finally 清理现场

def numbered(acts):
    return call('/v1/ui/act', {'acts': acts, 'view': 'numbered'})

def xy(line):
    # 坐标段是唯一形如 "数字,数字" 的字段，避免文本含 '|' 时移位
    for seg in line.split('|'):
        if re.fullmatch(r'\d+,\d+', seg):
            return seg.replace(',', ' ')
    raise ValueError('no coord in: ' + line)

def safe_xy(line):
    try:
        return xy(line)
    except ValueError:
        return ''

def on_msg_list(lines):
    return any('qui_search_bar_tip_view' in l for l in lines)

created_sid = None   # 只有本次真正 open 成功才允许销毁，防止误删他人虚拟屏

try:
    # 0) MAIN 路由安全：活动虚拟屏存在时，省略 displayId 会被自动路由到虚拟屏！
    if not VS:
        st = call('/v1/screen/virtual', {'action': 'status'})
        if not st.get('ok'):
            raise AssertionError('无法确认虚拟屏状态，主屏路由不安全，停止：%s' % st)
        if st.get('active') and st.get('screenId', -1) > 0:
            raise AssertionError(
                '检测到活动虚拟屏 #%s，主屏请求会被路由到该虚拟屏；请先人工确认是否销毁，或改用 VS 模式'
                % st.get('screenId'))

    # 1) 启动 QQ：VS 才建虚拟屏；默认直接主屏启动
    if VS:
        r = call('/v1/screen/virtual',
                 {'action': 'open', 'bundle': 'com.tencent.mqq', 'mode': 'silent'})
        assert r.get('ok'), r
        created_sid = r.get('screenId')
    else:
        r = numbered('a com.tencent.mqq; u 1200')
        assert r.get('ok'), r
    lines = r.get('lines', [])

    # 1b) 布局未就绪导致 lines 为空时，重读一次再判断，避免误判"不在消息列表"
    if not lines:
        lines = call('/v1/ui/dump', {'mode': 'numbered'}).get('lines', [])

    # 2) 确保在消息列表。优先点底部「消息」tab；
    #    若当前在聊天页（存在 #inputBar），Back 是回消息列表，MAIN/VS 都允许；
    #    只有在消息列表页 Back 才会退桌面，那种情况本分支不会进入
    if not on_msg_list(lines):
        tab = [l for l in lines if '#tab_name' in l and '|消息|' in l]
        in_chat = any('#inputBar' in l for l in lines)
        if tab:
            r = numbered(f'tap {xy(tab[0])}; u 400')
            lines = r.get('lines', [])
        elif in_chat or VS:
            # 第一次 Back 常只收起键盘；重读后仍在聊天页再 Back 一次才回列表
            r = numbered('k back; u 350')
            lines = r.get('lines', [])
            if not on_msg_list(lines) and any('#inputBar' in l for l in lines):
                r = numbered('k back; u 400')
                lines = r.get('lines', [])
        else:
            raise AssertionError('不在消息列表，且既无消息 tab 也不在聊天页，停止并汇报')
        assert on_msg_list(lines), r

    # 3) 搜索群（只搜短词「原生鸿蒙开发」）
    r = numbered('i qui_search_bar_tip_view; u 250; clear; u 100; x 原生鸿蒙开发; u 600')

    # 4) 进群：候选回退（可能点到"最近搜索"/分类标题），最多试 2 个不同坐标
    inp, tried = [], set()
    for _ in range(2):
        hits = [l for l in r.get('lines', [])
                if '原生鸿蒙开发' in l and 'TextInput' not in l and '相关' not in l
                and safe_xy(l) and safe_xy(l) not in tried]
        if not hits:
            break
        tried.add(xy(hits[0]))
        r = numbered(f'tap {xy(hits[0])}; u 700')
        inp = [l for l in r.get('lines', []) if '#inputBar' in l]
        if inp:
            break
    assert inp, r

    # 5) 入框并输入，动态取发送按钮（限 Button，避免匹配文本）
    r = numbered(f'tap {xy(inp[0])}; u 200; clear; u 100; x test; u 200')
    iy = int(xy(inp[0]).split()[1])
    send = [l for l in r.get('lines', [])
            if '|发送|' in l and safe_xy(l)
            and abs(int(xy(l).split()[1]) - iy) <= 250]  # 排除键盘区的换行/#SendButton
    assert send, r

    # 6) 发送并立即取最新 test 气泡，记录其 id 供撤回后核对
    r = numbered(f'tap {xy(send[0])}; u 500')
    tests = [l for l in r.get('lines', [])
             if '|test|' in l and '#aio_text_sel_' in l]
    assert tests, r
    newest = max(tests, key=lambda s: int(xy(s).split()[1]))
    target_id = newest.split('#')[-1]

    # 7) 长按 + 撤回；失败则重新定位最新气泡后再试一次（禁止横滑菜单）
    rec = []
    for attempt in (1, 2):
        r = numbered(f'longtap {xy(newest)}; u 300')
        rec = [l for l in r.get('lines', [])
               if '|撤回|' in l and '#popover_item_text' in l]
        if rec:
            break
        nodes = [n for n in (call('/v1/ui/find', {'text': 'test'}).get('nodes') or [])
                 if str(n.get('id', '')).lstrip('#').startswith('aio_text_sel_')]
        if not nodes:
            break
        n = max(nodes, key=lambda n: n.get('y', 0))
        newest = f"0|Text|test|{n['x']},{n['y']}"
        target_id = str(n.get('id', '')).lstrip('#')
    assert rec, '无撤回（超时/禁言/弹窗左裁），停止并汇报'
    r = numbered(f'tap {xy(rec[0])}; u 500')

    # 8) 双重确认：出现撤回提示 + 目标气泡确实消失（防止命中历史撤回文本造成假阳性）
    after = r.get('lines', [])
    assert any('你撤回了一条消息' in l for l in after), r
    if any(target_id in l for l in after):
        # 可能只是刷新延迟，重读一次再下结论，避免把成功误判为失败
        after = call('/v1/ui/dump', {'mode': 'numbered'}).get('lines', [])
    assert not any(target_id in l for l in after), '目标气泡仍在，撤回未生效'
finally:
    # 仅当本次 open 成功、且当前活动屏仍是本次 screenId 时才销毁
    if VS and created_sid is not None:
        try:
            cur = call('/v1/screen/virtual', {'action': 'status'})
            if cur.get('screenId') == created_sid:
                d = call('/v1/screen/virtual', {'action': 'destroy'})
                assert d.get('destroyed') is True, d
        except Exception:
            pass  # 清理失败不掩盖主异常，需人工复核 status
```

- **禁止路径（出现即算浪费，直接跳过）**：`/v1/vs/*`、`/v1/screen/virtual/status`、`/v1/screen/virtual/create`、`/v1/screen/virtual/list`、`/v1/status`、`/v1/app/list`。虚拟屏只有唯一入口 `POST /v1/screen/virtual` + `body.action`。
- **BASE 不许写死 127.0.0.1**：容器内它是容器自身。模板已按 `172.17.11.1`（容器/热点）→ `172.17.0.1`（容器网卡）→ `127.0.0.1`（PC fport）→ `172.17.1.1`（Wi-Fi）0.8s 并发探测；`/v1/ping` 免令牌、**不计入业务调用数**。
- **MAIN 路由安全（fail-closed）**：MAIN 不建屏不销毁，但必须先 `action:"status"` 一次；`status` 本身失败也要停止，不得当作"无虚拟屏"继续——只要存在活动虚拟屏，省略 `displayId` 的写操作就会被路由到虚拟屏而非主屏，此时停止并汇报，不得继续盲点。
- **搜索框 ID 固定 `i qui_search_bar_tip_view`**（`w 搜索` 在群聊里会误命中"搜索"消息文本，返回 500）；搜群词只用 `原生鸿蒙开发`，且输入前先 `clear`，避免残留旧搜索词叠加。
- **发送按钮必须动态查**：匹配 `|发送|`，且与输入框垂直距离 ≤250px；**不要点 `#SendButton`**（主屏实测它位于键盘区，会点到换行而非发送）。入框后先 `clear` 再 `x test`，避免草稿残留。**撤回只认 `#popover_item_text`**（否则误命中历史「你撤回了一条消息」）。
- **撤回确认必须双条件**：出现「你撤回了一条消息」**且**目标 `#aio_text_sel_*` 气泡消失，防止历史撤回文本造成假阳性；若气泡疑似残留，先重读一次再判失败，避免刷新延迟造成假阴性。
- **Back 精确规则**：禁止在消息列表页 `k back`（会退桌面）；仅当确认处于聊天页（存在 `#inputBar`）时，MAIN/VS 都可用 `k back` 回消息列表。**第一次 Back 常只收键盘**，必须重读后仍在聊天页再按第二次，禁止固定连按两次。
- **销毁所有权**：仅当本次 `open` 成功、且 `status.screenId` 仍等于本次 `screenId` 时才 `destroy`；`open` 复用（`reused:true`）的屏默认也会随任务销毁，如需保留请在任务里另行声明。
- **标准耗时目标**：常规路径 ≤ 30s、业务调用 ≤ 10 次、404 = 0（候选回退/重试/重读属异常路径，最坏约 15 次）；VS 模式自动 `destroy` 且主屏 `lastInputTime` 不变；MAIN 模式不创建/销毁虚拟屏。PC 端 VS 路径基准实测 **21.1–23.2s / 7 次 HTTP 调用 / 0 个 404 / 0 主屏触摸事件**（旧 7 步版，无回退）。

### 0.2 通用铁律

1. **短思考、零独白**：每次思考/进度严格控制在 **≤ 2 行短句**；**不要预写长篇计划、不要写英文长段推理、不要复述规则**，直接发工具调用。
2. **默认主屏，仅明确要求才 `open`**：用户没说虚拟屏就直接主屏操作（不建屏）；明确要求虚拟屏才第 1 轮直达 `open` + 复用脚本：常用包名：`QQ=com.tencent.mqq`、`设置=com.huawei.hmos.settings`、`计算器=com.huawei.hmos.calculator`、`微信=com.tencent.wechat`、`浏览器=com.huawei.hmos.browser`。**不要先查 `app/list`、不要先截图、不要每轮重写 `python3 -c "import sys,json,urllib..."`**，首次建一个复用脚本（如 `/tmp/sp.py`）连发多步。
3. **坐标 1:1，严禁缩放或验证分辨率**：虚拟屏默认**自动匹配物理主屏宽高与 `density`**（旧版默认 `720×1280` 会导致按物理 DPI 排版的应用如 HarmonyOS QQ 右侧弹窗左裁，`撤回`/`复制` 落到 `x < 0`；若看到弹窗仅 4 项且最左图标被裁，改传物理屏 `width`/`height`/`density` 重建）。`open.lines` / `ui/dump` / `ui/find` 返回的坐标**已经是目标屏原生像素**，直接传给 `tap`/`longtap`/`swipe`，**严禁乘 `0.5625` 或再发请求「验证屏幕尺寸」**！只有 `screen/capture` 且指定了不同于虚拟屏宽度的 `width` 时，才按 `vs_w / shot_w` 换算。
4. **动态列表必须「查→点/长按」同脚本连发（< 1s）**：群聊/消息流会随时刷出新消息顶走气泡；**严禁 `dump` 一次 → 思考几秒 → 再用旧坐标 `longtap`**（必点到别人消息）。发送 + 查找 + 长按撤回等**限时动作（QQ 撤回窗口 2 分钟）**必须写进同一段 Python 脚本紧接执行。
5. **关小菜单禁用 `k back` + QQ 撤回真因**：长按菜单/浮层点错时点空白区或 `ui/dismiss`，**不要按 `k back`**（会把聊天页/预览页直接退回搜索页，浪费几十秒重进）。若 QQ 长按菜单只显示 4 项（`收藏`/`多选`/`引用`/`截图`）：① 若最左 `收藏` **被截断**，说明虚拟屏太窄（如 `720px`），应按物理主屏 `width`/`height`/`density` 重建（如 `1280×2832, density:3.5`，**不要横滑菜单**）；② 若 8 项完整仍无「撤回」，说明已超 2 分钟或被禁言（「`多选`」模式也**没有批量撤回**），立刻停止汇报。按 `lines` 编号点击用 **`t N`**（不是 `c N`）。
6. **建屏后作用域自动锁定**：后续 `ui/act`、`tap`、`swipe`、`key`、`dump` 不传 `displayId` 均落在该虚拟屏；**虚拟屏活动期间，显式传 `displayId:0` 写操作、`action:"scope","displayId":0`、`action:"launch","displayId":0` 及 `/v1/shell` 未带有效虚拟屏 ID 的 `uitest uiInput`/`aa start` 一律硬拦截返回 `409 mainScreenBusy:true`**。`supportsFocus` 默认 `true`（传 `false` 虽不抢主屏焦点，但全链路禁 `key`/`text`/`clear` 防 `Back` 穿透主屏）。
7. **一条 `acts` 串完确定动作**：例 `i keyCode_16; i keyCode_1; i keyCode_2; i keyCode_12; i keyCode_3; i keyCode_18`（计算器 12+3=15）；减少模型往返（每次思考 3–8s，占总耗时 80%+）。
8. **硬止损（防死循环烧 token）**：同一目标 **> 3 步未实质推进**、连续失败 **2 次**、限时操作已超窗（如发消息已 > 2 分钟菜单无「撤回」），或 `/v1/ping` 超时，**立刻停止并 1 句话汇报卡点与进度**；不要在长对话里反复怀疑坐标或死循环重试。新任务建议开新对话、推理档用低/中档。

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
hosts = ['172.17.11.1', '172.17.0.1', '127.0.0.1', '172.17.1.1']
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
r = call('/v1/ui/act', {'acts': acts})   # 返回字段为 lines（含 #id_global_exp / #id_first_text 显示 579），无需再调 ui/dump
print([l for l in (r.get('lines') or []) if 'global_exp' in l or 'first_text' in l])
print(call('/v1/screen/virtual', {'action': 'destroy'}))
print(call('/v1/screen/virtual', {'action': 'status'}))  # active:false, screenId:-1
```

- **必须先点 AC（`i keyCode_16`）**：后台计算器 Ability 会复用，静默打开时经常残留旧式/旧值；`clear` 是 Ctrl+A+Delete，对计算器表达式框只会逐字退格，不能一次清空。
- **`keyCode` 真机全表（HarmonyOS 计算器）**：`0–9` = `keyCode_0..9`；`10`=`%`、`11`=`.`、`12`=`+`、`13`=`÷`、`14`=`×`、`15`=`-`、`16`=`C/AC`、`17`=`⌫`、`18`=`=`（跨两行大按钮）。运算符 `Button` 的 `text`/`description` 为空，`w +` / `w ×` 必报「未找到控件」。
- 销毁后复核 `status.active === false` 且画中画小窗已消失。

### 虚拟屏作用域：为什么 AI 还会点到主屏

- `open` 成功后作用域自动锁定：网关把 `displayId` 记在进程内存 + 应用级 `active-vs-scope.json`。**虚拟屏活动期间，所有写操作（`tap`/`swipe`/`key`/`text`/`ui/act`/`ui/wait`/`ui/dismiss`/`ui/record`/`app/start`/`app/startwait`/`app/stop`）及 `action:"scope","displayId":0` 只要显式传 `displayId:0`，一律返回 `409 mainScreenBusy:true` 硬拦截**；要操作物理主屏必须先 `destroy` 虚拟屏。
- 判断锁没锁住看回执：`targetScope` 必须是 `virtual_auto_scope`（或显式时 `virtual_explicit`）；`status` 里看 `scopeLocked:true` 且 `scopeDisplayId > 0`。
- 一旦回执 `targetScope:"main"` 就是作用域失效：**立即重新 `open`，禁止在主屏继续点**。新版网关在作用域屏瞬时不可见时会 150ms 重试，确认不了就回 `404 displayId 不存在或已被销毁`，绝不静默落主屏。
- 常见踩坑：① `destroy` 之后再操作（作用域已解锁）；② 只调 `app/start` 没先 `open`（普通启动不建屏）；③ 误传 `displayId:0`（写操作现已硬拦 `409 mainScreenBusy:true`，勿重试）；④ 网关从主界面进程切到 `:worker` 时旧版会丢作用域（新版靠 `active-vs-scope.json` + 存活校验续上）。

## 2. 网关地址与鉴权

| 场景 | 首选地址 | 说明 |
|---|---|---|
| 个人热点 / 容器桥（`anco-wlan1`） | `http://172.17.11.1:18790` | 实测最稳 |
| 容器虚拟网卡（`ancormnet0`） | `http://172.17.0.1:18790` | 容器备选（非蜂窝） |
| Wi-Fi 局域网 | `http://172.17.1.1:18790` | 备选 |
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

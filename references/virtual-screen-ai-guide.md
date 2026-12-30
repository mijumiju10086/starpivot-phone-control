# 虚拟屏（Virtual Screen）AI 完整使用教程（星枢 1.2.7.38+）

> **目标**：让 AI 在手机上开一个**独立的虚拟屏幕**（默认 `720×1280`），把应用启动到这块屏里，并在**不干扰用户主屏**的前提下完成点击、滑动、输入、截图、读 UI 树；如果开启「自动小窗旁观」，用户屏幕上会悬浮一个画中画小窗，切去聊天、看视频都能实时看 AI 在虚拟屏里干活。
>
> **前置条件**：安装的星枢包已签入受限 ACL 权限 `ohos.permission.ACCESS_VIRTUAL_SCREEN`（`entry` 和 `entry_worker` 模块均需声明）。若建屏返回 `409` 提示锁屏/息屏，请先点亮并解锁屏幕（这不是缺 ACL）；解锁态仍返回 `403 / err 201` 才是缺少 ACL 签名包。

---

## 一、先选对你所在的「接入地址」（三种环境）

虚拟屏本身**不需要电脑**——星枢在手机后台直连本机 `hdcd`（`channel = "local"`，`uid=2000` shell 权限）完成建屏、启动与操控。AI 只要能通过网络（本机回环、内部网桥或热点）连上星枢网关即可。

| AI 运行环境 | 推荐 REST 地址 | 推荐 MCP 地址 | 注意事项 |
|---|---|---|---|
| **鸿蒙本机原生 AI**（与星枢同在鸿蒙系统侧，如原生 Agent / 鸿蒙版 DSH） | `http://127.0.0.1:18790` | `http://127.0.0.1:18790/mcp` | **纯本机自联**，无需开「局域网访问」，不依赖电脑和热点。 |
| **DSH-Go / 卓易通安卓容器内的 AI** | `http://172.17.0.1:18790` 或 `http://172.17.11.1:18790` | `http://172.17.0.1:18790/mcp` 或 `http://172.17.11.1:18790/mcp` | 1. 容器里 `127.0.0.1` 是容器自己，**绝不能填 `127.0.0.1` 或 `192.168.43.1`**！必须填手机内核桥接 IP `172.17.0.1`（首选探测）或 `172.17.11.1`。<br>2. 需在星枢「中枢」页开启 **「局域网访问」**（使网关监听 `0.0.0.0`）。<br>3. **必须禁用 HTTP 代理**（`urllib.request.ProxyHandler({})`），否则内网请求会被容器的 `HTTP_PROXY` 转去代理端口报 502。 |
| **电脑上的 AI（走手机热点）** | `http://192.168.43.1:18790` | `http://192.168.43.1:18790/mcp` | 需开启「局域网访问」，电脑连的是手机热点。若电脑设了全局 HTTP 代理，请对 `192.168.43.1` 绕过代理。 |
| **电脑上的 AI（走 HDC 隧道，最稳）** | `http://127.0.0.1:18790` | `http://127.0.0.1:18790/mcp` | 无需开「局域网访问」。首次先 `hdc tconn 192.168.43.1:5555`（或插 USB），再执行 `hdc fport tcp:18790 tcp:18790`。 |

> **鉴权与开关规则**：
> - 除 `/v1/ping` 和 `/v1/capabilities` 外，所有请求（含 `/mcp`）必须带请求头 `X-StarPivot-Token: <32位令牌>`（也支持 `Authorization: Bearer <令牌>`）。
> - 开了「局域网访问」后，无 token 或 token 错误的请求一律返回 **HTTP 401**。
> - 「局域网访问」改动监听地址（`127.0.0.1` ↔ `0.0.0.0`）后，**需重启星枢后台会话（或重启网关）生效**。

### MCP 配置模板（直接可用）

```json
{
  "mcpServers": {
    "starpivot": {
      "httpUrl": "http://127.0.0.1:18790/mcp",
      "headers": {
        "X-StarPivot-Token": "<星枢「中枢」页的32位令牌>"
      },
      "timeout": 180000,
      "trust": true
    }
  }
}
```

- **工具档位**：`star_screen_virtual` 在 MCP `full` 档（默认）和 `core` 精简档中**均已内置**，无需手动指定 `profile` 或额外请求头。
- **MCP 超时**：客户端 `timeout` 建议设为 `180000`（ms），覆盖虚拟屏建屏与冷启动最坏耗时。

---

## 二、先搞懂两种模式（`mode`）

调用 HTTP `POST /v1/screen/virtual` 或 MCP `star_screen_virtual` 时可传 `mode` 参数（API/MCP 默认均为 `auto_pip`，App 界面卡片中的默认模式仅用于主界面手动点「创建并启动」）：

| `mode` | 效果 | 适合什么时候用 |
|---|---|---|
| **`auto_pip`**（默认） | 自动弹出**画中画小窗**让用户实时看 AI 干活。若已有小窗且未要求重建，**直接复用同一块屏幕和小窗**（`reused:true`），AI 的点击滑动立刻出现在用户眼前的浮窗里。切到其他 App 小窗依然悬浮在屏幕角落。 | 用户想盯着 AI 操作、演示、教学 |
| **`silent`** | **后台静默运行**：不弹小窗、不把星枢主界面拉到前台，绝不打扰用户正在使用的 App。AI 通过返回的 `lines` 编号列表判断屏幕内容并操作。 | 用户正在聊天、看视频、工作或睡觉 |

---

## 三、AI 标准调用闭环（三步搞定，照抄即可）

**核心原则：不要分很多小步自己摸索，优先用一步直达 `open`。**

### 第 1 步：一步建屏 + 启动应用（返回编号列表）

调用 HTTP `POST /v1/screen/virtual` 或 MCP 工具 `star_screen_virtual`，参数相同：

```json
{
  "action": "open",
  "bundle": "com.huawei.hmos.settings",
  "mode": "auto_pip"
}
```

返回示例（关键字段）：
- `ok: true`
- `displayId: 1065`（这块虚拟屏的真实屏幕 ID，**作用域会自动锁定到它，后续操作无需再传 `displayId`**；虚拟屏活动期间，显式传 `displayId: 0` 的写操作一律硬拦返回 `409 mainScreenBusy:true`）
- `reused: false`（`true` 表示复用了现有小窗）
- `pipVisible: true/false`（严格核验当前进程 `boundScreenId === currentScreenId` **且** 系统窗口树里存在可见 `pip_window`，不再把残留的旧屏小窗误判为可见）
- `stalePipDetected: true`（仅当检测到另一进程遗留的旧画中画小窗悬浮在屏幕上时返回，附 `pipWarning`；新版星枢主界面会在 `:worker` 建新屏/销毁时自动关掉旧小窗）
- `seq: 3`、`lines: ["1|Text|设置|84,133", "2|NavRouter||360,735|click", ...]`（**已经是编号 UI 列表，并已在服务端刷新好编号表！**）
- `note`：中文提示当前小窗与作用域状态。

> `lines` 每行格式：`编号|控件类型|文字|中心X,中心Y[|click]`。你不需要再发一次 `ui/dump` 就能直接点编号！

### 第 2 步：在虚拟屏上执行操作（作用域已自动锁定，无需传 `displayId`）

**方式 A：REST `POST /v1/ui/act`（MCP 为 `star_ui_act`，强烈推荐，支持一步点编号和多步 `acts`）**

```json
{
  "acts": "c 4; u 400"
}
```

- `acts: "c 4"`（或 `"steps": "tap 4"`）会直接点击第 1 步返回的编号 `4` 对应的位置（编号表有效期 **60 秒**，动作后自动失效并在报错里说明具体原因：已过 Ns / 越界 / 跨屏 / 上一步已执行动作；每次 `acts` 回执默认直接带回最新 `lines` 编号表！）。
- 多步确定操作直接串成一条：`"acts": "w 搜索; u 400; x 蓝牙耳机; k enter"`（无需再手动传 `displayId`）。
- 只想要动作快、不需要每次读屏时加 `"verify": false` 或 `"view": "none"`。

**方式 B：单步精确操作（不传 `displayId` 默认落当前锁定虚拟屏；活动期间显式 `displayId: 0` 的写操作一律 `409` 硬拦）**

| 操作 | HTTP 路径（MCP 工具名去掉 `/v1/` 换成 `star_`） | 请求体示例 |
|---|---|---|
| 点击 | `/v1/screen/tap` (`star_screen_tap`) | `{"x": 360, "y": 640}` |
| 滑动 | `/v1/screen/swipe` (`star_screen_swipe`) | `{"x1": 360, "y1": 950, "x2": 360, "y2": 350}`（默认时长 200ms 已调优） |
| 按键 | `/v1/screen/key` (`star_screen_key`) | `{"key": "Back"}`（虚拟屏允许 `Back=2`/`Enter=2054`/`Delete=2055`；**严禁 `Home=1`/`Power=18`/`Sleep=2600`，一律返回 `400`**） |
| 输入文字 | `/v1/screen/text` (`star_screen_text`) | `{"text": "hello"}`（先点输入框获得焦点再输入） |
| 等文字出现 | `/v1/ui/wait` (`star_ui_wait`) | `{"anyText": ["WLAN", "蓝牙"], "timeout": 8000}` |
| 刷新编号表 | `/v1/ui/dump` (`star_ui_dump`) | `{"mode": "numbered"}`（返回新的 `seq` 与 `lines`；读主屏显式传 `{"displayId": 0, "mode": "numbered"}`） |
| 截虚拟屏图 | `/v1/screen/capture` (`star_screen_capture`) | `{"width": 480}`（返回 base64 JPEG；游戏/ArkWeb 自绘页优先截图看） |

### 第 3 步：任务完成后销毁虚拟屏和小窗

调用 `POST /v1/screen/virtual` 或 MCP `star_screen_virtual`：

```json
{"action": "destroy"}
```

销毁会自动关闭虚拟屏与画中画小窗（返回 `active: false`；`pipStopped: true/false` 会如实复核系统 WMS 是否还有残留 `pip_window`，若检测到跨进程残留旧小窗则返回 `pipStopped: false` + `stalePipDetected: true`）。**不要长期占着虚拟屏不管。**

---

## 四、完整可运行 Python 客户端模板（三端通用）

```python
import json
import urllib.request

# 1. 按你的环境修改 BASE（三选一）：
# 鸿蒙原生本机：
BASE = "http://127.0.0.1:18790"
# DSH-Go / 卓易通安卓容器（禁用代理）：
# BASE = "http://172.17.11.1:18790"
# 电脑热点直连（开启局域网访问）：
# BASE = "http://192.168.43.1:18790"

TOKEN = "<填写你的32位令牌>"
# 禁用系统代理，防止本机/内网请求被 HTTP_PROXY 劫持
OPENER = urllib.request.build_opener(urllib.request.ProxyHandler({}))


def call(path, body=None, timeout=60):
    data = json.dumps(body or {}).encode("utf-8")
    headers = {
        "Content-Type": "application/json",
        "Connection": "close",
        "X-StarPivot-Token": TOKEN,
    }
    req = urllib.request.Request(BASE + path, data=data, headers=headers, method="POST")
    with OPENER.open(req, timeout=timeout) as resp:
        return json.loads(resp.read().decode("utf-8"))


def run_virtual_task():
    # 1) 一步建屏并启动设置（自动小窗旁观）
    r = call("/v1/screen/virtual", {
        "action": "open",
        "bundle": "com.huawei.hmos.settings",
        "mode": "auto_pip",
    })
    if not r.get("ok"):
        raise RuntimeError("open failed: " + str(r))

    did = r["displayId"]
    print("虚拟屏 displayId =", did, "编号行数 =", len(r.get("lines", [])))
    print("前几行控件:", (r.get("lines") or [])[:5])

    try:
        # 2) 在虚拟屏上滑动（不影响主屏！）
        sw = call("/v1/screen/swipe", {
            "x1": 360, "y1": 950, "x2": 360, "y2": 350, "displayId": did,
        })
        print("滑动结果:", sw.get("ok"))

        # 3) 需要最新编号表时重新 dump（mode='numbered' 会自动刷新编号表）
        d = call("/v1/ui/dump", {"mode": "numbered", "displayId": did})
        print("最新编号表 seq=", d.get("seq"), "前3行=", (d.get("lines") or [])[:3])

        # 4) 按编号点击（例如点第 1 个编号，仅作演示请换成你确认要点的编号）
        # call("/v1/ui/act", {"steps": "tap 1", "displayId": did})
    finally:
        # 5) 务必销毁收尾
        call("/v1/screen/virtual", {"action": "destroy"})


if __name__ == "__main__":
    run_virtual_task()
```

### DSH-Go 容器内自动探测网关写法（防止换网桥 IP）

```python
import json, urllib.request

TOKEN = "<填写你的32位令牌>"
OPENER = urllib.request.build_opener(urllib.request.ProxyHandler({}))
H = {"Content-Type": "application/json", "Connection": "close", "X-StarPivot-Token": TOKEN}

def find_base():
    for b in ("http://172.17.0.1:18790", "http://172.17.11.1:18790"):
        try:
            req = urllib.request.Request(b + "/v1/ping", data=b"{}", headers=H, method="POST")
            with OPENER.open(req, timeout=5) as r:
                if json.loads(r.read().decode("utf-8")).get("ok"):
                    return b
        except Exception:
            pass
    raise RuntimeError("容器连不上星枢：请检查星枢后台是否在运行、是否已开启「局域网访问」")

BASE = find_base()
```

---

## 五、`/v1/screen/virtual` 所有 action 参数速查

| `action` | 必填/常用参数 | 说明 |
|---|---|---|
| **`open`** | `bundle`（必填）、`mode`、`replace`、`width/height/density`、`waitMs`、`ability`、`displayId` | **AI 首选**。一步完成建屏（或复用）+ 定向启动 App + 等节点就绪（早返回）+ 返回 `lines` 编号表和 `note`。包名不存在或不存在的 `displayId` 会立即返回 `404` 友好错误。 |
| `create` | `width`(默认720)、`height`(默认1280)、`density`(默认2.0)、`unique`、`replace`、`mode` | 只创建虚拟屏。若 `auto_pip` 模式下已有活动虚拟屏且 `replace` 不为 `true`，会直接复用；显式 `replace:true` 则先停旧小窗再重建。 |
| `launch` | `bundle`（必填）、`displayId`（不传则用当前活动虚拟屏）、`ability`、`mode` | 把指定应用定向启动到已存在的虚拟屏（不会自动弹新屏；`mode` 为 `auto_pip` 时会确保小窗开着）。 |
| `status` / `list` | 无 | 查询当前虚拟屏状态（`screenId`、`active`、`displays` 全部屏幕列表）。若本进程未持有虚拟屏但系统里有星枢自建的虚拟屏，会自动对齐识别。 |
| `destroy` | 无 | 销毁虚拟屏并彻底关闭画中画小窗。 |
| `surface` / `restore_surface` / `frame` | `surfaceId` / 无 | 高级调试接口（手动切换 Surface / 读无头接收器缓存帧）。AI 截图请直接用 `/v1/screen/capture` + `displayId`。 |

**`replace` 复用语义一句话**：
- 不传 `replace` 且 `mode="auto_pip"` 且未指定 `width/height/density` → **复用当前屏与小窗**（画面不闪断）。
- 传 `replace: true` 或自定义了 `width/height/density` → **先关旧小窗、重建新屏**，返回 `reused: false`。

---

## 六、AI 最容易踩的 8 个坑（必读铁律）

1. **千万别瞎猜 `displayId`（如 999）**：`displayId` 不是固定的 `1000`，每次建屏系统会分配递增 ID（如 `1060`、`1064`）。**只用 `open`/`create` 返回的 `screenId`/`displayId` 或 `status` 查到的值**。传了不存在的 ID 会立即返回 `404`（这不是让你换数字重试，而是让你**省略 `displayId`** 或先 `create`）。
2. **不要在 `open` / `create` 里把 `displayId` 传 `0`**：`displayId=0` 是用户正在用的物理主屏！`open` 会拒绝（`400`）。虚拟屏接口里想让星枢自动分配就**省略 `displayId` 参数**。
3. **刚 `create` 出来一片白是正常的**：鸿蒙虚拟屏**没有自带壁纸和桌面**，刚建出来底色是纯白。所以不要只调 `create` 就期望里面有界面——请直接调 **`open` 带上 `bundle`**，或建屏后马上调 `launch` 启动应用。
4. **作用域锁定与主屏硬隔离**：`open`/`create`/`launch` 后作用域会自动锁到该虚拟屏，后续 `tap`/`swipe`/`key`/`text`/`ui/dump`/`ui/act`/`screen/capture` **不传 `displayId` 默认都落在这块虚拟屏**；虚拟屏活动期间，显式传 `"displayId": 0` 的所有写操作及 `action:"scope","displayId":0` **一律返回 `409 mainScreenBusy:true` 硬拦**（要操作物理主屏请先 `destroy`；只读 `capture`/`ui/find` 仍可显式读主屏）。编号表按屏幕隔离（`nodeTableDisplayId`），60 秒有效、动作后自动作废（每次 `acts` 会回传新 `lines`）。
5. **不要在 `open` 之后马上狂调 `ui/dump`**：`open` 已经在服务端轮询等目标 App 渲染出控件并直接返回了 `lines`。直接用它的 `lines` 或后续 `ui/act` 回执里的 `lines`，能省一半时间。空白虚拟屏上 `ui/dump` 约 `2.5s` 快速失败并提示先启动 App（物理主屏 `displayId: 0` 保留 `15s` 超时）。
6. **截图不要用 `action:"frame"`**：无头 `ImageReceiver` 返回的是原始像素流而非压缩图，AI 看图请用 `/v1/screen/capture`（参数 `{"width":480}`）拿标准 JPEG base64。`ImageReceiver` 缓存帧对 `format` 的标注可能与实际字节格式不符，不要直接拿它喂视觉模型。
7. **键码鸿蒙 ≠ Android，且虚拟屏禁用全局键**：Back 是 `2`（不是 4），Enter 是 `2054`，退格是 `2055`；**Home(`1`)/Power(`18`)/Sleep(`2600`) 及包含它们的任意组合键在虚拟屏上全部硬拦截返回 `400`**（`blockedKey`、`lastKeyCommand:""`、`done:[]`），回首页请用 `open` 或 `acts:"app 包名"`。
8. **干完活一定 `destroy`**：销毁会同时关闭虚拟屏和画中画小窗，释放系统显示资源，不给你屏幕留下残留小窗。

---

## 七、常见报错速查表

> **全量错误码速查表（含 MCP `-32xxx`、BMS `9568xxx`、PiP `1300013/1300034`、AMS `2097177/10104001`、uitest CLI 文本报错等全部收录）见同目录 [`error-codes.md`](./error-codes.md)。**
> 网关已在所有失败响应里自动追加 `hint` 字段，AI 遇到报错先读 `hint` 即可直接执行修复动作。



| 返回 | 含义 | AI 应该怎么处理 |
|---|---|---|
| HTTP `401` `unauthorized` | 没带 token 或 token 不对 | 检查 `X-StarPivot-Token` 头是否与星枢「中枢」页显示的令牌一致（32位十六进制），不要反复重试同一个错 token。 |
| HTTP `409` `处于锁屏` / `处于息屏`（底层 `err 201`） | 设备锁屏或息屏时系统拒绝建屏（**不是缺 ACL**） | 提示用户点亮并解锁屏幕后重试，勿换签名包。 |
| HTTP `403` `code: 403` 提到 `ACCESS_VIRTUAL_SCREEN` / `err 201` | 解锁态下仍报 `201`，当前安装包缺 `ACCESS_VIRTUAL_SCREEN` ACL 签名权限 | 告知用户需要安装带 ACL 权限的签名包；重试无效。 |
| HTTP `400` `虚拟屏禁止全局按键` | 在虚拟屏发了 `Home`/`Power`/`Sleep`（含 `1`/`3`/`18`/`2600` 及 `"1 0"`/`"0 18"` 等组合） | 整批已拦截（`done:[]`、`lastKeyCommand:""`）；回首页改用 `open` 或 `acts:"app 包名"`。 |
| HTTP `404` 「未找到已安装应用包名 ...」 | `bundle` 拼写错误（如多打几个字符） | 先用 `/v1/app/list {"namesOnly":true,"filter":"关键词"}` 查正确包名（设置=`com.huawei.hmos.settings`，计算器=`com.huawei.hmos.calculator`），再重调 `open`。 |
| HTTP `404` 「指定的 displayId 不存在」 | 传了不存在或已销毁的 `displayId` | **去掉 `displayId` 参数**，用 `action:"open"` + `bundle` 重新让星枢建屏/复用。 |
| HTTP `404` 「当前没有活动虚拟屏且未指定 displayId」 | 调了 `launch` 但还没建屏 | 改用 `action:"open"`（它自带建屏能力）或先调 `create`。 |
| HTTP `503` 「gateway busy」 / `查询应用信息失败` | 网关串行队列满或底层 hdc 会话瞬时繁忙 | 等 1–2 秒**串行**重试一次（不要并发重发），通常立即恢复。 |
---

## 八、【重要更新】作用域锁定（Sticky Scope）、acts 语法与默认小窗（1.2.7.38 加固版）

### 1. 默认开画中画小窗（`auto_pip`）
- **AI 通过 API 或 MCP 调用虚拟屏（`open` / `create` / `launch`）时，不传 `mode` 默认一律为 `auto_pip`（自动弹小窗）**，不再受 App 里之前是否切过 `silent` 的影响。
- 当星枢宿主窗口当前在后台、没有可见 `mainWindow` 时，系统后台限制会拒绝（`1300013`），网关**诚实降级返回 `pipVisible:false` + `pipWarning`**（虚拟屏仍在后台正常运行，不劫持主屏），切到「星枢后台」窗口后将自动补弹小窗（若创建时传 `mode:"silent"` 则切前台也保持静默不弹）。
- 只有你**显式传 `mode: "silent"`** 时才不弹小窗。

### 2. 作用域锁定：再也不用担心「AI 把主屏当成虚拟屏」！
- 调用 `action: "open"`（或 `create` / `launch`）成功后，网关**自动进入「虚拟屏作用域」**（返回 `targetScope: "virtual_auto_scope"`）。
- 此后你调用以下所有接口时，**如果不传 `displayId`，系统会自动落在当前锁定的这块虚拟屏上**，绝不会点错你的物理主屏：
  - `/v1/ui/act`（含 `steps`、`acts`、`flow`）
  - `/v1/ui/dump`、`/v1/ui/find`、`/v1/ui/wait`、`/v1/ui/dismiss`
  - `/v1/screen/tap`、`/v1/screen/swipe`、`/v1/screen/key`、`/v1/screen/text`、`/v1/screen/capture`
  - `/v1/app/start`、`/v1/app/startwait`
- **想操作物理主屏**：必须**先调用 `{"action":"destroy"}` 销毁虚拟屏**。
  - **硬隔离保护（2026-12-30 真机实测）**：活动虚拟屏存在时，所有写操作（`tap`/`swipe`/`text`/`key`/`ui/act`/`ui/wait`/`ui/dismiss`/`ui/record`/`app/start`/`app/startwait`/`app/stop`）、`action:"scope","displayId":0` 以及 `POST /v1/ui/dump {"displayId":0}` 只要显式传 `displayId:0`，一律返回 **409 `mainScreenBusy:true`** 硬拦；只有只读端点 `screen/capture` 与 `ui/find` 仍允许显式传 `displayId:0` 探测主屏。
- **观察接口作用域回执**：`1.2.7.38+` 起 `/v1/screen/capture` 与 `/v1/ui/find` 的成功回执同样统一返回 `targetScope` 与 `displayId`，方便 AI 核验截图/查找命中哪块屏。
- **常见误传已快速拦截（HTTP 400）**：
  - 把 `acts`/`steps` 误传给 `/v1/screen/virtual`（无 `action`）→ 返回 400 并提示改调 `POST /v1/ui/act`（不再静默回 `200 status`）。
  - `open` 误传 `app` 字段（如 `{"action":"open","app":"calculator"}`）→ 返回 400 并提示改用 `bundle` 传完整包名。
- **退出虚拟屏作用域**：调 `{"action":"destroy"}` 销毁虚拟屏后自动切回主屏作用域。
- **查看当前锁定在哪块屏**：`POST /v1/screen/virtual` 传 `{"action":"scope"}` → 返回 `{"scopeDisplayId":1078,"lockedToVirtual":true}`。
- **计算器实测提示（真机算出 `579`）**：后台计算器可能复用旧表达式，算前务必先点 AC（`keyCode_16`），再按数字/运算符：`tapid keyCode_16; tapid keyCode_16; tapid keyCode_1; tapid keyCode_2; tapid keyCode_3; tapid keyCode_12; tapid keyCode_4; tapid keyCode_5; tapid keyCode_6; tapid keyCode_18; u 400`（其中 `keyCode_12` 为 `+`，`keyCode_18` 为 `=`）。

### 3. `acts` 超短动作串：作用域一致 + 副作用完全可见

**语法（推荐直接混用简写或标准 RIL）**：
- 点坐标：`«click!360,500»` 或简写 `c 360,500`
- **点编号（单参数即点编号）**：`«click!5»` 或 `c 5` / `t 5` 都会点**编号 5**（坐标请给两个参数 `c 360,500`）
- 点文字 / 点 id：`w 发送`（或 `w 搜索 WLAN` 整段自由文本不截断）、`tapid searchBtn`
- 输入文字 / 输入并回车：`x 你好`（或 `«type!"你好"»`）、`textenter 你好`
- 按键：`k back` / `k enter` / `k del`（虚拟屏 `k back` 已改为数字 4 槽 `keyEvent 2 0 0 <did>` 注入并自动回收焦点，绝不串到主屏；**`k home` / `k power` / `k sleep` 在虚拟屏上已全链路硬拦截返回 `400`**，回首页请用 `open` 或 `app <包名>`）
- 滑动 / 等待 / 等文字 / 启动应用 / 清空输入框：
  - `s 360,950,360,350`（默认 200ms 速度已调优）
  - `u 300`（等 300ms）
  - `wt 登录成功 5000`（等文本 5s）
  - `app com.huawei.hmos.settings`（在虚拟屏作用域下**定向把该 App 拉进这块虚拟屏**，自动检测并恢复主屏原前台应用，绝不抢主屏！）
  - `clear`（清空虚拟屏当前输入框，内部使用 4 槽 `keyEvent 2072 2017 0 <did>` 与 `2055 0 0 <did>`，**不会清空主屏输入框**）
- 混合写法也支持：`«c 100,200»; w 确定`（`«...»` 块与 `;` 分隔的简写可以混写）。

**`acts` 回执里的「副作用可见」字段（默认返回 `lines` 编号表！）**：
- `targetScope`：`virtual_auto_scope`（自动作用域落虚拟屏）/ `virtual_explicit`（显式指定虚拟屏）/ `main`（操作的是主屏）。
- `displayId`：本次操作实际作用的屏幕 ID（AI 先看这个字段确认自己点对了屏！）。
- `changed: true/false`：这次动作**到底有没有让当前屏幕的 UI 发生变化**（没变化说明没点中、输入无效或被拦截，别再傻乎乎地重复点同一个坐标！）。
- `mainScreenChanged: true/false`：当本次操作目标是虚拟屏时，额外检查主屏前台主应用窗口是否意外发生了切换；若为 `true` 还会附带 `mainWarning` 提醒。
- `scopeNote`：中文一句话说明当前作用域状态，指引下一步怎么操作。
- `lines`（默认 `view="numbered"`，无需额外传 `view` 参数）：直接返回动作后最新的编号列表，可接着 `c N` 点下一步，无需再手动 `dump`。

### 4. 底层 `keyEvent` 串屏铁律（真机实测双重陷阱，已在网关内部彻底修复）

鸿蒙 `uitest uiInput keyEvent` 实测存在**两个独立的串屏陷阱**：
- **陷阱 A（参数槽歧义）**：纯数字键码若拼成两参数 `keyEvent 2054 <did>`，系统把 `<did>` 当第 2 个组合修饰键，在主屏执行组合键并返回 `No Error`；
- **陷阱 B（字符串 `Back` 走全局导航焦点通道，本次 DSH-Go 事故根因）**：`uitest uiInput keyEvent Back <did>` 虽然 CLI 文档写了支持 `displayId`，**但字符串 `Back` 实际派发给了「当前持有输入焦点的窗口」**！开了 `auto_pip` 小窗后焦点在小窗（PiP）上，AI 没先点虚拟屏就直接发 `k back`，返回键会把星枢宿主窗口关掉、把主屏应用顶退后台（出现 `changed:false, mainScreenChanged:true`）。另外 **`Home` 键无论是字符串还是数字 4 槽都是全局键**，按下去一律把物理主屏切回桌面。

**网关现已内置四重防护（AI 无需手动处理）**：
1. **禁用字符串 `Back`**：所有虚拟屏 `Back`/`k back`/`key 2` 统一改用数字 4 槽 **`uitest uiInput keyEvent 2 0 0 <did>`**（真机压测主屏零串屏）；
2. **按键前自动回收焦点**：凡 `ui/act` 含 `key`/`clear`/`text`，网关自动检查焦点窗口是否在目标 `displayId` 上；若被 PiP 小窗抢走，先向目标屏顶部状态栏空白处 `(width/2, 35)` 做一次无害点击把焦点切回虚拟屏（回执字段 `focusPrep` 可见）再发键；
3. **虚拟屏硬拦截全局 `Home`/`Power`/`Sleep`**：虚拟屏上发 `Home`/`Power`/`Sleep`（含 `1`/`3`/`18`/`2600`、前导零、`key home` 及 `"1 0"`/`"0 18"`/`"Power 0"` 等多键组合）一律整批预扫描并返回 **`400`** 拒绝执行（`done:[]`、`lastKeyCommand:""`、带 `blockedKey` 与 `hint`，零副作用；回首页请用 `open` 或 `acts:"app 包名"`）；
4. **空虚拟屏硬拦截（`409`）与主屏自动恢复**：若上一个 App 已被返回键退出、虚拟屏变空白画布，后续 `ui/act` 一律返回 **`409` + `virtualScreenEmpty:true` + `mainScreenChanged:false` + `hint`** 拒绝执行（杜绝对着空屏继续按返回键伤到主屏）；若任何动作意外导致主屏原前台应用被切走，网关会自动执行 `restoreBundleToMain` 切回原应用并在回执附 `autoRestoredMainApp`。

**AI 看到的透明回执字段**：
- `requestedDisplayId`：调用方显式传入的 `displayId`（未传则为 `-1`）；
- `effectiveDisplayId`：本次实际生效并下发命令的屏幕 ID（`targetScope` 同款目标屏）；
- `lastKeyCommand`：实际拼发给 `uitest` 的完整按键命令（例如 `uitest uiInput keyEvent 2 0 0 1106`），一眼验证没有走全局通道；
- `pipVisible`（`star_screen_virtual` `open`/`create`/`launch` 返回）：真实检查系统窗口管理器里小窗是否挂载可见（不再只看 `note` 文案）；显式 `mode:"silent"` 还会自动关闭残留旧小窗。

## 九、AI 最简「无脑安全」调用口诀

> **第一步**：`star_screen_virtual` 传 `{"action":"open","bundle":"目标包名"}`（默认自动开小窗！）。
> **第二步**：直接 `star_ui_act` 传 `{"acts":"w WLAN; u 500"}` —— **不用传 `mode`，也不用传 `displayId`**！作用域自动锁在虚拟屏，默认小窗开着，回执直接给你 `changed` 和新的编号列表 `lines`。
> **第三步**：干完了调 `star_screen_virtual` 传 `{"action":"destroy"}` 关小窗释放屏幕，作用域自动回主屏。

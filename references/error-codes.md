# 星枢（StarPivot）错误码完整速查表（AI 排障专用 · 真机实测收录）

> 本表覆盖 5 层错误码：**HTTP 状态码**、**MCP JSON-RPC `-32xxx` 错误码**、**星枢 body `code` 与功能错误文本**、**鸿蒙系统底层业务码（虚拟屏 / 画中画 / AMS / BMS 安装卸载）**、**uitest / shell CLI 报错文本**。
>
> **三条判断原则（先看这里，少走 80% 弯路）**：
> 1. **HTTP 200 不代表业务成功**：普通 `/v1/shell`、`/v1/file/remove` 等底层 shell 命令如果输出不含明显的 `error: failed to` / `Error Code:` 字样，可能仍返回 `code:0`（因为 shell 本身跑通了），务必检查 `out` 文本里有没有 `Permission denied`、`No such file` 等。针对 `aa start` / `bm` / `uitest` 返回的假 `code:0`（如 `error: failed to start ability`、`code:9568xx`、`Invalid display id.`），**网关已在 `execJson` 层统一识别并改判为 `ok:false` + HTTP 404/400**，无需再担心这类假成功。
> 2. **失败先看 `hint` 字段**：星枢网关已在 `reply()` 出口统一为包含已知错误码/关键字的失败响应自动附加 `hint`（中文可执行修复建议）。拿到错误先读 `hint`！
> 3. **不要并发重试或暴力换数字**：星枢底层 hdcd 通道是单通道串行设计（`deviceQueue`），并发请求会互相挤超时；参数类错误（400/404）换数字重猜没有意义，按提示改参数。

---

## 一、HTTP 状态码层（网关外壳返回）

| HTTP | 典型场景 | body 特征 | AI 应该怎么处理 |
|---|---|---|---|
| `200` | 正常返回；或底层命令执行了但业务未成功（如 `/v1/app/start` shell 失败走 `execJson` 非 100–599 退出码时） | 看 `ok`、`code`、`out` | 先判 `ok === true`，再对 `out` 文本做二次确认（搜 `error:` / `failed`） |
| `400` | 参数缺失/类型错/格式非法；`body` 不是 JSON 对象；`displayId` 不是非负整数；`displayId=0` 传给 `open`；`acts`/`flow`/`steps` 同时传或 `acts` 语法错误/步数超 200；`mode` 不是 `auto_pip`/`silent`；`/v1/net/http` 参数或目标非法 | `{"ok":false,"code":400,"error":"..."}` | **直接按 `error` 提示修正参数，不要原样重发**。常见具体文案见下文「三、3.1 参数 400」 |
| `401` | 没带 `X-StarPivot-Token` 或令牌错误（`UNAUTH_BODY`） | `{"ok":false,"code":401,"error":"unauthorized..."}` | 核对请求头名拼写（或 `Authorization: Bearer`），回星枢「中枢」页核对 32 位令牌；**不要反复重试同一个错 token** |
| `403` | ① 调用管控拦截（能力组关闭、轻量/详细档拦截、App 独立授权不覆盖该路径）；② `/v1/shell` 未开启时调用 shell；③ 虚拟屏缺少 `ACCESS_VIRTUAL_SCREEN` 权限（系统 `err 201` 映射为 `403`）；④ `/v1/net/http` 命中内网拦截 `blocked-host` | `{"ok":false,"code":403,...}` 或 `stage:"guard"` | 看 `stage` 与错误文案区分：是权限 ACL 问题（换带 ACL 的包）、还是用户管控设置（让用户在「中枢」放开对应组）、还是别用 `/v1/net/http` 调内网 |
| `404` | ① 路由不存在（`unknown endpoint`）；② 包名未安装/无入口 Ability；③ 传入的虚拟屏 `displayId` 不存在；④ `launch` 时没有活动虚拟屏 | `{"ok":false,"code":404,"error":"..."}` | 包名错 → 调 `/v1/app/list {"namesOnly":true,"filter":"关键词"}`；`displayId` 不存在 → 去掉 `displayId` 重新 `open` |
| `405` | HTTP 方法不是 `POST`（例如用 GET 调业务端点） | 空 body | 所有星枢业务端点统一用 **`POST`**（`GET`/`HEAD` 会触发 `method` 检查，`OPTIONS` 仅用于 CORS 预检） |
| `409` | ① 录制状态冲突（`/v1/ui/record`）；② **虚拟屏为空保护**：目标虚拟屏里最后一个 App 已被返回键退出成空白画布，为防止继续按键误触物理主屏，网关拦截本次操作并返回 `virtualScreenEmpty:true`、`mainScreenChanged:false`；③ **锁屏/息屏态建屏被拒**：`createVirtualScreen` 抛 `err 201` 但实测 `screenLock.isScreenLocked()` 或 `!power.isActive()`，不再误报缺少 `ACCESS_VIRTUAL_SCREEN` ACL；④ **活动虚拟屏主屏写保护（`mainScreenBusy:true`）**：虚拟屏活动期间，显式传 `displayId:0` 的写操作（`tap`/`swipe`/`key`/`text`/`ui/act`/`ui/wait`/`ui/dismiss`/`ui/record`/`app/start`/`app/startwait`/`app/stop`）、`action:"scope","displayId":0` 及 `ui/dump {"displayId":0}` 均被硬拦返回 `409` | `{"ok":false,"code":409,"error":"...","hint":"..."}` | 虚拟屏为空 → `open`（带 `bundle`）或 `acts:"app 包名"` 重启应用；锁屏/息屏 → 提示用户点亮并解锁屏幕后重试，勿换签名包；`mainScreenBusy:true` → 操控虚拟屏请省略 `displayId`，要操作主屏请先 `destroy` 虚拟屏 |
| `413` | 请求体超过 3MB 上限，或 `/v1/file/write` 单次内容超过 `98304`（96KB）字符 | `{"ok":false,"code":413,"error":"content 过大..."}` | 文件分片写入（每次 `<90KB`），或改走 `push` 文件接口 |
| `500` | 网关内部异常、UI 树解析失败、`ui/act` 步骤中途失败（找不到文字/编号失效/步骤非法）、虚拟屏底层创建失败（未归入 403/501 的其它错误） | `{"ok":false,"code":500,"error":"..."}`（可能带 `done` 和 `stopped`） | 看 `error` 与 `done`：`ui/act` 失败时 `done` 里列出已执行成功的步骤，**不要从头重跑整段**，从失败的那步之后接着做 |
| `501` | 设备不支持虚拟屏能力（`display.createVirtualScreen` 抛系统 `err 801`，映射为 `501`） | 错误文案含 `当前设备不支持虚拟屏能力（err 801）` | 该设备/系统版本不支持虚拟屏，告知用户改用普通主屏自动化，重试无效 |
| `502` | 上游设备通道执行失败（如截屏 `/v1/screen/capture` 失败、布局读取失败） | `{"ok":false,"code":502,"error":"..."}` | 检查屏幕是否熄灭/锁屏（先调 `/v1/screen/wake`），稍后单条重试一次 |
| `503` | ① 网关并发队列满（`pending >= 4` 或 MCP 队列满）；② `Gateway.resolveMainTarget` 查询包信息时底层 shell 通道繁忙/超时 | `{"ok":false,"code":503,"error":"gateway busy..."}` 或 `查询应用信息失败` | 客户端做**串行队列**（一次只发一个请求），等 1–2 秒后单条重试 |
| `504` | 网关按路径分档超时熔断（触发 `Gateway.reset()` 中止会话），或步骤内部超时（如 `waittext` 超时、空白虚拟屏 `dumpUi` 2.5s 超时、物理主屏 `displayId:0` 15s 超时） | `{"ok":false,"code":504,"error":"gateway timeout"}` 或 `请求已超时中止` | **严禁立刻并发重发**（旧会话刚被 reset）；等 1 秒单条重试，若反复超时说明界面卡住或虚拟屏是空白屏（先 `open` 启动 App） |

---

## 二、MCP JSON-RPC 层错误码（走 `/mcp` 时 HTTP 200，看 JSON `error.code`）

| JSON-RPC `error.code` | 含义 | message 示例 | AI 处理方式 |
|---|---|---|---|
| `-32700` | JSON 解析失败 | `Parse error` | 检查 MCP JSON-RPC 报文格式 |
| `-32601` | 未知方法或工具名不存在 | `Method not found` / 工具不存在 | 调 `tools/list` 查可用工具名（注意工具名是 `star_xxx` 下划线格式，不是 URL 路径） |
| `-32602` | 参数不符合该工具的 schema | `Invalid params` | 对照 `tools/list` 返回的 `inputSchema` 补必填字段、修正类型 |
| `-32603` | 服务端内部异常 | `internal error` | 稍后用更简单的单步操作重试 |
| `-32001` | MCP 令牌鉴权失败 | `unauthorized: X-StarPivot-Token 不匹配` | 检查 MCP 客户端配置的 `headers["X-StarPivot-Token"]` 是否正确 |
| `-32002` | MCP 排队队列满（积压任务达到上限） | `MCP busy: 队列已满` | 客户端串行调用，不要并发丢一堆 `tools/call` |
| `-32003` | MCP 任务排队太久未轮到执行，被取消（**未执行**） | `MCP queue wait timeout: 已取消，未执行` | 放心稍后重发（这次任务确定没执行过，不会重复点击） |
| `-32004` | MCP 执行超时熔断 | `MCP execution timeout: 命令已下发，执行状态未知` | **注意：命令可能已经部分执行！** 重发前先 `ui/dump` 或截图确认当前屏幕状态，不要盲目重发 `tap`/`text` |
| `-32005` | 网关事件循环卡死/前序任务仍挂起 | `MCP gateway stuck: 当前任务仍在执行，请稍后重试` | 等 5–10 秒再试；持续报此错提示用户在手机上重启星枢后台 |

---

## 三、星枢 HTTP 400/404 具体文案与 AI 应对（容易遇到的）

### 3.1 参数与语法类（HTTP 400）

| `error` 关键字 | 原因 | 正确改法 |
|---|---|---|
| `body 不是合法 JSON` / `body 必须是 JSON 对象` | 请求体不是 JSON 或数组 | 用 `json.dumps(dict)` 序列化，别手拼字符串漏引号 |
| `displayId 必须为非负整数` | 传了负数、`NaN`、字符串或布尔值给 `displayId` | 传整数（如 `1078`），不操作特定屏时**省略 `displayId` 字段** |
| `缺少 x/y（数字屏幕坐标），拒绝在缺省位置点击` | `/v1/screen/tap` 没传 `x` 或 `y` | 先 `ui/find` 或 `ui/dump mode=numbered` 拿坐标，不要瞎猜 `(0,0)` |
| `缺少 x1/y1/x2/y2（数字屏幕坐标），拒发退化手势` | `/v1/screen/swipe` 四个坐标没给全 | 补齐四个数字坐标 |
| `acts、flow 与 steps 互斥，请只传其中一个` | 同时传了两种动作参数 | 只留 `acts` 或 `steps` 其中一个字段 |
| `acts 解析失败：...`（如 `动作参数不足`、`无法识别的动作`、`引号未闭合`） | `acts` 超短动作串语法写错 | 对照教程写：`«click!x,y»` / `c x,y`（坐标）、`c 5`（编号5）、`w 文字`、`x 文本`、`k back`、`u 300`；含中文空格建议加双引号或直接用 `w` |
| `编号已失效：...（请先 /v1/ui/dump mode=numbered 重新取号）`（HTTP 500 或 400 取决于分支） | `tap N` 距上次取号超过 **60 秒**、中间做过其他动作、越界、或跨屏编号不匹配（新版报错会明示具体原因） | 重新调 `{"action":"open","bundle":...}`（自动刷新编号）或 `/v1/ui/dump {"mode":"numbered"}`（不传 `displayId` 默认读当前作用域虚拟屏）再点新编号 |
| `displayId=0 是物理主屏；action=open 仅用于虚拟屏...` | 在 `star_screen_virtual` `open` 时传了 `displayId:0` | **省略 `displayId`**，让 `open` 自动分配虚拟屏 ID |
| `mode 仅支持 auto_pip（自动小窗旁观）或 silent（后台静默）` | `mode` 拼成了别的词（如 `pip`、`background`） | 只填 `"auto_pip"` 或 `"silent"`（或不传，默认 `auto_pip`） |
| `动作参数 acts/steps 不能传给 /v1/screen/virtual` | 把 `acts` 或 `steps` 误传给了 `/v1/screen/virtual` 且未传 `action` | 动作请调 `POST /v1/ui/act`；建屏/查状态/销毁才调 `/v1/screen/virtual` |
| `缺少 bundle（不支持 app 字段，请改用 bundle 传完整应用包名）` | `open` 传了 `app:"calculator"` 而非 `bundle` | 改传 `bundle:"com.huawei.hmos.calculator"`；查包名调 `POST /v1/app/list` |
| `虚拟屏禁止全局按键（Home/Power/Sleep ...）` | 在虚拟屏作用域（`displayId > 0`）尝试注入 `Home` / `Power` / `Sleep`（含 `1`/`3`/`18`/`2600`、前导零、`key home`、多键组合如 `"1 0"`/`"18 0"`/`"Power 0"`）；网关整批预扫描拦截并回传 `blockedKey`、`lastKeyCommand: ""`、`done: []` | 回首页改用 `star_screen_virtual {"action":"open","bundle":"包名"}` 或 `acts:"app 包名"`，严禁在虚拟屏注入全局键 |
| `content 过大` | `/v1/file/write` 超 96KB | 分片写文件 |

### 3.2 目标与资源类（HTTP 404）

| `error` 关键字 | 原因 | 正确改法 |
|---|---|---|
| `unknown endpoint` | 路径写错（如 `/v1/screenshot` 之外的拼错路径） | 调用 `/v1/capabilities` 查合法路径清单 |
| `未找到已安装应用包名 ... 的入口 Ability` | `bundle` 拼错、应用未安装、或是纯服务类无界面 Ability 包 | 先用 `/v1/app/list` 核对真实包名（设置是 `com.huawei.hmos.settings`，计算器是 `com.huawei.hmos.calculator`） |
| `指定的 displayId 不存在（非当前虚拟屏或已销毁）` 或 `displayId 不存在或已被销毁，请省略 displayId...` | 传了已销毁或从未存在的 `displayId`（如 `999`）给 `ui/act`、`tap`、`ui/dump`、`open` 等任意接口（网关统一预检拦截，返回 HTTP 404） | **去掉 `displayId` 重新调 `open`**，不要换数字去猜 `1060/1070` |
| `当前没有活动虚拟屏且未指定 displayId，请先调 action:create 建屏` | 调 `launch` 时还没有任何虚拟屏 | 改用 `action:"open"` + `bundle`（它自带建屏+启动+返回 UI 列表） |
| `未保存 PIN` / `本机保存的 PIN 格式非法` | `/v1/screen/unlock` 时本机没存数字 PIN | 引导用户在星枢「中枢」页保存数字解锁 PIN，API 不接受直接传 PIN 参数 |

---

## 四、鸿蒙系统底层业务码（出现在 `out` / `err` / `hint` 文本中）

### 4.1 虚拟屏与显示服务（Display / RenderService）

| 系统错误码 / 文本 | 含义 | 触发场景 | 解决办法 |
|---|---|---|---|
| **`201`**（`Permission denied` / `ACCESS_VIRTUAL_SCREEN`） | ① **优先排查锁屏/息屏**：锁屏状态下调用 `display.createVirtualScreen` 也会抛 `err 201`（星枢现已自动检测并改报 HTTP `409` 锁屏说明）；② 解锁态仍报 `201` 才是缺少受限权限 `ohos.permission.ACCESS_VIRTUAL_SCREEN`（星枢映射为 `403`） | 锁屏/息屏态误报误判；或安装包未申请/未获批 ACL | 若同包此前刚建屏成功 → 先点亮并解锁屏幕后重试；否则换带 `ACCESS_VIRTUAL_SCREEN` ACL 的签名包（`profile` 的 `allowed-acls` 里必须含该权限） |
| **`801`**（`Capability not supported`） | 设备不支持该能力 | 设备系统不支持虚拟屏（映射为 HTTP `501`）或画中画 | 换设备或走主屏后台方案，重试无效 |
| **`401`**（系统 API 参数错误） | `display.createVirtualScreen` 参数不合法 | `density` 太小/太大、`width`/`height` 超出系统允许范围、传了非整数 | 使用默认 `width:720, height:1280, density:2.0`，或适当调小分辨率 |
| **`1400001`**（Invalid displayId） | 指定的显示 ID 在系统里不存在 | `snapshot_display -i <did>` 或 `setSurface` 时目标虚拟屏已被销毁 | 调 `action:"status"` 或 `listDisplays()` 查当前存在的 `id`，不要复用旧的 `displayId` |
| **`41202000`**（`RequestBuffer failed`） | 虚拟屏已销毁但渲染缓冲仍在向已释放的 `ImageReceiver` 写帧 | 销毁虚拟屏与释放接收器顺序反了 | **星枢已在代码中修复（先 `destroyVirtualScreen` 再 `releaseReceiver`）**；AI 看到这行 stderr 若只是偶发日志可忽略，若截不出图就重新 `open` |

### 4.2 画中画小窗（PiPWindow）

| 错误码 / 日志 | 真实原因 | 解决办法 |
|---|---|---|
| **`1300012`** | 系统未允许本应用画中画 / 设备或窗口状态不允许启动 PiP | 在系统「设置 → 应用 → 星枢 → 画中画」确认已开启 |
| **`1300013`**（底层 WMS `ValidatePiPCreateParams: mainWindow is not shown. create failed. err: 1010`） | **绝大多数情况不是用户关了权限，而是星枢宿主窗口在后台未显示（`mainWindow` 处于 hide 状态）**，系统规定 PiP 必须依附 shown 主窗口创建 | 调 `open`（默认 `auto_pip`）若宿主窗口在后台会诚实降级返回 `pipVisible:false` + `pipWarning`（**虚拟屏仍在后台正常运转**，不抢夺用户前台屏幕）；切到「星枢后台」窗口可触发 `onForeground` 补弹小窗，或显式传 `mode:"silent"`。若在代码里手动调 `PiPWindow.startPictureInPicture`，须确保宿主 Ability 在前台 `onForeground` 状态 |
| **`1300034`** | 与已有悬浮窗或另一个 PiP 窗口冲突（系统限制同类窗口叠加） | 先调 `star_screen_virtual {"action":"destroy"}`（或 `VirtualScreenPiP.stop()`）关闭旧小窗，再重新 `open` |
| `pip_window is starting` | 小窗正在启动中（状态 `state:2`） | 稍等 500ms 再操作即可，不要连续调 `startPiP()` |

### 4.3 应用启动与 Ability 管理（AMS / `aa`）

| 错误码 / 文本 | 含义 | 解决办法 |
|---|---|---|
| **`2097177`**（`startoption permission error`，常见于 `aa start` 失败回显或 `hilog` 中 `start ability by caller is forbidden`） | **HarmonyOS 后台自启动管控**：从后台常驻进程（如 `entry_worker` 非前台态）调 `startAbility` 拉起第三方 App 被系统 AMS 拦截 | **首选**：用 `star_screen_virtual` `open`/`launch` 或 `/v1/app/start` 传 `displayId`——星枢内部已自动回退到 **uid=2000 shell** 执行 `aa start -b <pkg> -a <mainAbility> --pi ohos.aafwk.param.displayId <did>` 绕过该限制。<br>**不要**用 `--pi ohos.aafwk.param.displayId 0` 去拉主屏（部分系统/包会因此弹「暂无可用打开方式」，拉主屏直接 `aa start -b <pkg> -a <mainAbility>` 即可） |
| **`10104001`**（`Error Message:The specified ability does not exist`，`Error cause: The specified Ability is not installed`） | 以下任一原因都会报同一个码（真机实测）：① 包名写错/未安装；② Ability 名写错（如把 `MainAbility` 写成 `EntryAbility`）；③ 加了错误的 `-m`（moduleName 不匹配） | **不要自己编 Ability 名！** 用 `/v1/app/list` 查包名，星枢内部用 `bm dump -n` 解析真实 `moduleName` + `mainAbility`。自定义 `shell` 拉应用时推荐写法：`aa start -b <真实包名> -a <bm查出的mainAbility>`（通常**不要加 `-m`**，加了反而容易因模块名不符报 10104001） |
| **系统弹窗「暂无可用打开方式」**（`知道了`） | 带隐式 Want / 错误 displayId 参数（如部分场景 `--pi ohos.aafwk.param.displayId 0`）或目标 Ability 无匹配启动方式 | 用 `ui/dump` 找到「知道了」按钮点掉关闭弹窗；后续启动改用显式包名 + 完整 mainAbility |

### 4.4 应用安装与卸载（BMS / `bm`，`9568xxx` 错误族）

| 错误码 | 系统原文 / 文案 | 真实原因 | 怎么处理（**注意 `terminal` 属性：终局码换参数重试一万次也没用！**） |
|---|---|---|---|
| **`9568322`** | `signature verification failed due to not trusted app source` | **Release `app_gallery` 应用市场签名包拿去侧载**（`hdc install` 或 App 内 `bm install`） | **终局码，停止重试**。改用 **Debug ACL 签名包**（`type: "debug"`）侧载安装，或通过华为应用市场安装 release |
| **`9568257`** | `fail to verify pkcs7 file` | 签名块证书链不被本机信任（主包是 A 证书、worker 包是 B 证书或社区公链签名） | **终局码**。主包与 `entry_worker` 必须用**同一套 `.p12` + 同一 `.p7b` profile 家族**重签，或电脑上 `hdc install` 安装匹配签名的包 |
| **`9568269`** | `install file path invalid` | 文件后缀不是 `.hap`、路径不存在、或 `/data/local/tmp` 下文件权限属主不对（bms 以 `system` 身份读 `shell` 属主文件） | **非终局，唯一值得原地重试的安装码**：检查文件存在，执行 `chmod 644 /data/local/tmp/xxx.hap` 后重试一次 |
| **`9568289`** | `acl` / `restricted permission`（profile 未授权声明的受限权限） | `module.json5` 里声明了 `ACCESS_VIRTUAL_SCREEN` 等 ACL 权限，但签名 `.p7b` 的 `allowed-acls` 里没有批 | **终局码**。换用含对应 `allowed-acls` 授权的 profile 重新签名 |
| **`9568273`** | 版本号/包版本冲突 | 内嵌 worker 与主包 `versionCode` 不一致、或设备上已存在更高版本/冲突包 | **终局码**。确保 `entry` 与 `entry_worker` 同一次构建、版本号一致，或用 `bm install -r` 一致覆盖 |
| **`9568386`** | `uninstall missing installed bundle` | 要卸载的包名在手机上根本没安装（`bm uninstall` 回显） | 先 `/v1/app/list` 查真实包名，确认无误再操作 |
| `error: failed to get information and the parameters may be wrong.` | 执行 `bm dump -n` 的文本报错（`bm` 对不存在的包**不返回数字码**，只返回这句英文！） | 包名不存在或输入了非包名字符串 | 别去正则抓数字错误码，直接判断输出里有没有 `failed to get information`；用 `app/list` 核对包名 |

---

## 五、SSRF / 网络请求护栏错误文本（`/v1/net/http`）

星枢为了保护内网与自身回环安全，内置了 `/v1/net/http` 的出站限制（返回 HTTP 400 或 403，`code` 对应 `400`/`403`）：

| `error` 文本 | 原因 | 替代方案 |
|---|---|---|
| `only-https: 仅支持 https:// 请求` | `/v1/net/http` 只允许 HTTPS | 需要 `http://` 内部请求时请用本机客户端直接发 HTTP，不要走 `/v1/net/http` |
| `only-https: 端口 80 不支持 HTTPS` | 目标显式写了 `:80` | 去掉 `:80` 或用标准 `443` |
| `bad-host` / `bad-port` | URL 格式含非法字符、`@`、`[` `]` 或多个 `:`，或端口非 1–65535 整数 | 检查 URL 是标准 `https://域名/路径` |
| `blocked-host: 禁止探测回环或内网地址`（HTTP `403`） | 目标解析为 `localhost` / `127.x.x.x` / `10.x.x.x` / `172.16–31.x` / `192.168.x` / `0.x` / `169.254.x` / 组播地址等，防 SSRF | **想调星枢自己的 API，直接请求 `http://127.0.0.1:18790/...`**，千万不要用 `/v1/net/http` 包一层去请求本机 `127.0.0.1`（会被这道护栏拦下） |

---

## 六、`uitest` / `shell` CLI 常见报错文本（无数字码，看字符串判断）

| CLI 输出原文 | 场景 | 根因与修复 |
|---|---|---|
| `Missing parameter.` + 打印 `USAGE` | `uitest uiInput <子命令>` 参数个数不足或参数槽不对 | 对照帮助：`click x y [did]`、`swipe x1 y1 x2 y2 [velocity] [did]`、`keyEvent <k1> 0 0 [did]`、`text <文字> [did]` |
| `The number of parameters is incorrect.` | 参数个数超了或写错了位置（例如给 `click` 传了 `-d` 参数） | `uitest` 不支持 `-d` 标志，**`displayId` 永远放在最后一个位置参数**！ |
| `Too many parameters.` | `uitest` 收到了超出该分支允许数量的参数（如 `keyEvent Back 0 0 <did>`） | `Back/Home/Power` 只能跟 1 个 `displayId`（共 2 个参数），不能补 `0 0` |
| `Invalid parameters.` | 参数类型或取值不合法（如 `keyEvent Enter <did>` 字符串键名带 `displayId` 不被识别，或 `velocity` 超出 `200–40000`） | `Enter`/`Delete` 改用数字键码 `2054`/`2055`；`swipe` 速度保持在 `200–40000` |
| `Invalid display id.` | `displayId` 在系统中不存在（`uitest` 对无效屏会直接打印这行文本，但进程退出码可能仍是 0！） | **这就是为什么不能只看 exit code 为 0 就认为成功！** 必须先核对 `displayId` 在 `display.getAllDisplays()` 或 `hidumper` 中存在 |
| `Invalid keycode.` / 按键无反应 | 使用了 Android 键码（`3` Home、`4` Back） | 鸿蒙键码：**Home=`1`、Back=`2`、Power=`18`、Enter=`2054`、Delete=`2055`**（星枢已兼容把 `3/4` 自动翻译为 `Home/Back`，但自定义 shell 请用鸿蒙值） |
| `Permission denied` | 访问无权限的文件（如 `/proc/net/tcp`、`/data/virt_service`、非本应用沙盒目录） | uid=2000 的 shell 不是 root，改读 `/data/local/tmp` 或应用自身沙盒目录；`uid` 读不到的不要硬试 |
| `/bin/sh: curl: inaccessible or not found`（或 `tr`、`wget`、`nc`） | 鸿蒙手机精简 shell 里没有这些命令（很多连 `toybox` 都没软链过去） | 在手机上发本机 HTTP 请求不要依赖 `curl`；用星枢内置 API 客户端或 Python 脚本 `urllib`（在 DSH-Go 容器里）调用 |

---

## 七、超时档位参考（客户端 `timeout` 应该给多少）

| 接口类别 | 网关内部超时 | 建议客户端超时 |
|---|---|---|
| `/v1/ping`、`/v1/capabilities` | 旁路瞬回（不进队列） | 5s |
| 快读（`ui/dump`、`ui/find`、`screen/capture`） | 20s | 25s |
| `ui/act`、`ui/wait` | 60s（覆盖 `waittext` 30s 与多步组合） | 65s |
| `/v1/screen/virtual`（`open` 含建屏+启动+PiP+轮询） | **35s** | **45s** |
| `app/install`、`app/clean`、`app/uninstall` | 35s | 45s |
| 普通写操作与设备信息 | 18–25s | 25–30s |

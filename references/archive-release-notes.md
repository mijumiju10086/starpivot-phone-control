# 历史发布与真机实测档案（归档）

> 以下为 1.2.7.30 ~ 1.2.7.33 期间的排障与真机实测记录，仅作考古与回归对照；日常操控请看 SKILL.md 主文。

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


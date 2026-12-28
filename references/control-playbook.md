# 操控范式（照着写就能跑通）

> 这是**唯一推荐写法**的合集。每条都对应一次真实失败，不是凭空设计。
> 环境：星枢 1.2.7.33+，本机回环 `127.0.0.1:18790`。

---

## 零、先记住四个新端点能省一半时间

| 端点 | 用途 | 载荷 | 耗时 |
|---|---|---|---|
| `POST /v1/ui/find` `{"text":"WLAN"}`（或 `{"id":"createNote"}`） | **找一个控件**，匹配 text/description/hint/id | **~113 B** | ~700ms |
| `POST /v1/ui/act` `{"steps":"tap 640 1400; wait 400; clear; text 你好"}` | **做一串操作 + 带回新界面** | ~700 B | ~1150ms |
| `POST /v1/ui/wait` `{"text":"WLAN","timeout":10000}` | **设备侧轮询等控件或等稳**（不传 text 等节点数稳定） | ~150 B–2 KB | 按需 |
| `POST /v1/ui/dump` `{"mode":"text"}` | 文字+语义标签+可点图标 `id` 清单（不含 `checked`） | ~2 KB | ~820ms |
| `POST /v1/ui/dump` `{}` | 完整树（读开关 `checked`、无文本 FAB/图标用） | ~240 KB | ~820ms |

**关键换算**：模型每多一次往返 ≈ 多 8 秒思考。所以：

```
老写法： tap(450ms) + dump(820ms) = 2 次往返 ≈ 17 秒体感
新写法： act("tap x y")           = 1 次往返 ≈ 9 秒体感
```

---

## 一、主循环：find → act → 从返回值判断

```python
# 找控件
r = call('/v1/ui/find', {'text': 'WLAN'})
hit = r['nodes'][0]                      # {'t':'WLAN','x':363,'y':1466,'ty':'Text','id':'wifi_entry.title'}

# 做动作 + 立刻拿新界面
r2 = call('/v1/ui/act', {'steps': f"tap {hit['x']} {hit['y']}"})
view = r2['view']                        # 已经是新界面，不用再 dump
texts = [n['t'] for n in view['nodes']]
```

**不要写**：`tap` 一次 → `dump` 一次 → 再 `tap` → 再 `dump`。往返直接翻倍。

---

## 二、多步串联：一条 steps 干掉一串操作

```python
# 返回两级 + 回桌面，一次调用
call('/v1/ui/act', {'steps': 'key 2; key 2; key 1'})

# 滚动后点某个坐标
call('/v1/ui/act', {'steps': 'swipe 640 2200 640 900; tap 640 1200'})
```

steps 语法：

| 写法 | 含义 |
|---|---|
| `tap X Y` / `longtap X Y` / `doubletap X Y` | 点击 / 长按（ArkWeb 吞点击降级用）/ 双击 |
| `taptext 文本` / `tapid 控件id` | 设备端实时查控件并点击（优先精确匹配+可点击+靠下按钮，未命中 250ms 后重扫一次），打字后直接点「发送/搜索」不需再多一轮 dump |
| `clear` | 清空当前聚焦输入框（Ctrl+A + Delete，替代连发 30 次退格） |
| `key 1` / `key 2` / `key 18` / `key 2054` / `key 2055` | HOME / BACK / POWER / 回车 / 退格 |
| `swipe X1 Y1 X2 Y2 [速度]` | 滑动，速度 200–40000 |
| `text 一段文字` / `textenter 一段文字` | 输入（吃掉该步剩余全部内容，支持 `\n`；`textenter` 输完顺手按回车搜索/提交） |
| `wait MS` | 步间等待（50–5000ms，合并「点框→等弹出→清空→输入→发送」为 1 次调用） |

示例（聊天发消息 / 搜索提交一步到位）：

```python
# 聊天发送：点框 → 等键盘弹出 → 清空 → 打字 → 实时找「发送」点击，一次往返完成
# （注：QQ/微信输入法回车是换行而非发送，必须末尾 taptext 发送 或 tapid sendBtn）
call('/v1/ui/act', {'steps': 'tap 500 2600; wait 350; clear; text 你好在吗; taptext 发送', 'waitMs': 600})

# 搜索提交：点搜索框 → 等弹出 → 清空 → 输入并回车
call('/v1/ui/act', {'steps': 'taptext 搜索; wait 350; clear; textenter 蓝牙耳机', 'waitMs': 800})
```

### QQ / 微信群聊发消息 3 步标准模板（目标 ≤ 4 次 HTTP 请求）

```python
# 第 1 步：拉起 QQ 并用 /v1/ui/wait 设备侧等首屏就绪（严禁自写 while ui/dump 死等！）
call('/v1/app/start', {'bundle': 'com.tencent.mqq'})
r_wait = call('/v1/ui/wait', {'anyText': ['搜索', '消息', '联系人'], 'timeout': 12000})

# 第 2 步：一条 ui/act 完成「点搜索 → 等弹出 → 清空 → 输入群关键词 → 带回匹配结果」
r_search = call('/v1/ui/act', {
    'steps': 'taptext 搜索; wait 400; clear; text STAR; wait 600',
    'waitMs': 600
})
# 从 r_search['view']['nodes'] 找出含目标群名的节点坐标 (gx, gy)，不要再单独 dump

# 第 3 步：进群并把「点击进群 → 等打开 → 点底部输入框 → 输入 → 点发送」尽可能合成少轮次
# 先点进群，拿到输入框与发送按钮真实坐标（或如果已知输入框位置可直接串联）
r_chat = call('/v1/ui/act', {'steps': f'tap {gx} {gy}; wait 500', 'waitMs': 500})
# 看 r_chat['view']['nodes'] 找输入框 (ix, iy) 与发送键 (sx, sy) 或 id='sendBtn'
r_send = call('/v1/ui/act', {
    'steps': f'tap {ix} {iy}; wait 350; clear; text TEST; wait 200; tapid sendBtn',
    'waitMs': 600
})
# 若按钮文字是“发送”而不是 id='sendBtn'，把最后一步换成 taptext 发送
```

可选顶层参数 `"waitMs": 600` 可覆盖结尾默认的 320ms 稳定等待。

---

## 三、等界面就绪：一律用 `/v1/ui/wait`，严禁自写 `while ui/dump` 轮询

**为什么**：自己写 `for/while` 轮询 `/v1/ui/dump`（尤其是全量 `{}` 240KB）会让单次等启动耗掉 **40–73 秒**；而 `/v1/ui/wait` 在设备侧本地轮询，只回 1 次轻量结果，实测仅 **1–3 秒**。

```python
def wait_ready(timeout=12000, min_nodes=12):
    """设备侧等待界面节点数稳定（±1 容差），返回 view"""
    r = call('/v1/ui/wait', {'timeout': timeout, 'minNodes': min_nodes})
    return r.get('view', {})

def wait_text(q, timeout=12000):
    """设备侧等待目标文字或列表任一词出现：q 可为字符串或列表"""
    body = {'anyText': q, 'timeout': timeout} if isinstance(q, list) else {'text': str(q), 'timeout': timeout}
    r = call('/v1/ui/wait', body)
    return r.get('found', False), r.get('view', {})
```

---

## 四、找控件：text 和 id 双匹配

**为什么**：图标按钮**没有 text**，只有 id。

| 控件 | text | id |
|---|---|---|
| 新建笔记 | 空 | `createNote` |
| 计算器数字键 | 空 | `keyCode_7` |
| 更多 | 空 | `more` |
| 搜索 | 空 | `searchComponent` |

```python
def find_any(*keys):
    for k in keys:
        r = call('/v1/ui/find', {'text': k})
        if r.get('count', 0) > 0:
            return r['nodes'][0]
    return None

# 用法：找"新建"，文字和 id 都试
btn = find_any('新建', 'create', 'createNote')
```

**注意**：`clickable=true` 大多在**没有文字的容器节点**上（设置页 244 节点里"有文字且 clickable" = 0）。
所以**不要要求 clickable**，直接点文字节点/容器的 bounds 中心。

---

## 五、启动应用：三步走，别信 ok:true

```python
def start_app(bundle):
    # 1) 干净首页：先停再启（已运行的应用，start 只是拉前台，不重置页面）
    call('/v1/app/stop', {'bundle': bundle})
    time.sleep(1)
    # 2) 启动，ability 不要传（网关会自动解析 + 四段回退）
    r = call('/v1/app/start', {'bundle': bundle})
    # 3) 判成功必须看 out，code=0 只代表 hdcd 通道正常
    if 'error:' in (r.get('out') or '').lower():
        raise RuntimeError('启动失败：' + r.get('out', '')[:120])
    wait_ready()
```

**`ok:true` 陷阱**：`aa start` 失败时仍返回 `{"ok":true,"code":0,"out":"error: failed..."}`。

---

## 六、弹窗：每次启动后先扫一遍

```python
POPUP_WORDS = ['知道了', '允许', '同意', '确定', '好的', '以后再说', '暂不',
               '跳过', '我知道了', '始终允许', '仅在使用中允许', '不使用']

def clear_popups(rounds=3):
    for _ in range(rounds):
        hit = find_any(*POPUP_WORDS)
        if not hit:
            return
        call('/v1/ui/act', {'steps': f"tap {hit['x']} {hit['y']}"})
        time.sleep(1.1)
```

实测：信息 App 启动后弹「知道了」，点掉前只有 10 节点，点掉后 52 节点。

**⚠️ 关弹窗不要用 BACK** —— BACK 会销毁对话框/Activity，可能丢数据。用点按钮或上滑收起。

---

## 七、ArkWeb 页面：直接截图，别指望 dump

淘宝 / 闲鱼 / 拼多多 / 京东的搜索结果页是 ArkWeb 渲染：

| 现象 | 后果 |
|---|---|
| `ui/dump` 几乎没有文本 | 读不到商品名 |
| 价格被拆成 `￥` / `39` / `.89` 多个节点 | 拼不回去 |
| 按钮 `clickable=false`，坐标 click 被吞 | 点了没反应 |

```python
# 正确做法：搜索之后直接截图
call('/v1/screen/capture', {'width': 720})     # ~990ms，143KB JPEG
# 然后用视觉读图，不要试图 dump
```

**点击降级三级**：`tap` → 失败就 `longtap X Y` / `doubletap X Y`（`ui/act` 与 `screen/tap` 均已支持）→ 仍失败先 `swipe` 滚一下再重新 `find`。

---

## 八、错误恢复

### 网关静默超时（不是 503）

**症状**：`ping` 完全没响应，心跳停住。

**先判冻结**：
```bash
cat /proc/<worker_pid>/cgroup     # 看到 1:freezer:/Frozen 即冻结
```

| 状态 | 处理 |
|---|---|
| `Frozen` | `aa start -b com.starpivot.hdctool.xs -a WorkerAbility -m entry_worker` 拉前台，2 秒内 `Thawed` |
| `Thawed` 但仍无响应 | 端口堆积：`netstat -tnp \| grep 18790` 若 `Recv-Q` 持续增长，重启 worker |

**根因**：锁屏/长时间无前台，系统会冻结进程（`dataTransfer` 长时任务挡不住）。
冻结期间进程**没被杀**（实测存活 >1 小时），只是暂停。

### `502` / 截图失败

`/v1/screen/capture` 高频调用会偶发 502。标准重试：

```python
def capture(retries=4):
    for i in range(retries):
        try:
            r = call('/v1/screen/capture', {'width': 720})
            if r: return r
        except Exception:
            pass
        time.sleep(0.8 * (i + 1))
    raise RuntimeError('截图连续失败')
```

### 并发上限

服务端是**串行队列**，`pending >= 4` 直接回 `503 gateway busy`（设计如此）。

| 并发 | 实测成功率 |
|---|---|
| 2 线程 | 100% |
| 3 线程 | 100% |
| 6 线程 | 28.9%（全是 503） |

**结论：重端点最多 2–3 并发。** 客户端超时一律 ≥ 服务端档位（ping 10s / 默认 30s /
capture·shell·ui-dump 60s / memory 65s / install 80s / app-list 110s）。

---

## 九、容器应用（卓易通里的 Android App）

以 DSH Go 为例：

| 能力 | 结果 |
|---|---|
| `app/list` 查到 | ❌ 查不到（因此运行在容器内时，别查 `app/list` 找自己切回） |
| 桌面图标点击 | ✅ 可以（鸿蒙层） |
| `ui/dump` | ❌ 只回状态栏节点 |
| `screen/tap` | ✅ 协调固定坐标（如 DSH Go 键盘弹出后发送箭头 `(1170, 1610)`）可触发，但无控件树只能靠实测坐标 |
| `screen/text` | ✅ 可以（IME 通道） |
| `screen/key` | ✅ 可以 |

**容器内 AI 收尾规则**：任务完成后直接输出文本汇报即可，不要在 `app/list` 里遍历找卓易通包名切回（白耗时间）。

---

## 十、一个完整例子（跑通只需 6 秒）

```python
# 目标：打开设置 → 进 WLAN → 读出 WiFi 名
t0 = time.time()
start_app('com.huawei.hmos.settings')          # 停止+启动+等到稳定
clear_popups()
hit = find_any('WLAN')                          # find：113 字节
r = call('/v1/ui/act', {'steps': f"tap {hit['x']} {hit['y']}"})
wifi = [n['t'] for n in r['view']['nodes'] if n['t']]
print(f'{time.time()-t0:.1f}s 得到 {len(wifi)} 条')   # 实测 ≈5.8s
```

---

## 十一、反面清单（这些写法都踩过坑）

| ❌ 别这样 | ✅ 应该这样 |
|---|---|
| `sleep(2)` 后直接读界面，或自写 `while ui/dump` 死等 | **一律调 `/v1/ui/wait`**（`anyText` 或节点稳定 ±1） |
| 用 `bundleName` 过滤子节点 | 用 `find` 按 text/id 找 |
| 要求 `clickable=true` 才算可点 | 点文字节点 bounds 中心 |
| 只看 `ok:true` 判启动成功 | 同时检查 `out` 里有没有 `error:` |
| `key 3` 当 HOME、`key 4` 当 BACK | **`key 1` 当 HOME、`key 2` 当 BACK** |
| 电商结果页 dump 读商品 | 截图 + 视觉（同时剔除混入的广告卡片） |
| 用 BACK 关弹窗 | 点弹窗按钮（红包弹窗 `✕` 常在下方居中/外侧） |
| 6 线程并发压网关 | 最多 2–3 并发 |
| 缓存上一次的坐标 | 每次操作前重新 `find`（键盘状态变化会挪位置） |
| 点一次 dump 一次 / 每步单开一轮 | **`ui/act` 串联多步**（`tap; wait; clear; text; taptext`）一次带回 `view` |
| 用 `mode:"text"` 读开关状态或无文本 FAB | 用完整 `dump {}` 读 `checked` 与 `bounds` |
| `screen/text` 完直接点搜索 | 搜索框用 `textenter`（或 `enter:true`）；聊天框回车是换行，末尾用 `taptext 发送` 或 `tapid sendBtn` |
| 遇到假死硬点不重试 | 连续切换同类 App 无响应 → `app/stop` + `app/start` 冷重启 |

---

## 十二、45 项全场景真机实测补充规律（2026-12-13）

45 项横跨系统工具、电商/二手、本地生活/出行/金融、内容/AI/跨应用联动的实测结论（44 PASS / 1 强制登录预期 BLOCKED）：

1. **`mode:"text"` 两个盲区**：看不到 `checked`（开关开/关状态），也会漏掉无文本 FAB/图标按钮（按截图比例换算容易偏百余像素）。读开关状态或定位无文本 `+`/图标键时，改用完整 `dump {}` 或 `/v1/ui/find` 查 `id`。
2. **`screen/text` 无焦点会静默成功**：没有聚焦输入框时同样返回 `{"ok":true,"out":"No Error"}`。固定套路：`tap 搜索框 → wait 350 → clear → text/textenter`（直接放进一次 `/v1/ui/act` 里，不要连发 `key 2055`；聊天框用 `taptext 发送` 或 `tapid sendBtn`，搜索框用 `textenter`）。
3. **搜索入口三种常见形态**：① 顶部搜索框/右上放大镜图标；② 占位热词轮播卡片（不点进框直接点「搜索」会搜占位热词）；③ 底部弹出半屏输入面板。
4. **应用「假死」自愈**：连续切换多个同类重应用后，偶发「`capture` 有图、`dump` 有节点、但点击全无反应」。判据：点已知可跳转元素后 `dump` 不变；恢复：`POST /v1/app/stop` → `POST /v1/app/start` 冷重启。
5. **弹窗遮挡 & 广告剔除**：
   - 全屏广告/红包/领券弹窗的 `✕` 常在弹窗**下方居中或外侧**，不在右上角；切勿误点「立即领取/全部收下」。
   - 时钟/列表等带浮层或全屏引导页的应用，点 Tab 前先 `dump` 确认无浮层遮挡（防误点「删除」类危险项）。
   - 内容流（视频/图文社区）搜索结果前 3 条常混入「广告/立即下载/点击了解更多」，提取列表时应过滤。
6. **`key 2`（BACK）偶发丢失 & 强制登录边界**：`key 2` 发完后核对页面文本是否变化，未变重发一次；遇强制登录/实名弹层只点 `✕` 关闭并如实报 `BLOCKED`。
7. **横向滚动芯片栏 & 只读防误触**：地图路线方式、票务筛选栏多为横向滚动 chips，先横滑或直接点 chip；只读社交/阅读/视频列表任务只用 `dump + capture`，远离列表行和底部播放条。
8. **跨应用联动闭环**：前应用用结构化节点提取关键字段 → 拼接后写入后应用输入框 → 回到列表页截图留证；遇极少数 `app/start` 报「暂无可用打开方式」的系统组件，先关弹窗再回桌面按图标启动。

---

## 极速发送（2026-12-15 真机实测）

**问题**：`taptext 发送` 会在设备端做一次完整控件扫描（未命中还要 250ms 重扫），
再叠加 `act` 结尾的 dump，整次「打字 + 发送」约 1.2–1.7 秒。

**优化**：同一 App 的发送按钮位置是固定的 —— 校准一次坐标，之后直接 `tap X Y`，
并用 `verify:false` 跳过结尾 dump。

| 路径 | 真机实测 |
|---|---|
| `act` + `taptext 发送` | 1,171 – 1,693 ms |
| `act` + 固定坐标 `tap` | 755 – 911 ms |
| `act` + 固定坐标 `tap` + `verify:false` | **478 – 508 ms** |

### 标准写法

```python
# 第一次：校准（只做一次，把发送按钮坐标记进下表）
call('/v1/ui/act', {'steps': 'tap 500 2600; wait 350; text 校准', 'waitMs': 0})
d = call('/v1/ui/dump', {'mode': 'text'})      # 在 nodes 里找「发送」的 x/y

# 之后：极速发送（不再 dump、不再查控件）
call('/v1/ui/act', {
    'steps': 'tap 500 2600; wait 300; clear; text 你好在吗; tap 1160 2600',
    'waitMs': 0,
    'verify': False,
})
```

### 发送按钮坐标表（1280×2832，换机型需重校准）

| App | 发送按钮 | 备注 |
|---|---|---|
| 微信 | ~(1160, 2600) | 输入框右侧「发送」 |
| QQ | ~(1165, 2585) | 同上 |
| 短信 | ~(1170, 2700) | 键盘未弹时在底部栏 |
| 其他 | 先用 `taptext 发送` 校准一次 | 校准后写回本表 |

> `verify:false` 不返回界面 —— 重要消息建议补一次 `dump`/`capture` 复核。

---

## 【前置条件】跨应用自动化前必须先「激活后台」（2026-12-16 真机实测）

| 场景（未激活后台托管） | 结果 |
|---|---|
| 星枢在前台，`/v1/device` | 229 ms ✅ |
| 切到其它 App 后，`/v1/device` | **90 s 超时** ❌ |
| 切到其它 App 后，`/v1/ui/dump` | **90 s 超时** ❌ |
| 把星枢拉回前台 | 立即恢复正常 ✅ |

原因：星枢退到后台会被 HarmonyOS freezer 冻结，**整个进程停住**，所有接口一起超时。
这不是 dump 的 bug，也不是 hdcd 的问题。

**激活「后台托管」后（`:worker` + `dataTransfer` 长时任务）**：

| 场景 | 结果 |
|---|---|
| 游戏前台 `/v1/device` | 174 ms ✅ |
| 游戏前台 `/v1/ui/dump` | 340 ms（`count:0`，游戏无 UI 树） ✅ |

### 操作规则

1. 任何要「离开星枢去操作别的 App」的任务，**先点「中枢 → 激活后台」**；
2. 任务结束后可「停止后台托管」；
3. 若已经切走并发现接口全部超时，**把星枢拉回前台**即可恢复，不必重启。

---

## 十三、虚拟屏 + 画中画小窗操控范式（1.2.7.38 真机实测）

> **完整 AI 教程（地址选择 / 三端配置 / 所有参数 / 8 条避坑铁律 / 报错速查）请直接读**：
> **`references/virtual-screen-ai-guide.md`**

> 前置条件：安装包已签入 `ohos.permission.ACCESS_VIRTUAL_SCREEN` ACL（否则建屏返回 `201 → 403`）。
> 模式选择：「自动小窗旁观 `auto_pip`」（默认，自动弹出/复用画中画小窗让用户实时看）或「后台静默 `silent`」（绝不弹窗、绝不打断用户当前界面）。
> App「中枢 → 虚拟屏（实验）」卡片可直接切换默认模式，AI 也可在每次调用时传 `mode` 覆盖。
> MCP `core`（17 个工具）与 `full`（52 个工具）**均已包含 `star_screen_virtual`**。

### 一步直达模板（AI 首选，1~2.5 秒出结果）

```python
# 一次调用完成：建屏（若 auto_pip 下已有小窗且未传 replace:true 则直接复用）+ 启动 App + 等就绪 + 返回编号 UI 列表
r = call('/v1/screen/virtual', {
    'action': 'open',
    'bundle': 'com.huawei.hmos.settings',
    # mode 可不传：AI 调 API/MCP 默认就是 auto_pip（自动弹小窗）；想静默才写 'mode': 'silent'
})
did = r['displayId']
# r['lines'] 形如 ['1|Text|设置|84,191', '3|Column||360,316|click', ...]，服务端编号表已同步刷新！

# 作用域已自动锁定到 did：后续不传 displayId 也默认落在这块虚拟屏（显式 displayId:0 才操作主屏）：
call('/v1/ui/act', {'acts': 'c 4; u 400'})   # acts 回执自带 changed / targetScope / 最新 lines
call('/v1/screen/swipe', {'x1': 360, 'y1': 950, 'x2': 360, 'y2': 350})

# 用完清理（同时关掉虚拟屏和画中画小窗）：
call('/v1/screen/virtual', {'action': 'destroy'})
```

### 分步模板（需要自定义分辨率时才用）

```python
# 1. 创建独立虚拟屏
vs = call('/v1/screen/virtual', {
    'action': 'create',
    'width': 720, 'height': 1280, 'density': 2.0,
    'unique': True, 'replace': True, 'mode': 'silent',
})
did = vs['screenId']

# 2. 先把目标 App 推进虚拟屏（新建的空白屏本身没有桌面，底色为纯白）
call('/v1/screen/virtual', {'action': 'launch', 'bundle': 'com.huawei.hmos.settings', 'displayId': did})
call('/v1/ui/wait', {'anyText': ['设置', 'WLAN'], 'displayId': did, 'timeout': 8000})

# 3. 隔离操控（主屏完全不受影响）
call('/v1/screen/swipe', {'x1': 360, 'y1': 950, 'x2': 360, 'y2': 350, 'displayId': did})
shot = call('/v1/screen/capture', {'width': 480, 'displayId': did})
tree = call('/v1/ui/dump', {'mode': 'numbered', 'displayId': did})
call('/v1/screen/key', {'key': 'Back', 'displayId': did})

# 4. 用完务必销毁，释放虚拟屏与画中画小窗
call('/v1/screen/virtual', {'action': 'destroy'})
```

### 压测与速度基线（`VYG-AL30` / API 26）

- **真实 MCP 实测**（`star_screen_virtual open` / `star_ui_act`）：`open`（`auto_pip` 弹出小窗并回 27 行编号控件）约 `1.28 s`；`silent` 后台静默 `open` 约 `0.6–1.4 s`；复用小窗切应用约 `0.75 s`；`star_ui_act` 虚拟屏滑动约 `490 ms`；`destroy` 约 `275 ms`（小窗即刻全部关闭）。
- **`swipe` 速度陷阱**：`uitest uiInput swipe` 第 5 参数是 `velocity`（`px/s`，`200–40000`），不是 `ms`！传原始 `250` 会拖到 `3,872 ms`；星枢 `1.2.7.38` 默认时长已调优为 `200 ms`。
- **已知细节**：AI 截图一律走 `/v1/screen/capture` + `displayId`（标准 JPEG），不要用 `frame` 读 `ImageReceiver` 原始像素缓冲；传错包名或不存在的 `displayId` 会毫秒级返回 `404` 并附提示，AI 应去掉 `displayId` 或查包名，不要瞎猜数字重试。

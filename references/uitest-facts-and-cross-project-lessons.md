# uitest 事实表 + 跨项目经验（2026-12-13 合并版）

> 三路来源合并：
> 1. **官方源码/文档**（OpenHarmony `docs`、`testfwk_arkxtest`、`interface_sdk-js`）→ 标 **[官]**
> 2. **本机真机实测**（Mate 80 / VYG-AL30 / HarmonyOS 7 / 1280×2832）→ 标 **[实测]**
> 3. **GitHub 同类项目提炼**（mobile-mcp 11.3k★、mobilerun 10.3k★、lamda 8.8k★、
>    phone-remote-control、AdbPhoneAgent、adb-mcp、droidrun-agent）→ 标 **[借]**
>
> 与本目录其他文件冲突时，**以本文的 [实测] 条目为准**（实测优先于文档）。

---

## 一、键码：鸿蒙 ≠ Android（这条最容易错）

**[实测] 用错了不会报错，只是毫无反应** —— 这是最阴的坑。

| 键 | 鸿蒙值 | Android 值（**不要用**） | 实测结果 |
|---|---|---|---|
| HOME | **1** | 3 | `keyEvent 1` → 回桌面（`com.ohos.sceneboard`）✅<br>`keyEvent 3` → **毫无反应** ❌ |
| BACK | **2** | 4 | `keyEvent 2` → 从 WLAN 二级页返回设置首页 ✅<br>`keyEvent 4` → **毫无反应** ❌ |
| POWER | **18** | 26 | — |
| ENTER | **2054** | 66 | — |
| DELETE（退格） | **2055** | 67 | — |
| CTRL_LEFT | 2072 | — | 组合键用 |
| SHIFT_LEFT | 2047 | — | 大写字母 = `2047` + 字母码 |
| 字母 A–Z | 2017–2042 | — | — |
| 数字 0–9 | 2000–2009 | — | — |
| ESCAPE | 2070 | — | — |
| TAB | 2049 | — | — |
| SPACE | 2050 | — | — |

**[实测] 键名和数值都能用**：`uitest uiInput keyEvent Home` 与 `keyEvent 1` 等价，
`Back` 与 `2` 等价。**推荐用键名**，可读且不会记错。

> 历史包袱：本 skill 早期文档写的是「3=HOME、4=BACK」，**那是错的**，所有用 3/4
> 的脚本其实一直在做空操作。星枢 1.2.7.33 起在 `Gateway.keyNameOf()` 里做了兼容翻译。

---

## 二、uitest 能力清单

**[官] 命令集**：`help / screenCap / dumpLayout / uiRecord / uiInput / --version / start-daemon`

### dumpLayout

```
uitest dumpLayout -p /data/local/tmp/x.json [-i] [-a] [-b bundleName] [-w windowId] [-m true|false] [-d displayId]
```

| 参数 | 作用 | 注意 |
|---|---|---|
| `-p` | 输出路径 | **只允许 `/data/local/tmp/`** |
| `-i` | 不合并窗口、不过滤节点 | 与 `-a` **互斥**；[实测] 体积 +272%、耗时 +46%，**别用来省事** |
| `-a` | 附带字体颜色/大小等 | 与 `-i` 互斥 |
| `-b <bundle>` | 只导指定窗口 | **[实测] 实测只回 420 字节空壳，不可用** |
| `-m false` | 不合并窗口 | [实测] 耗时 -10%、体积不变，收益不稳 |
| `-w <windowId>` | 指定窗口 id | 需先拿到 windowId |

**[实测] 不加 `-p` 不会输出到 stdout**，而是存到 `/data/local/tmp/layout_<数字>.json`
并打印 `DumpLayout saved to:...`。所以**永远要显式给 `-p`**。

### uiInput

| 子命令 | 语法 | 限制 |
|---|---|---|
| `click` | `click x y` | **只能传坐标，不能传控件 id** |
| `doubleClick` / `longClick` | 同上 | longClick 时长不可调 |
| `swipe` | `swipe x1 y1 x2 y2 [速度]` | 速度 **200–40000**，超范围**静默回落到 600** |
| `fling` | `fling x1 y1 x2 y2 [速度] [stepLength]` | 带惯性 |
| `dircFling` | `dircFling [方向0-3] [速度] [stepLength]` | 0左 1右 2上 3下 |
| `text` | `text <文本>` | 只向**当前焦点**输入；[实测] WebView/自绘输入框常失败 |
| `inputText` | `inputText x y <文本>` | 需坐标版本 |
| `keyEvent` | `keyEvent keyID1 [keyID2] [keyID3]` | Back/Home/Power **不支持组合键** |

### screenCap

```
uitest screenCap -p /data/local/tmp/x.png [-d displayId]
```
**[实测] 只产出 PNG，约 1MB**；星枢的 `/v1/screen/capture` 走的是 `snapshot_display`
（JPEG 直出、可缩放），比 uitest 这条快得多。

---

## 三、dumpLayout 的输出结构

**[官] 为什么大量空值**：`attributes` 是定长的 `attributeVec_`，
`WrapperWidgetToJson` **无条件写入每个字段**，没值就写 `""`。这是设计如此，不是解析错误。

| 字段 | 含义 | 备注 |
|---|---|---|
| `type` | 控件类型 | 容器类天然无文本 |
| `id` | 组件 id | **图标按钮唯一可读标识**（`createNote` / `keyCode_7`） |
| `text` | 无障碍文本 | `accessibilityLevel=no` 时为空 |
| `originalText` | 原始文本 | **`text` 空时这里可能还有值** |
| `description` / `hint` | 无障碍描述 / 输入提示 | 表单类才有 |
| `bounds` | `[x1,y1][x2,y2]` | **[实测] 与截图 1:1，直接取中心点即可** |
| `clickable` 等布尔 | 语义位 | **空串 ≠ false**（可能是没声明） |
| `visible` | 可见性 | 默认 dump 已剪掉不可见节点 |
| `hierarchy` | `ROOT,3,0,5...` | **稳定的节点身份，可用于前后帧比对** |

**[实测] 前台判定**：dump 的文档序即 z 序，**第一个非空 `bundleName` 就是前台**；
出现 `com.ohos.sceneboard` 说明回到了桌面。

---

## 四、ArkWeb 与容器应用的限制（两类"看不见"）

### ArkWeb / H5 页面

**[实测]** 淘宝、闲鱼、拼多多的搜索结果页：
- `ui/dump` 里**几乎没有文本**
- 价格被**拆成多个文本节点**（`￥` / `39` / `.89`），拼不回去
- 按钮 `clickable=false`，坐标 `click` 会被吞

**对策**：这类页面**直接 `screen/capture` + 看图**，不要指望 dump 读商品信息。

### 容器应用（卓易通里的 Android App）

**[实测]** DSH Go（`com.droi.tong` 容器内）：
- `app/list` 查不到（鸿蒙侧不可见）
- `ui/dump` 只返回状态栏 8 个节点
- `screen/tap` 与 `hmdriver hm_click` **两条通道都不生效**（连"完全权限"这种小控件都点不动）
- `screen/text` **可以**输入（走 IME 通道）
- `screen/key` 可以（BACK/HOME 有效）

**对策**：容器应用只能「人点一次 + 它自己执行」；要驱动它，必须靠**人工触发**。

---

## 五、跨项目可借鉴的做法（8 条最值得抄的）

| # | 做法 | 来源 | 落地方式 |
|---|---|---|---|
| 1 | **节点索引化**：模型只看 `7. Button:"确定"-(120,880,300,940)`，动作回传 `tap_index=7` | mobilerun | 星枢 `/v1/ui/find` 已给 `x/y`，可再加 `idx` 字段 |
| 2 | **一次调用跑多步**：`tap→delay→type→dump` 打包成 batch | mobile-mcp `mobile_batch_commands` | **星枢 `/v1/ui/act` 已实现** |
| 3 | **`wait-text` 替代 sleep**：点完等"目标文案出现"，超时区分"未找到/解析失败" | phone-remote-control | 轮询 `ui/find` 直到命中，别用固定 sleep |
| 4 | **按文本点击要有排序规则**：可点且精确 > 可点 > 精确 > 包含；同分取面积最小 | phone-remote-control | `/v1/ui/find` 可加优先级排序 |
| 5 | **click 失败三级降级**：`click` → `longClick` → 先 `swipe` 再 dump 重新取坐标 | 官方 FAQ + 实测 | ArkWeb 按钮走这条 |
| 6 | **两档细节模式**：默认 concise；父节点被剪则子节点不列，避免重复膨胀 | mobilerun `filters.py` | 星枢 `mode:"text"` 即 concise 档 |
| 7 | **危险动作白名单**：reboot/卸载/清数据默认关，需显式开关 | phone-remote-control / adb-mcp | 星枢的 `guardOn` 即此机制 |
| 8 | **分层诊断入口**：连通性→网关→uitest→dump 可解析→点击可回显→结果可验证 | phone-remote-control `doctor` | **星枢 `/v1/doctor` 已实现**（`channel`→`display`→`ui`→`capture`） |

---

## 六、设备侧 IO 的三个防御（实测踩过）

1. **写文件前先 `mkdir -p`**，否则 0 字节还不报错
2. **用 `cmd 2>&1 | cat > f`** 而不是直接重定向，避免权限/重定向静默失败
3. **回传后校验字节数**，0 字节一律当失败重试

---

## 七、勘误表（本文推翻的旧结论）

| 旧结论 | 实际情况 | 依据 |
|---|---|---|
| `3` = HOME，`4` = BACK | **1 = HOME，2 = BACK**；3/4 是空操作 | [实测] |
| `dumpLayout -b <bundle>` 能只导目标窗口 | 只回 420 字节空壳 | [实测] |
| `dumpLayout -i` 能精简 | 体积 +272%、耗时 +46% | [实测] |
| 不加 `-p` 会输出到 stdout | 会写到 `layout_<数字>.json` | [实测] |
| 用 `bundleName` 过滤子节点 | 244 节点里只有 1 个带 bundleName | [实测] |
| 用固定 `sleep(2.2)` 等界面 | 微信要 10.9s、备忘录 5.8s | [实测] |
| 「网关卡死」是代码 bug | 是系统冻结（`freezer:/Frozen`） | [实测] |

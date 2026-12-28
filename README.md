# starpivot-phone-control

给 AI 用的技能：通过 StarPivot（星枢）的 HTTP 网关操控 HarmonyOS 手机。

40+ 个接口覆盖截屏、点击、滑动、输入、UI 树、进程 / 应用 / 文件 / 网络管理，并在获批 ACL 后支持独立虚拟屏（`displayId` 全链路路由）与系统画中画（PiP）悬浮旁观小窗。
执行身份是 `uid=2000(shell)`，不是 root。

## 这是什么

星枢把 HarmonyOS 系统的 `hdc shell` 能力封装成本机 HTTP 接口，让任何程序
（AI 助手、脚本、桌面工具）都能直接操控手机：

```
调用方 (AI/脚本/App)  --HTTP-->  星枢网关 :18790  --hdcd-->  uid=2000 shell
```

和「adb 控制安卓」的思路一致，但对象是鸿蒙，且**不需要电脑**——网关跑在手机里。

## 快速开始

1. 在手机上装星枢（[下载](https://github.com/XiotenStellar67/StarPivot/releases)）
2. 打开 App → 「中枢」页 → 打开「HTTP 网关」→ 复制令牌
   （1.2.7.31 起只剩「中枢 / 终端 / 接入AI / 关于」四栏，网关相关全在「中枢」）
3. 按 `SKILL.md` 附录 A 的 30 秒上手代码调用

## 这个技能能做什么

| 类别 | 能力 |
|---|---|
| 屏幕 | 截屏、点击、滑动（默认 `200ms` 自动换算 `px/s` 速度）、按键、文字输入、唤醒、解锁 |
| 虚拟屏（ACL） | `star_screen_virtual` `{"action":"open","bundle":"...","mode":"auto_pip\|silent"}` **一步建屏+启动App+返回编号UI列表**；支持自动/复用画中画小窗旁观或后台静默两种模式（完整教程见 [`references/virtual-screen-ai-guide.md`](references/virtual-screen-ai-guide.md)） |
| 界面 | `/v1/ui/find` 精确查控件（~113B）、`/v1/ui/act` 串联操作+回新界面、`/v1/ui/dump` 控件树 |
| 系统 | 执行任意 shell 命令（uid=2000） |
| 进程 | 列表、详情、结束 |
| 应用 | 列表、详情、启动（四段回退）、停止、安装、卸载、清数据 |
| 文件 | 列表、读、写、删、base64 |
| 设备 | 型号、UDID、存储、内存、CPU、频率、簇、参数 |
| 网络 | 套接字、网卡、流量、HTTP 代理 |

## 已知边界

- **不是 root**：读不到 `/data/app`，改不了系统分区
- **虚拟屏需受限 ACL**：`ohos.permission.ACCESS_VIRTUAL_SCREEN` 需在 AGC 获批并签入 `.p7b`（`1.2.7.38` 已实测跑通独立屏 `720×1280` 与 `PiPWindow` 全局悬浮小窗；无 ACL 的个人自签包会返回 `201 → 403`）
- **`/v1/shell` 默认关闭**：需在 App 里手动打开
- **串行队列**：客户端超时必须 ≥ 服务端档位，否则会把网关堵死（详见 `SKILL.md`）
- **并发 >4 返回 503**：这是设计（`pending >= 4` 快速拒绝），不是故障；大响应请串行 2~3 并发
- **别用 `aa start` 探活**：会触发 worker 重建、服务中断 0.3~2 秒；只认 `/v1/ping`
- **鸿蒙键码 ≠ Android**：`1=HOME`、`2=BACK`、`18=POWER`、`2054=ENTER`、`2055=DELETE`（勿用 Android 的 `3/4/66/67`）

## 文件

- `SKILL.md` —— 完整文档：30 秒上手、地址探测、端点速查、超时分档、踩坑清单（41 条）、实战运维（附录 H）
- `references/control-playbook.md` —— **操作范式模板**（`find → act` 主循环、轮询等稳、弹窗/广告剔除、假死自愈、45 项全场景实测规律与反面清单）
- `references/uitest-facts-and-cross-project-lessons.md` —— OpenHarmony `uitest` 源码事实表、键码对照表、7 个 GitHub 同类项目经验提炼
- `references/dsh-go-container-and-ops-lessons.md` —— 容器与运维实战记录：冻结判定法、超时下限、
  坐标系数、两套通道分工、性能基线、19 项验证清单、六条误判复盘
- `LICENSE` —— MIT

## 上游

- 应用仓库：https://github.com/XiotenStellar67/StarPivot
- 对应版本：**1.2.7.38+**（包名 `com.starpivot.hdctool.xs`，53 个规范 HTTP 端点）
  - 1.2.7.33 起后台托管改为随包分发的 `entry_worker` 模块（无窗口 UIAbility + `dataTransfer` 长时任务）
  - 1.2.7.38 起支持 `/v1/screen/virtual`（MCP `star_screen_virtual`）、全链路 `displayId` 隔离路由、系统画中画（PiP）实时旁观小窗，默认滑动时长调优为 `200ms`
  - 点「激活后台」后**主界面会自己退出**，约 3 秒后由独立进程接管 18790；详见 `SKILL.md` 附录 G

## 使用方式

**方式一（推荐）**：把 `SKILL.md` 放进你的 AI 助手的 skills 目录，它会按需自动加载。

**方式二**：直接把 `SKILL.md` 整份贴给 AI，它读完就会用。

## 错误码速查

完整错误码与排障指南见 [`references/error-codes.md`](references/error-codes.md)。

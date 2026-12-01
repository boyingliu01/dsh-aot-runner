# dsh-aot-runner

[![npm](https://img.shields.io/npm/v/@boyingliu01/dsh-aot-runner.svg)](https://www.npmjs.com/package/@boyingliu01/dsh-aot-runner)
[![license](https://img.shields.io/npm/l/@boyingliu01/dsh-aot-runner.svg)](LICENSE)
[![platform](https://img.shields.io/badge/platform-win--x64-blue.svg)](#下载)
[![README](https://img.shields.io/badge/README-English-blue.svg)](README.en.md)

> 🌐 **English readers: see [README.en.md](README.en.md)** — a condensed English version
> covering the same contract, measurements, and design decisions.

DSH 子进程 runner 的 **NativeAOT 高性能实现**。用原生可执行文件替换 Node.js 版 runner，
**每次子进程调用省约 57~67% 的 runner 开销**，行为与 Node 版在 **53 个用例**上字节级一致。

DSH 每跑一条命令都要先起一个 `runner.js` 子进程 —— 光加载 Node 运行时就是 200ms 起步，
比你要跑的命令本身还慢。换成原生 exe 后，这段 runner 自身开销从约 180ms 降到约 70~76ms。

> 收益比例比绝对毫秒数稳定：不同机器、不同负载下百分比相近，毫秒数会差一倍以上。
> 下表是最近一次实测，**如何复核**与**历史多轮数据**都写在表下方。

| | node runner（现状） | **AOT runner** |
|---|---|---|
| p50 | 200~208ms | **97~104ms** |
| p99 | 214~266ms | **110~124ms** |
| 抖动（IQR/中位数） | 1.0%~7.8% | **3.5%~7.7%** |

**抖动收窄同样重要**：node runner 本身就不稳定。
交互式场景里，可预测往往比更快更值钱。

> **这些数字有前提，请连前提一起读。** 上表是 2026-11-26 在**一台具体机器**上
> 实测的（ABBA 各一轮共四轮 × 25 次；CPU 6%~23%）。绝对延迟随机器与负载变化很大 ——
> 同一项目此前的报告里 node p50 是 238~279ms、AOT 是 109~187ms。
> **可比的是收益比例，不是绝对毫秒数。** 收益在 57.6%~59.7%
> （历史多轮测量为 24.8%~65.0%，其中低值是负载干扰轮次，报告里标了 UNRELIABLE）。
> 完整数据、多轮口径与方法见 [`docs/性能对比测试报告.md`](docs/性能对比测试报告.md)。
> 想在自己机器上复核：`npm run bench`（用 `N=50` 加大样本，`ORDER=aot-first` 反向对照）。

> 🧪 **最欢迎的贡献：在你自己机器上跑一次 `npm run bench` 并把结果贴出来。**
> 本项目所有性能数字都来自**同一台机器**，第二个人在不同机器/DSH 版本上的数据
> 比任何代码都值钱。不需要写一行代码 —— 见
> [「性能复现报告」模板](https://github.com/boyingliu01/dsh-aot-runner/issues/new?template=bench-report.yml)。

### 先读哪一篇？

| 你想知道 | 读这个 |
|---|---|
| 这东西怎么装、能不能用 | 往下看「[下载](#下载)」+「[安装前必读](#-安装前必读两步缺一不可)」 |
| **凭什么信它**（改了上游什么、怎么复核） | [`SECURITY.md`](SECURITY.md) · [`vendor/README.md`](vendor/README.md) |
| **性能数字怎么来的、哪些不可信** | **已发布：[掘金](https://juejin.cn/post/7712783109374869558)**（2026-11-27）· [`docs/测量方法论`](docs/测量方法论-当工具比被测对象更容易出错.md) · 仓库原稿 [`docs/articles/…`](docs/articles/2026-11-26-我的基准测试说我的代码慢了20ms.md) |
| 测试覆盖到什么程度、缺口在哪 | [`docs/测试覆盖率口径.md`](docs/测试覆盖率口径.md) |
| 我想帮忙 | [`CONTRIBUTING.md`](CONTRIBUTING.md) |
| 想帮我推广 | [`docs/articles/publish/发布指南.md`](docs/articles/publish/发布指南.md) |

---

### 📌 装之前先看这两步

**这是 Windows x64 专用插件，且当前需要一个上游补丁。** 已在
**DSH 0.2.0-rc.2 / 0.2.2-rc.1 / 0.2.3-alpha.2** 上确认 ——
上游两个 `launch*` 函数漏传 `internals` 参数，注入被静默忽略。
插件会**自动检测**这个情况：命中时明确告警并停用自己，而不是假装在工作。
上游修好后，删掉 `vendor/` 目录、按普通插件安装即可。

> **补丁到底改了什么？** 一个文件、一处实参插入、不改行数、可一键还原。
> 完整的安全论证（威胁模型 / 只读核验步骤 / 卸载步骤）在
> [`vendor/README.md`](vendor/README.md) 与 [`SECURITY.md`](SECURITY.md)。
> 2026-11-26 已在 **0.2.3-alpha.2**（上游最新）上实测确认补丁有效：
> 同一份上游代码，只切换补丁与否，host 的直接子进程从 `node.exe` 变成 `dsh-aot-runner.exe`。

> 📮 **上游修复已经有人写了，卡在「没有合并入口」。**
> `deepseek-ai/deepseek-harness` 关闭了 issues/PR（`has_issues=false`），PR 会 404。
>
> 但 2026-11-07 已有第三方贡献者（`aturzone`）独立复现同一根因并提交修复分支
> （`fix/subprocess-managed-internals`，commit `ab42e3b983`，带测试），
> 该 commit 直接引用了 discussion #12532 与 #11893。
> **截至 2026-11-26 仍未合入 master。**
>
> 👉 想帮上忙：去 **[#12532](https://github.com/deepseek-ai/deepseek-harness/discussions/12532)**
> （先创建、且有修复挂靠的那个议题）留言指出「修复分支存在但未合入」即可，
> 不需要重新论证 —— 复现和 patch 都已经有了。

### ⚠️ 安装前必读（两步，缺一不可）

> **1. 需要一行上游补丁。** 在 DSH **0.2.0-rc.2 ~ 0.2.3-alpha.2** 上，本插件**必须配合一个 1 行的上游补丁**才能工作
> （该行代码在上游被改写过一次，补丁工具用「形态表」同时支持两代写法）。
>
> 原因是 DSH 的一个传参缺陷：`LocalSubprocessRuntime.spawn()` 调用
> `launchWindowsJob()` / `launchLinuxScope()` 时漏传 `internals` 参数，
> 导致所有基于 `internals` 的注入被静默忽略。
>
> - 缺陷报告：[deepseek-ai/deepseek-harness#11893](https://github.com/deepseek-ai/deepseek-harness/discussions/11893)
> - 补丁与说明：**[`vendor/README.md`](vendor/README.md)**（`node vendor/patch-dsh.mjs apply`）
> - 插件会**自动检测**这个缺陷：命中时明确告警并停用自己，而不是假装在工作
> - 上游修复后，删掉整个 `vendor/` 目录即可
>
> **2. 从源码构建需要 C++ 工具链。** NativeAOT 在 Windows 上**强制要求 MSVC 链接器**：
>
> - ✅ .NET 8+ SDK
> - ✅ **Visual Studio Build Tools 的 C++ 工作负载**（或 VS 的「使用 C++ 的桌面开发」）
>
> 只装 .NET SDK 会报 `error : Platform linker not found`（C++ 工具链约 8GB）。
> **不想装工具链就直接用预编译产物 —— 见下方「下载」。**

**协议状态**：AOT 版实现的是与 Node 版**相同的 Node IPC 协议**（fd 3），
可被真实 DSH host 直接调用。

## 下载

三种获取方式，按需要选：

| 方式 | 适合谁 | 得到什么 |
|---|---|---|
| [**GitHub Releases**](https://github.com/boyingliu01/dsh-aot-runner/releases/latest) | 只想拿原生 exe，不想装工具链 | `dsh-aot-runner.exe` + `.zip` + `SHA256SUMS` |
| **npm** `@boyingliu01/dsh-aot-runner` | 要接入 DSH（推荐） | 插件 + 包内自带的 exe |
| **从源码构建** | 要改代码 / 审计构建过程 | 自己编译的 exe（需 C++ 工具链） |

Release 里的二进制由 CI 从 tag 对应的 commit 构建，**无 VC++ 运行时依赖、无 .NET 运行时依赖**
（CI 中已验证）。下载后建议核对校验和：

```powershell
# Windows PowerShell
Get-FileHash dsh-aot-runner.exe -Algorithm SHA256   # 对照 SHA256SUMS
```

```bash
# Linux / macOS / Git Bash
sha256sum -c SHA256SUMS
```

> `SHA256SUMS` 用 LF 行尾，上面这条命令在三个平台都能直接用。
> （0.2.1 及更早的 Release 里这份文件是 CRLF，Linux 上 `sha256sum -c` 会报
> `'dsh-aot-runner.exe'$'\r': No such file`；遇到就用 `tr -d '\r' < SHA256SUMS | sha256sum -c -`。
> 该问题已在发布流程中修复。）


> 📋 计划看 [ROADMAP.md](ROADMAP.md) ｜ 性能数据见 [docs/性能对比测试报告.md](docs/性能对比测试报告.md)
>
> 当前状态：**已可通过插件接入**（[`plugin/`](plugin/README.md)），
> 支持配置开关、熔断降级与启动自检。生产路径实测见下方「实测收益」。

---

## 为什么做这个

DSH 每启动一个子进程，链路是：

```
node.exe (dsh host) → node.exe runner.js -- <target> → target
```

中间那个 `runner.js` 每次都要重新加载 Node 运行时、解析模块、走一遍 IPC 握手。
profile 显示它单独贡献 **200–220ms** 的固定延迟 —— 比真正要跑的命令还慢。

把它换成 NativeAOT 编译的原生 exe 后，这部分降到 **69–76ms**。

### 实测收益

在**真实 DSH 的 `launchWindowsJob` 路径**上交替采样（3 轮 × 100 次）：

| 实现 | p50 | p99 | 离散度 |
|---|---|---|---|
| node runner（现状） | 156~158ms | 249~279ms | 11.7%~20.5% |
| **AOT runner** | **63~64ms** | **142~206ms** | **1.9%~4.1%** |

- **收益比例稳定在 63%~67%**（多次独立测量收敛，0 失败、0 输出不一致）
- 每次净省 **92~197ms**（随系统负载变化，见下方口径说明）
- **p99 长尾改善 73~124ms**
- 真实命令（`hostname` / `whoami` / `cmd /c echo`）每次省 **77~155ms**
- 稳定性：300 次连续调用 **0 失败**，RSS 53~61MB 有涨有落、非单调增长
- 熔断兜底：注入损坏 runner 时，连续 3 次失败后自动降级，第 4 次恢复正常

> **波动收窄也是收益**：node runner 的 IQR/中位数离散度是 11.7%~20.5%，
> AOT 是 1.9%~4.1%。对交互式场景来说，减少抖动比降低均值更重要。

> **关于口径（重要）**：绝对值随系统负载波动很大 —— 同一台机器不同时段实测
> 得到过 92ms / 116ms / 168ms / 197ms 的净差值。
> **收益比例才是稳定指标**：独立测量结果为 64.1%（5 轮可信观测）、
> 66.6%（3 轮跨轮一致）、63.5%（单次 30 样本）、59.1~59.6%（3 轮 × 100 次交替采样）。
>
> 因此本文统一表述为「**约 59~67%**」，并取区间而非上限，也不再引用某个具体毫秒数。
> 基准已内置**自动可信度判定**（离散度 > 10% 直接标 UNRELIABLE，不给出结论）。
> 完整数据与方法见 [`docs/性能对比测试报告.md`](docs/性能对比测试报告.md)。

---

## 设计要点

### 调用契约严格对齐 `@deepseek-ai/dsh-subprocess-local`

Windows 下真实的 runner 调用是：

```js
spawn(command, [...prefix, "--", ...spec.argv], {
  cwd: process.cwd(),
  windowsHide: true,
  env: runnerEnvironment("windows", invocation),
  stdio: ["ignore", "ignore", "ignore", "ipc", stdinCarrier, stdout, stderr, control],
})
```

关键点：`stdio[3]=ipc`、`stdio[4]`=target stdin、`stdio[5]`=target stdout、
`stdio[6]`=target stderr、`stdio[7]`=control。

**AOT 版实现的是同一个 Node IPC 协议**（`stdio[3]`），不是自定义协议。
帧格式（实测确认）：

```
[8 字节 type (LE，恒为 1)][8 字节 payload 长度 (LE)][JSON payload + '\n']
```

`type` 不是序号 —— Windows 上 Node 走 uv_pipe + 阻塞 I/O，没有 sequence number；
`1 = NODE_HANDLE_NORMAL`，负值是内部帧（载荷不是 JSON，必须拒绝）。

start 请求字段被 `hasExactKeys` 严格校验为 `{type, cwd, env, control?}` ——
**多一个字段都会被拒绝**，这一点必须照抄。

> 历史注记：Issue #11 之前 AOT 用的是 NDJSON over stdin，与 host 完全不兼容。
> 现在 `--ndjson` 仅作为手工调试模式保留，生产路径只走 IPC。

#### 「对齐上游契约」这个说法有分母：契约覆盖率门禁

上面说「严格对齐」，但**对齐到什么程度是可以量化的**。`npm run contract:coverage` 会：

1. 在 `@deepseek-ai/dsh-subprocess-local` 的 `runner-launch-*.js` 上静态数出分支总数，
   并用 `test/contract-coverage-selftest.mjs` 的用例集跑 c8，得到我们实际走到的部分。
2. 与基线 `.contract-coverage.json` 比，**回退就失败**。

当前实测（DSH `0.2.0-rc.2`，`runner-launch-B2zsQ1Dz.js`）：

| 指标 | 值 |
|---|---|
| 静态分支总数 | 293 |
| 运行时函数覆盖 | 20 / 114 = **17.5%** |
| 运行时分支区间覆盖 | 43 / 159 = **27.0%** |

**17.5% 不是「我们只对了 17.5%」**，而是「契约里的分支我们只走到了这么多」——
大量分支是上游的错误处理和平台差异路径，正常路径不经过。
这个数字的价值是给出分母与趋势：它能回答「这个版本是不是少测了」，
不能回答「实现对不对」（那是 A/B 53 项的事）。

判据是**比率**而不是绝对计数：同一份契约连跑，区间覆盖数在 42/43/44、
总数在 156/159 之间抖动，只比绝对值会同时漏报与误报。另设分母下限，
挡住「区间总数塌缩把比率做高」这种看起来更好的伪造。

四态退出码（`3` 与 `4` 必须分开，补救方向相反）：

| 码 | 含义 | 该怎么办 |
|---|---|---|
| `0` | 未回退 | 通过 |
| `1` | 回退了 | 补用例；确属契约规模变化才 `--update` |
| `3` | 未测得（拿不到契约源） | 换环境重跑，**不是「覆盖率 0」** |
| `4` | 基线缺失或过期（契约 sha256 变了） | `npm run contract:coverage:update` 重标定 |

> 这也是为什么它是门禁但**不设固定阈值**：契约变了、分支数就变了，
> 设死阈值会在 DSH 升级时无端变红。基线里记着契约文件的 `sha256`，
> 一变就判「过期」要重标定 —— 既不误红，也不会让用例悄悄丢了。

### 进程创建（`CreateProcessW`）

| 项目 | 值 | 说明 |
|---|---|---|
| `lpApplicationName` | 解析后的绝对路径 | 裸名会让 CreateProcessW 用可疑的搜索顺序 |
| `lpCommandLine` | `msvcrt` 兼容加引号 | 见 `AppendQuoted` |
| `lpEnvironment` | 手工构造 UTF-16LE 块 | `CREATE_UNICODE_ENVIRONMENT` 要求双 `\0` 终止 |
| `lpCurrentDirectory` | 反斜杠规范化的路径 | 传 `"C:/"` 会得到 `ERROR_INVALID_PARAMETER(87)` |
| `dwCreationFlags` | `CREATE_SUSPENDED \| CREATE_UNICODE_ENVIRONMENT` | 先挂起，入 Job 后再 resume |

句柄必须用 `_get_osfhandle(4/5/6)` 取 —— `GetStdHandle(4)` 只会返回
`INVALID_HANDLE_VALUE`，因为它查的是标准句柄表（-10/-11/-12），不是 CRT fd 表。

### Job Object

用 `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE (0x2000)`，`JobObjectExtendedLimitInformation`，
结构体 **144 字节**。runner 退出时整棵进程树一并回收。

**这个机制的价值是实测出来的，不只是「设计上应该有用」**（
[完整报告](docs/隔离价值量化-2026-11-10.md)，脚本
[`bench/isolation-value.js`](bench/isolation-value.js)）：

| 场景 | 内联方案 | 走 runner | 隔离有价值 |
|---|---|---|---|
| target 崩溃 | host 正常完成 | host 正常完成 | ❌ 无差异 |
| target 吐 200MB 输出（host 不读）| 卡住 | 卡住 | ❌ 无差异 |
| target 挂起不退出 | host 保持响应 | host 保持响应 | ❌ 无差异 |
| **target 崩溃 + 遗留 detached 子孙** | **5 个孤儿全存活** | **5 个全部回收** | ✅ |

结论值得单独强调，因为它推翻了常见直觉：

> **这一层进程边界的价值不是"防崩溃"，而是"防进程泄漏"。**
>
> target 崩溃时，内联方案里 host 同样存活 —— Windows 的进程隔离本来就够用。
> 真正需要 Job Object 的是**孤儿进程**：target 派生并 `detach` 的子进程在
> target 死后会一直存活占资源，实测内联方案残留 5 个、runner 方案 0 个。

同理，「多一层转发更安全」的直觉在**背压**上不成立：两组都卡住 ——
隔离不改变管道语义，谁在最下游不读，整条链都会阻塞。

### 可执行文件解析必须与 node 逐项对齐

node 的 `resolveWindowsExecutable` 规则（`runner-launch-*.js`）：

1. 候选扩展名**只有 `.com` 和 `.exe`**，且 **`.com` 优先** —— 不含 `.bat`/`.cmd`
2. 自带扩展名（点号后至少 1 字符）时，只检查原样文件名一次
3. 不含路径分隔符时先搜 cwd（受 `NODEFAULTCURRENTDIRECTORYINEXEPATH` 控制），再按 PATH
4. 全部候选不存在 → **ENOENT**，而不是把裸名丢给 CreateProcessW

> 第 1 条很反直觉但必须照做：`npm` 只有 `npm.cmd`，如果 AOT 版自作主张补
> `.cmd`，就会出现「node 报 ENOENT、AOT 能跑」的分歧。**行为一致优先于看起来更聪明。**

错误对象同样逐项对齐：

```js
// WINDOWS_SPAWN_ERROR_CODES
2 → ENOENT, 3 → ENOENT, 267 → ENOENT, 5 → EPERM, 193 → EFTYPE, 740 → EACCES
// NODE_SPAWN_DETAIL_CODES: 只有 EACCES/ENOENT 把程序名写进 syscall 和 path
```

---

## 快速开始

### 前置

- .NET 8 SDK（含 NativeAOT 工具链，即 MSVC 链接器）
- Node.js 22+
- 本机安装 DSH（A/B 验证需要 `@deepseek-ai/dsh-subprocess-local` 作为基线）

详细的工具链版本、验证命令与故障排查见 **[docs/开发环境.md](docs/开发环境.md)**。

### 构建

```bash
./build.sh                 # 增量构建
./build.sh --check         # 只跑质量门禁（8 道，见「质量门禁」章节）
./build.sh --clean         # 清理后重建
./build.sh --test          # 构建 + 跑回归（JS 77 项 + C# 340 项）
./build.sh --all           # 质量门禁 + 清理重建 + 测试 + 基准
./build.sh --out <目录>    # 指定产物目录
```

### 装到 DSH（插件方式）

**前提**：先按 [`vendor/README.md`](vendor/README.md) 打上游补丁 ——
不打补丁的话，插件启动自检会发现并自动停用（这是刻意设计，避免「装了却没效果」）。

```bash
# 1. 构建产物（会自动同步到 plugin/bin/）
./build.sh

# 2. 检查补丁状态
node vendor/patch-dsh.mjs status

# 3. 在 DSH profile 里注册插件（示例：web profile）
#    ~/.dsh/profiles/web/package.json 的 dependencies 加：
#      "@boyingliu01/dsh-aot-runner": "link:<仓库绝对路径>/plugin"

# 4. 在 profile 的 cordis.patch.yml 里启用
#    - id: aot-runner
#      config:
#        enabled: true
```

> **注意**：覆盖已有条目只需写 `id` + 要改的字段。
> 用 `insert:` 会让同一个 id 出现两条 —— **DSH 不报错但配置不生效**（静默失败）。

详细配置项见 [`plugin/README.md`](plugin/README.md)。

产物默认落在仓库内 `dist/dsh-aot-runner.exe`。构建前会自动做
**Low Integrity 目录自检**（见下文「重要陷阱」），命中 Low IL 会直接中止而不是产出一个跑不起来的 exe。

### 手动构建

```bash
dotnet publish -c Release -r win-x64 -o dist
```

### 测试与基准

```bash
./build.sh --test          # 构建 + A/B（推荐）
npm test                   # 只跑 A/B，需先构建
node bench/d1-ab-bench.js  # 性能对比（单次测量）
```

#### 长期观测：判断优化值不值得继续投入

单次基准会被机器负载带偏——同一台机器连跑三次，收益比例 58.9% / 65.1% / 67.1%，
但离散度 48.9% / 22.5% / 25.4%，**三次全部不可信**。
`bench/aot-observe.js` 跑多轮、只采信可信轮次、把结果落盘成历史趋势：

```bash
npm run observe:check                    # 先看环境能不能测（CPU 高就别测）
npm run observe -- --rounds 5 --n 50     # 跑 5 轮 × 50 次，落盘
npm run observe:report                   # 看历史趋势与汇总
```

它**拒绝把不可信的数字平均一下当结论**：全部轮次离散度超限时，
输出 `UNRELIABLE` 且收益字段为 `null`，不会给出一个漂亮但虚假的比例。

**判据分两层**（2026-11-04 补充）：

| 判定 | 条件 | 给出什么 |
|---|---|---|
| `MEASURED` | 至少一轮单轮离散度 ≤ 10% | 绝对值 + 比例 |
| `GAIN_CONSISTENT` | 单轮全超限，但 ≥3 轮收益跨度 ≤ 5pp | **只有比例，绝对值为 `null`** |
| `UNRELIABLE` | 上述都不满足 | 什么都不给 |

第二层存在的理由：本机常态负载 50~75%（火绒 `HipsDaemon` + 常驻办公软件），
单轮离散度基本压不到 10% 以下。但**收益比例对负载不敏感**——
负载同时抬高 node 和 AOT 的绝对延迟，比值却保持稳定。
实测 6 轮为 60.7 / 63.2 / 62.9 / 64.1 / 61.7 / 65.0%（跨度 4.3pp）。

> 这一层刻意**不输出 `netMs` / `nodeP50`** —— 那些绝对值确实被污染了。
> 阈值也没有放水：实测有一轮跨度 8pp，被正确判为 `UNRELIABLE`。

> 观测时的一个反直觉现象：系统负载升高时，**node runner 的 p50 会明显漂移
> （221→249→263ms），而 AOT 的 p50 几乎不动（107→108→108ms）**。
> 也就是说 AOT 的价值不只是均值更快，更是**尾延迟和稳定性**——
> 这也解释了为什么收益比例比绝对值更适合作为判断指标。

> ⚠️ **上面那条「AOT p50 几乎不动」只在 runner 跳这一层成立，不能外推到完整调用。**
> 2026-11-10 复核 `.aot-observation/matrix-*.json`（`bench/load-matrix.cjs`，
> 测的是**真实 `bash` 完整生命周期**）：
>
> | 实际 CPU | node p50/p90 | AOT p50/p90 | node 尾抖 | AOT 尾抖 |
> |---|---|---|---|---|
> | 37% | 276 / 331ms | 114 / 146ms | 55ms | **32ms** |
> | 76% | 286 / 320ms | 126 / 147ms | 34ms | **21ms** |
> | 100% | 448 / 715ms | 257 / 297ms | 267ms | **40ms** |
>
> **完整调用口径下 p50 确实会动**：37%→100% 时 node 涨 172ms、AOT 涨 143ms。
> 原因不难理解 —— `load-matrix` 测的是 `runner + bash`，负载升高时
> **bash 自己也在变慢**，这份成本两个 runner 都要付。
> 所以「AOT 的 p50 不随负载变化」在该口径下不成立。
>
> **但「AOT 更稳」这个结论仍然成立，只是要换指标。** 换指标时要注意一个陷阱：
> 若比**相对**涨幅（AOT +125% vs node +62%），会得出「AOT 更差」——
> 那是**分母假象**：AOT 基准是 114ms、node 是 276ms，加同样大小的共享成本，
> 基准小的那个相对涨幅天然更大。正确的比法是三项：
>
> | 指标 | 数据 | 结论 |
> |---|---|---|
> | 绝对增量 | node +172ms vs AOT +143ms | AOT 涨得更少 |
> | 净省（node−AOT） | 162 → 160 → **191ms** | 没有塌掉，高负载下反而略增 |
> | **尾抖（p90−p50）** | node 55→34→**267ms**，AOT 32→21→**40ms** | 100% 负载下 AOT 少抖 **227ms** |
>
> 结论：**AOT 的优势是「绝对延迟更低 + 尾延迟不随负载爆炸」，
> 不是「p50 不受负载影响」。** 后者的观测口径（runner 跳、减掉 hostname 地板）
> 与用户实际感受到的（runner + target 完整生命周期）不是一回事，不能混着引用。
>
> 另外提醒：上面 221→249→263 / 107→108→108 那组数字在仓库里**找不到对应的数据文件**
> （引入它们的提交只改了 README），无法追溯测量条件。需要引用时以
> `bench/load-matrix.cjs` 的完整调用数据为准。

一次真实的 `MEASURED` 记录（2026-11-04 11:12，CPU 36%）：

```
第 1 轮: node 209ms → aot 93ms  净省 116ms (64.1%)  离散度 7.2/1.3  可信
可信轮次: 1/5
净收益中位数: 116ms/次  (64.1%)
node p50 209ms → AOT p50 93ms，地板 28ms
```

A/B 需要两个 runner：AOT 产物与 node runner。两者路径自动解析：

| runner | 查找顺序 |
|---|---|
| AOT | `AOT_RUNNER` → 仓库内 `dist/dsh-aot-runner.exe` |
| node | `DSH_RUNNER` → `NODE_RUNNER` → 仓库 `node_modules` → `DSH_HOME` / `%USERPROFILE%/.workbuddy/binaries/node/workspace` |

找不到时测试会**明确报错并给出修复建议**，而不是静默跑空或拿一个过期二进制去比对。

---

## 质量门禁

`./build.sh --check` 跑八道检查，任何一道失败即非零退出：

| 门禁 | 实现 | 说明 |
|---|---|---|
| C# 代码格式 | `dotnet format --verify-no-changes` | 规则来自 `.editorconfig` + `.csharp-formatting.json` |
| C# 静态检查 | 编译期 analyzer | csproj 里 `TreatWarningsAsErrors=true`，**0 警告是硬约束** |
| 版本一致性 | `scripts/check-version.mjs` | `VERSION` / `package.json` / `plugin/package.json` 三处对齐 |
| C# 单元测试 | `dotnet test` | 340 个测试 |
| 覆盖率门槛 | coverlet + `.runsettings` | 对应 xp-gate Gate 5 |
| ESLint | `eslint .` | 对应 xp-gate Gate 1 |
| JS 语法 | `scripts/check-js-syntax.mjs` | 口径唯一定义处，CI 与 pre-commit 共用 |
| 上游补丁留档 | `vendor/patch-dsh.mjs verify` | 校验 `index.js.orig` 与原始版本一致 |
| 契约覆盖率棘轮 | `scripts/contract-branch-coverage.mjs --check` | 0.2.8 新增。基线绑定契约 sha256 + Node 主版本，四态退出码 |

一键修复格式：`dotnet format`。

> `npm run test:all` 会把 `--check` 作为第一道，再跑完整测试链 ——
> 「跑了测试」不等于「跑了门禁」，两者都过才算绿。

这些门禁与 xp-gate 的全局 hook 是**双保险**，不是互相替代：`--check` 不依赖
全局安装状态、CI 里也跑，是最小可复现的那一层；xp-gate 提供 Gate 0~13 的
完整覆盖。历史上 xp-gate 曾「看不见 C#」（[#717](https://github.com/boyingliu01/xp-gate/issues/717)），
那段时期确实只能靠 `--check`；该缺口已修复，见 `ROADMAP.md` 的复核记录。


---

## ⚠️ 重要陷阱：Low Integrity 目录

**如果构建产物放在被标记为 `Mandatory Label\Low Mandatory Level` 的目录下，
产出的 exe 会跑不起来。**

症状：

```
bash: fatal error - NtCreateDirectoryObject(\BaseNamedObjects\msys-2.0S5-...): 0xC0000022
exit code = -1073741502
```

同时伴随：写 TEMP 被拒绝（`Access is denied`），但 cmd/python/pwsh 正常。

**原因**：DSH 的 Windows 沙箱（`@deepseek-ai/dsh-sandbox-windows-acl`）在
`workspace-write` 模式下会给工作目录打 Low IL 标签，且**退出时有意保留**
（源码注释：*"workspace ACEs stay standing as the reuse cache"*）。
从该目录启动的进程继承 Low IL 后：

- 无法创建 `BaseNamedObjects` 下的对象 → MSYS/Cygwin 程序（bash/ls/sh）崩溃
- 无法写 C 盘 TEMP（跨完整性级别写入被拒）

**诊断**：

```bash
icacls "D:\your\workspace" | grep -i "mandatory\|label"
# 出现 "Mandatory Label\Low Mandatory Level:(OI)(CI)(NW)" 就是它

# 或者直接用项目自带的自检脚本
./scripts/check-integrity.sh dist
```

**确认是路径问题而非代码问题的判据**：把**同一个 exe**（md5 不变）复制到
`%TEMP%` 下再跑，若恢复正常则确认。

**规避**：构建输出放到 Medium IL 目录。`build.sh` 在构建前会调用
`scripts/check-integrity.sh` 自检产物目录，命中 Low IL 直接中止并提示改用
`--out` 换目录，而不是产出一个跑不起来的 exe。

> 想彻底清除标签需要 `WRITE_DAC` 权限，而沙箱留下的 ACL 里
> `Authenticated Users` 只有 `(M)`，通常不够 —— 所以**规避比清除更实际**。

---

## ⚠️ 另一个陷阱：exe 被占用时无法覆盖（改名可绕过）

**Windows 不允许覆盖一个正被映射为可执行映像的文件**，但**允许改名**。

场景：DSH 会话本身就在通过 `plugin/bin/dsh-aot-runner.exe` 跑子进程，
此时重新构建会撞上：

```
cp: cannot create regular file 'plugin/bin/dsh-aot-runner.exe': Device or resource busy
```

`build.sh` 的处理是**改名换位**：把占用中的文件 `mv` 成 `.old`，
再把新文件放到原路径。已运行的进程继续持有旧 inode 的句柄（照常工作），
下次启动就用新版 —— 不需要关掉 DSH。

`.old` 后缀不是随便选的：`plugin/package.json` 的 `files` 里有 `!bin/*.old`，
即使清理漏了也不会被打进发布包。

> 这个陷阱有历史：早期版本在这种情况下只告警、仍以 0 退出，
> 结果**插件包里躺着上一版 exe 而构建日志一切正常**。
> 现在除了改名换位，发布前还有 `scripts/check-release.mjs` 兜底 ——
> 它已接进 `prepublishOnly`，产物不一致时 `npm publish` 会直接失败。
> 两道防线各司其职：构建期尽量成功，发布期必须正确。

---

## 项目结构

```
.
├── DshAotRunner.csproj        # NativeAOT 配置 + 严格静态检查
├── build.sh                   # 构建 / 质量门禁 / 测试 / 基准 一键脚本
├── .editorconfig              # C# 格式规则
├── .csharp-formatting.json    # dotnet format 规则
├── src/
│   ├── Program.cs             # 入口 + 顶层异常兜底
│   ├── JobRunner.cs           # 核心：启动/监控/终止 target
│   ├── JobHandle.cs           # Job Object 封装
│   ├── Native.cs              # P/Invoke 声明
│   ├── Protocol.cs            # 协议 POCO
│   ├── ProtocolJson.cs        # 手写序列化（零反射）
│   └── Trace.cs               # 诊断日志（唯一写入口）
├── scripts/
│   └── check-integrity.sh     # Low IL 目录自检
├── test/
│   ├── runner-client.js       # 共享测试工具（真实 DSH 调用契约）
│   ├── ab-verify.js           # 28 项 A/B 字节级一致性验证
│   ├── ipc-verify.js          # Node IPC 协议回归
│   ├── host-path-verify.js    # 真实 host 调用路径
│   ├── e2e-plugin-verify.js   # 插件端到端
│   ├── leak-verify.js         # 零泄漏 / 混沌 / 探针自校验
│   ├── race-verify.js         # terminate 竞态
│   └── aot-observe-verify.js  # 观测器单元测试
├── plugin/
│   ├── lib/index.js           # 覆盖 internals.runnerInvocation
│   ├── lib/circuit-breaker.js # 熔断器（失败自动降级）
│   ├── bin/                   # 构建产物同步到这里
│   └── cordis.patch.yml       # 插件自注册
├── bench/
│   ├── d1-ab-bench.js         # 交错采样性能基准
│   └── aot-observe.js         # 多轮观测 + 双层可信度判据
└── docs/
    ├── 开发环境.md             # 搭环境、跑验证、故障排查
    ├── 测量方法论-当工具比被测对象更容易出错.md  # ⭐ 踩坑总结
    ├── 依赖清单.md
    ├── 方案-AOT接入DSH.md
    ├── 性能对比测试计划.md
    ├── 性能对比测试报告.md
    ├── 调研报告-JSON序列化与启动优化.md
    ├── S2b-性能实测报告.md
    └── S2-进展与阻塞.md
```

---

## ⭐ 先读这篇：测量方法论

[`docs/测量方法论-当工具比被测对象更容易出错.md`](docs/测量方法论-当工具比被测对象更容易出错.md)

这个项目最贵的两次误判，**都不是代码写错了，而是测量工具的隐含假设错了**：

| # | 假象 | 真实情况 | 发现方式 |
|---|---|---|---|
| 1 | JsonSerializer 慢 34× | 慢 2.4× | 严格同源 A/B，只改测量方式 |
| 2 | 零泄漏测试偶发失败 = runner 泄漏 | 基线竞态误报 | 单跑 vs 串行对比 |
| 3 | 6 轮全不可信 = 优化无效 | 比例稳定 64%，判据太窄 | 换指标维度 |
| 4 | bash 崩溃 = runner 缺陷 | 目录 Low Integrity 标签 | 同 md5 exe 换盘符测试 |
| 5 | npm 解析差异 = AOT 更聪明 | 与 node 行为不一致 | 逐行对照源码 |

> **5 条里有 4 条，第一直觉都指向了错误的方向。**

### 🧰 可以拿走用的：`bench-verdict`

上面这套判据被抽成了一个**零依赖、可整文件复制**的模块：

[`lib/bench-verdict.README.md`](lib/bench-verdict.README.md) ——
把一组性能样本判定成 `MEASURED` / `GAIN_CONSISTENT` / `UNRELIABLE` 三态。

```js
import { aggregate } from './bench-verdict.mjs'
const v = aggregate(rounds)
if (v.verdict === 'UNRELIABLE') console.log('测不出来，重跑')   // 而不是报一个假数字
```

它**不含任何与本项目相关的东西** —— 任何「A 方案 vs B 方案」的对比都能用。
主流基准库（benchmark.js / tinybench / mitata）给你数字，但不告诉你
「这个数字该不该信」；这个模块补的就是那一步。

📄 **面向外部的发布稿（中文）**：
[`docs/articles/2026-11-26-我的基准测试说我的代码慢了20ms.md`](docs/articles/2026-11-26-我的基准测试说我的代码慢了20ms.md) · [已发布](https://juejin.cn/post/7712783109374869558)
—— 同样的教训，写成给不熟悉本项目的人看的样子。**如果你只想读一篇，读这个。**

📄 **测试覆盖率口径**：[`docs/测试覆盖率口径.md`](docs/测试覆盖率口径.md)
—— 「三种覆盖率分别是什么、分母是什么、哪些缺口补不上为什么」。

元规则：**当测量结果反复"不合理"时，把怀疑顺序倒过来 ——
先怀疑测量工具，再怀疑环境，最后才怀疑被测代码。**

这篇文档还给出了 6 条可复用规则（自校验、拒绝平均不可信的数、
差值比绝对值更稳、警惕未初始化基线等）和一份反模式清单。

---

## 技术决策记录

### 为什么手写 JSON 而不用 `JsonSerializer`

| 方案 | 体积 | 启动 |
|---|---|---|
| `JsonSerializer` + `JsonSerializerContext` | 1.74MB | 251ms |
| **手写 `JsonDocument`**（当前） | **1.20MB** | **105ms** |
| `Utf8JsonReader`（官方底层 API） | 1.36MB | ~90ms |

同为严格同源 A/B，差值 146ms（2.38×）。

**补充修正**：早期版本曾记录「JsonSerializer 导致 3609ms」，那是
`stdio:'ignore'` 造成 `Console.OpenStandardOutput()` 阻塞的测量假象，
真实值是 251ms。详见 `docs/调研报告-JSON序列化与启动优化.md` §2.3。

**硬约束**：`IlcDisableReflection=true` + `JsonSerializer` 会在运行时崩溃
`MT140696497762168: Reflection_Disabled`。既然要极致体积就必须手写序列化。

### 为什么不用现成的 JSON 库

- `Utf8Json` —— 最后发布 2018-01-30，已无维护
- `MessagePack-CSharp` / `MemoryPack` —— 二进制格式，与 NDJSON 协议不兼容
- `SpanJson` —— 无维护信号

`Utf8JsonReader`（官方底层 API）是唯一可用且更快的选项，**尚未迁移到生产路径**，
在 `docs/调研报告` §5 有 12 个用例的逐字节迁移矩阵。

---

## 当前状态

| 阶段 | 状态 | 说明 |
|---|---|---|
| S0 可行性 | ✅ | CreateProcessW + Job Object 跑通 |
| S0b 协议对齐 | ✅ | Node IPC（fd 3），首次可被真实 host 调用（[#11](https://github.com/boyingliu01/dsh-aot-runner/issues/11)）|
| S1 NativeAOT 最小实现 | ✅ | 零反射，1.2MB |
| S1b 依赖检查 | ✅ | 无 VC++ / .NET 运行时依赖（[#5](https://github.com/boyingliu01/dsh-aot-runner/issues/5)）|
| S1c 签名分发 | ⏸ 推迟 | 自用无证书（[#8](https://github.com/boyingliu01/dsh-aot-runner/issues/8)）|
| S2 功能对齐 | ✅ | 协议/stdio/exit code |
| S2b 性能实测 | ✅ | 见上表 |
| S3 语义完备 | ✅ | terminate 竞态（[#4](https://github.com/boyingliu01/dsh-aot-runner/issues/4)）、control pipe（[#2](https://github.com/boyingliu01/dsh-aot-runner/issues/2)）|
| S4 A/B 验证 | ✅ | **53/53 通过** |
| S5 泄漏/混沌 | ✅ | 100 次零泄漏 + 混沌（[#3](https://github.com/boyingliu01/dsh-aot-runner/issues/3)）|
| S6 插件接入 | ✅ | 插件 + 熔断器（[#11](https://github.com/boyingliu01/dsh-aot-runner/issues/11) 阶段 B）|
| S7 性能对比验证 | 🔄 | 第一层 + 第二层 ✅，第三层进行中 |

**全套件 589 项通过**：`npm run test:all`（243 项 JS）+ `dotnet test`（346 项 C#）。
数字随改动变化，以 `npm run test:all` 的实际输出为准。
（`plugin/test/*.test.js` 的 29 项被 `test:plugin` 与 `test:coverage` 各跑一次，
后者是为拿 c8 报告 —— 下表按**执行次数**计，所以总数包含这次重复执行。）

| 层 | 套件 | 项数 |
|---|---|---|
| C# 单元 | `tests/DshAotRunner.Tests` | 346 |
| A/B 一致性 | `test/ab-verify.js` | 53 |
| 插件单元 + 降级可观测性 | `plugin/test/*.test.js` | 29 |
| 契约分支覆盖率门禁自测 | `test/contract-coverage-check-verify.js` | 23 |
| 观测器逻辑 | `test/aot-observe-verify.js` | 17 |
| 发布阻断门禁 | `test/release-npm-gate-verify.js` | 13 |
| 三态判定库 | `test/bench-verdict-verify.js` | 15 |
| pre-push 钩子 | `test/pre-push-shim-verify.js` | 12 |
| 覆盖率汇总槽位 | `test/coverage-summary*.mjs` | 11 |
| 契约指纹 | `test/contract-fingerprint-verify.js` | 10 |
| 发布检查 | `test/check-release-verify.js` | 8 |
| 泄漏/混沌 | `test/leak-verify.js` | 7 |
| pre-commit 短路 | `test/pre-commit-shortcircuit-verify.js` | 7 |
| JS 语法检查器 | `test/lint-syntax-verify.js` | 7 |
| 补丁形态表 | `test/patch-shapes-verify.js` | 7 |
| 降级可观测性 | `plugin/test/degrade-observability.test.js` | 7 |
| IPC 协议 | `test/ipc-verify.js` | 6 |
| terminate 竞态 | `test/race-verify.js` | 5 |
| 覆盖率汇总槽位 | `test/coverage-summary-slot.test.mjs` | 3 |
| **vendor 无补丁接缝** | `test/vendor-seam-verify.js` | 2 |
| 插件端到端 | `test/e2e-plugin-verify.js` | 2 |
| 契约包定位 | `test/locate-contract-package.test.mjs` | 1 |
| 真实 host 路径 | `test/host-path-verify.js` | 1 |
| **合计** | | **589**（其中 29 项被重复执行一次，去重后 560） |

> 表里各项**不重复计数**（`plugin/test/*.test.js` 同时被 `test:plugin` 与
> `test:coverage` 跑，后者只是多一层 c8 报告）。

### 已知待办

按线上 Issue 排列（**Issue 是唯一事实来源**）：

| Issue | 状态 | 内容 |
|---|---|---|
| [#8](https://github.com/boyingliu01/dsh-aot-runner/issues/8) | ⏸ 推迟 | S1c 签名与分发布置（自用无证书）|
| [#1](https://github.com/boyingliu01/dsh-aot-runner/issues/1) | 🔄 跟踪 | 路线图与验收标准 |

非 Issue 记录的技术债：

- **JSON 迁移** `JsonDocument` → `Utf8JsonReader`（可再省 ~15ms）
- **runner 开销仍有压缩空间**：当前 69~76ms，地板 32~36ms，理论上还能再省 40ms+
- **熔断器的 e2e 验证**（node:test 环境下行为不确定）——
  [性能对比测试报告](docs/性能对比测试报告.md) 有记录

> ✅ **「切帧丢数据」这个缺口已关闭。** 早前记为「需要 runner 侧测试接缝」，
> 现在通过 `IChannelIo` 接缝（`tests/DshAotRunner.Tests/IpcChannelIoSeamTests.cs`，
> 24 项）可以注入「一次读返回多帧」「半帧到达」「UTF-8 多字节被切开」
> 「写配额不足需循环写」等真实边界 —— 不必依赖真实管道撞运气。
>
> 覆盖率口径与「哪些缺口补不上、为什么」见
> [`docs/测试覆盖率口径.md`](docs/测试覆盖率口径.md)。

### 关于 `resolveWindowsExecutable`：已核对一致

曾一度怀疑 AOT 缺「applicationName 所在目录作为额外搜索根」的回退。2026-11-01
复核 `runner-launch-*.js:1485` 源码确认：**DSH 本身就没有这条回退**，搜索根只有
`[""]`（cwd）+ PATH 两处。

实测裸名命令在两种 runner 下（含 cwd 不在 PATH、找不到可执行文件等场景）
ENOENT 行为与错误文本**完全一致**：

```
node → {"message":"spawn definitely-not-real-xyz ENOENT","code":"ENOENT",
        "syscall":"spawn definitely-not-real-xyz","path":"definitely-not-real-xyz"}
aot  → 同上，逐字节相同
```

早先观察到的差异是探测脚本把 cwd 传成 glob 模式、导致 runner 自身启动失败造成的
测量伪迹，**不是真实缺口**。这条记录保留在此，避免后来者重复走一遍弯路。

---

## 复用前提

本 runner 直接复用 DSH 内部契约（`@deepseek-ai/dsh-subprocess-local` 的
runner 协议与 `resolveWindowsExecutable` 语义）。**DSH 升级时需要重新核对**：

- `runner.js` 的 start 请求字段集
- `WINDOWS_SPAWN_ERROR_CODES` 映射表
- `resolveWindowsExecutable` 的候选扩展名与搜索顺序
- `runnerStdio` 的 fd 布局

`test/ab-verify.js` 会捕获这些偏差 —— 它是回归闸门，不要删。

---

## License

[MIT](LICENSE) © boyingliu01

可以自由使用、修改、分发（含商业用途），唯一要求是保留版权声明与许可声明。
本软件按「原样」提供，不附带任何明示或暗示的担保。

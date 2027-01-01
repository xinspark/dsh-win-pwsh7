# 维护规范（MAINTAINING）

> 维护者作业手册。规则由仓库所有者制定，维护者按此执行；公开文档只写已发生的事实。

## 1. 角色与范围

维护者负责 `dsh-win-pwsh7`（包名与仓库名相同）的四件事：

1. **GitHub 运维**：`xinspark/dsh-win-pwsh7` 的 Issues / PR 分诊、复现、回复草稿，按批准执行回复/关闭/合并；
2. **跟随 DSH 版本**：实例升级后判断插件是否需要适配，按 [版本兼容](docs/reference/compatibility.md) 复核；
3. **发版与 npm**：版本号、CHANGELOG、tag、GitHub Release、Trusted Publishing；
4. **文档分层**：公开文档（`docs/`）只记已发生的事实；计划、决策过程、本机信息放 `docs-private/`。

## 2. 硬规则

- **所有对外部有影响的动作先获得所有者逐项批准**，批准前只准备草稿。包括：
  - `git push`、打 tag、创建 GitHub Release、改仓库设置；
  - 创建/回复/关闭 Issue，创建/合并/评论 PR；
  - `npm publish`（走 CI 也要先批准推 tag）、插件市场条目变更；
  - 任何第三方仓库上的写操作。
- **不需要批准的本地动作**：读代码/远端资料、跑门、改代码、本地 commit、本地 tag、写草稿/报告。
- **不写密钥**：token、密码、账号 2FA 细节只留在系统凭据或 `docs-private/env/accounts.md`（该文件不入库）。
- **公开文档不写本机路径 / 用户名 / 凭据**；需要举例时用 `<home>`、`<profile>` 占位。
- **发布前四套门全绿**，且 `dsh.verifiedAgainst` 只写实际跑过 native 门的版本。

## 3. 验证门

```powershell
$env:DSH_APP_DIR = '<install root>'      # 安装根 / resources/app / resources/app.asar
node tools/check-host.mjs
node tools/check-client.mjs
node tools/check-native-contracts.mjs
node tools/check-docs.mjs
node tools/reconcile-build.mjs --from <上一个验证过的内核版本>   # 不在门链里：需要联网
```

- CI（`.github/workflows/ci.yml`）只跑 client + docs：其余两套需要真实 Windows DSH 安装；
- `prepublishOnly` 跑 `npm run check`（四套）；
- native 门变红时，先按 `docs/reference/native-contracts.md` 判断上游契约是否真的变了，**不要只改断言让它变绿**。

## 4. 发版流程

1. 改代码/文档：`CHANGELOG.md` 新开一节、README 的功能/安装说明同步；
2. `package.json` 版本号 + 本地 commit + 本地 annotated tag（如 `v0.2.8`）；
3. **请求批准**后推 `main` 与 tag；
4. tag 触发 `.github/workflows/publish.yml`：校验 tag 与版本一致 → 跑 client / docs 门 →
   `npm pack --dry-run` → `npm publish --provenance --tag latest`（Trusted Publishing，无需 npm token）；
5. 复核 `registry.npmjs.org` 的 `dist-tags.latest` 与 provenance（镜像有延迟，不用镜像 404 判失败）；
6. 建 GitHub Release（正文取 CHANGELOG 对应节）；市场条目只在功能描述/仓库地址变化时更新；
7. 本机 profile 若要吃到新版本：重新 `npm pack` → 更新 profile 的 vendor tarball 或切到 `link:` → 重启 DSH。**换包会回收当前会话上下文，不在同一回合继续跑工具。**
   **不要默认切 `link:`**：本插件 Host 半会从真实路径解析 `@deepseek-ai/cordis` / `dsh-tools` / `dsh-pwsh-local` / `schemastery`；父目录只有 `schemastery` 时 link 会让插件静默 inactive。用 tarball 安装。

### 已知历史

- npm 上曾有 0.12.x 线，npm 认为它高于 0.2.x，因此发布命令显式带 `--tag latest`；
- 0.2.6 修复了 0.2.5 在 DSH 0.2.2-rc.1 上被 loader 静默跳过的问题（见
  [经验 01](docs/experience/01-engines静默跳过.md)）。

## 5. DSH 升级对账

1. 记录新实例版本（桌面壳 + Harness 内核）；
2. **先做包级对账**：`node tools/reconcile-build.mjs --from <上一个验证过的内核版本>` ——
   它比两个**发布构建**的 tarball（同渠道才可比），退出码 0 = 零迁移、1 = 有代码变化。
   同版本自检必须全绿，否则它量的是渠道差异（见 [经验 08](docs/experience/08-渠道不可比.md)）；
3. 跑四套门；
4. 逐项核对：`PwshLocalExecutor.pwshPath` getter、`tools.guard` / `tools/pre-execute`、
   `configEditor.entries()`、`systemPrompt.getSectionOrder('TOOL_PWSH')`、两个客户端槽位；
5. 编码由宿主负责（0.3.0 起本插件不再介入）：若怀疑编码契约变了，用「控制台停在 936、无任何前缀、
   看嵌套输出」的对照实验重判，别凭印象改代码；
6. 全绿后更新 `dsh.verifiedAgainst`、`docs/reference/native-contracts.md` 基线表、`CHANGELOG.md`；
7. `engines.dsh` 的上界按次版本（`<X.<minor+1>.0-0`），不要绑到下一个补丁的预发布。

## 6. 文档分层

| 层 | 位置 | 入库 | 规则 |
| --- | --- | --- | --- |
| 公开 | `README.md` / `README.en.md` / `docs/` | ✅ | 只写已发生的事实；相对链接必须过 `check-docs` |
| 维护者 | 本文件 | ✅ | 作业流程、发版规则、升级清单 |
| 私有 | `docs-private/` | 仅 `README.md` | 路线图、待办、ADR、调研、本机环境、发版清单；其余被 `.gitignore` 排除 |

结论稳定后按 [私有文档说明](docs-private/README.md) 的升级路径提升为公开文档；公开文档不得链接
未入库的私有文件。

**多语言**：插件自有文案覆盖 8 种官方语言（zh / en / ja / de / es / fr / pt / ru），八本字典
键集必须一致，新增文案要同时补齐；`locale/*.json` 是宿主**启动时**读取的包元数据，改完要重启
DSH 验证，`client.js` 里的界面字典刷新页面即可。

## 7. 当前状态（事实）

- **0.3.4 已发布（2027-01-01）**：npm `dist-tags.latest = 0.3.4`，`gitHead = 2fad2bc`，25 个文件，
  `shasum = ed9b13b1a9fba55ac4df8e312f5954c1f6d1e3fa`（与本地 `npm pack` 逐位相同），
  `integrity = sha512-Y/C5Mpq6B…`，带 SLSA provenance；Actions `ci` run `53114014876`、`publish` run
  `53114018665` 均 success；Release
  <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.3.4>。
  npm 异步处理约 1 分钟（约 60s 后 `npm view` 才可见——期间 404 不是失败信号）。
  **内容**：跨 minor 到 DSH `0.4.0-rc.2`（桌面壳 2.0.32-next，`app.asar` 376,457,445 字节）：
  `version 0.3.4`、`verifiedAgainst 0.4.0-rc.2`、`engines.dsh` → `>=0.2.1-rc.3 <0.5.0-0`（不改上界会被
  loader 跳过：旧版 0.3.3 的 `bundle.skipped` ×2，`pwsh7_status` 报 `unknown tool`）；运行代码零改动；
  包级对账 `--from 0.3.0-rc.2`：**145 个文件 / 12 个包**有代码变化（跨 minor），chunk 改名
  `shared-DQyaYz78.js → shared-C64KO75P.js`（guard 三件套 `1449/1465/1474`）；升级指南（`v0.3.0-rc.4`
  起至 `v0.4.0-rc.2`）逐条读过无一命中；四套门全绿（native 40 项、文档 26 篇）。**本机 profile 已装
  0.3.4**（与 registry tarball 0/0/0），重启复核（宿主进程 16:44:40–16:45:45）：`chcp` 936、`pwsh`
  7.7.1 + `&&` 链、编码四组正常、`pwsh7_status` 报 Store 家族别名 + Nothing to configure；新 run
  `4d230a80`（`2027-01-01T08:44:51.457Z`）写出 `Executor rows:`，`plugin.snapshot`（`08:44:57.878Z`）
  报 `enabled:true / fiberPhase:"active"`；日志里的 2 条 `bundle.skipped` 均属旧 run（0.3.3）。回滚材料：
  `node_modules/dsh-win-pwsh7.bak-0.3.3`、`package.json.bak-20270101-1640`、`pnpm-lock.yaml.bak-20270101-1640`。
- 0.3.3 已发布（2026-12-15）：npm `dist-tags.latest = 0.3.3`，`gitHead = ffe5139`，25 个文件，
  `shasum = e444704162b10dd7a06ceec73726b2a6dccee31b`（与本地 `npm pack` 逐位相同），
  `integrity = sha512-pJsAGVDk…`，带 SLSA provenance；Actions `ci` run `49381212339`、`publish` run
  `49381221800` 均 success；Release
  <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.3.3>。
  ⚠️ 发布时序：`dist-tags` 翻到 0.3.3 用了约 **7 分钟**（期间版本端点 404、`latest` 仍是 0.3.2；
  工作流日志里已有 `+ dsh-win-pwsh7@0.3.3` 与 provenance——**不是失败信号**）。
  **内容**：纯声明发布——`version 0.3.3`、`verifiedAgainst 0.3.0-rc.2`、文档同步（含修正 README 与
  兼容矩阵里的旧上界表述）。实例更新到 DSH `0.3.0-rc.2`（桌面壳 2.0.28-next，`app.asar` 380,512,227 字节）；
  包级对账 `--from 0.3.0-rc.1` 仅 2 个 `.d.ts` 注释链接变化，运行时 JS 零变化；四套门全绿
  （native 40 项、文档 26 篇）。**本机 profile 已装 0.3.3**（与 registry tarball 0/0/0），重启复核
  （宿主进程 04:17:04–44）：`chcp` 936、`pwsh` 7.6.9 + `&&` 链、编码四组正常、`pwsh7_status` 正常；
  日志无 `bundle.skipped`，`host.kernel.dsh-win-pwsh7` 于 `2026-12-14T20:17:15.713Z` 写出 `Executor rows:`，
  `plugin.snapshot` 报 `enabled:true / fiberPhase:"active"`。回滚材料：
  `node_modules/dsh-win-pwsh7.bak-0.3.2`、`package.json.bak-20261215-0415`、`pnpm-lock.yaml.bak-20261215-0415`。
- 0.3.2 已发布（2026-12-13）：npm `dist-tags.latest = 0.3.2`，`gitHead = db09d35`，25 个文件，
  `shasum = bd48f5802498be8c408fa92e089f3405bdfdb331`（与本地 `npm pack` 逐位相同），
  `integrity = sha512-35HW85e…`，带 SLSA provenance；Actions `ci` run `49094123849`、`publish` run
  `49094104393` 均 success；Release
  <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.3.2>。
  ⚠️ 发布时序提示：`dist-tags` 从 `0.3.1` 翻到 `0.3.2` 用了约 **2–3 分钟**（比 0.3.1 那次的 ~105 秒更久），
  期间 `npm view dsh-win-pwsh7@0.3.2` 返回 404 而 `0.3.1` 正常——**这不是失败信号**。
  另：首次 `git push` main 遇到 `schannel: failed to receive handshake`，tag 却推成功了，
  造成「tag 已发布、main 落后」的短暂状态；重试 push 后 `origin/main = db09d35` 与 tag 一致。
  **发布依据（本地完成阶段）**：实例更新到 DSH `0.3.0-rc.1`（桌面壳 2.0.27-next，`app.asar`
  378,731,833 字节）。旧版被 `engines.dsh`（当时 `<0.3.0-0`）挡住：profile 日志
  `2026-12-13T08:50:10.421Z` 记 `bundle.skipped`，两个工具 / gate / 插件页 / Remote 端点全不在；
  同一台机器的上一次启动（`0.2.3-alpha.4`）有 7 条正常记录，构成对照。本轮做了两件事：
  ① **修门禁的「提到 vs 调用」缺陷**（0.3.1 引入：`pipelineFile()` 命中了 `lib/index.js` 的 JSDoc
  注释，顺序断言实为「注释位置 vs 方法定义」的假绿），改为要求真实的 `waterfall(…, "tools/pre-execute", …)`
  调用与 `\.checkGuards\(` 调用；两个负向对照证明它在工作；
  ② `engines.dsh` → `>=0.2.1-rc.3 <0.4.0-0`（按次版本划，`check-host.mjs` 的既有判据；
  初稿用 `<0.3.1-0` 被该门否决——收紧上界会让每个 DSH 补丁都变成一次静默消失，即经验 01）。
  `dsh.verifiedAgainst` → `0.3.0-rc.1`；包级对账 `--from 0.2.3-alpha.4`：**40 个文件 / 6 个包**
  有代码变化，6 个包逐字节相同；native 门 40/40（guard 三件套仍在 `shared-DQyaYz78.js:1461/1477/1486`，
  行号与上一版 chunk 相同）；四套门全绿（native 40 项、文档 26 篇）；新增
  [经验 10](docs/experience/10-提到不等于调用.md)。
  **本机 profile 已装 0.3.2 并重启实测**（宿主进程 17:35:53，晚于 17:35 的安装）：日志无
  `bundle.skipped`、`plugin.snapshot` 报 `fiberPhase:"active"`、`chcp` 936、`pwsh` 7.6.9 +
  `&&` 链、编码四组正常、`pwsh7_status` 正常；安装副本与本地 tarball **0/0/0**。回滚材料：
  `node_modules/dsh-win-pwsh7.bak-0.3.1`、`package.json.bak-20261213-1735`、
  `pnpm-lock.yaml.bak-20261213-1735`。**尚未发布到 npm**。
- **0.3.1 已发布（2026-12-12）**：npm `dist-tags.latest = 0.3.1`，`gitHead = 086e7c0`，25 个文件，
  `shasum = 9e7567228a6ca7d2c99295a0570d9e7652970ecd`，带 SLSA provenance；Actions `ci` run
  `48860625629`、`publish` run `48860636427` 均 success；Release
  <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.3.1>。实例更新到 DSH
  `0.2.3-alpha.4`（桌面壳 2.0.25-next，
  `app.asar` 365,931,474 字节）。native 门**先红后绿**：`dsh-tools` 把实现搬进内容哈希命名的
  `lib/shared-DzeEFgIh.js`（`lib/pipeline.js` 只剩 357 字节重导出），门读固定文件名 → 改为扫描
  `lib/**/*.js` 并给顺序断言加显式判据，40/40 全过。`dsh.verifiedAgainst` 抬到 `0.2.3-alpha.4`；
  包级对账 `--from 0.2.2-rc.5`：**74 个文件 / 8 个包**有代码变化，4 个包逐字节相同，契约全部保持
  （`ENCODING_PREAMBLE` 未变、`pwshPath` getter 与缓存字段在、`TOOL_PWSH` 仍 1010）；
  实机 `chcp` 936、嵌套中文正常、`pwsh7_status` 正常；新增 [经验 09](docs/experience/09-文件名带哈希.md)；
  四套门全绿（native 40 项、文档 25 篇）。
  **本机 profile 已装 0.3.1**（`file:…/dsh-win-pwsh7-0.3.1.tgz`；与 registry tarball
  逐文件比对 `0 missing / 0 different / 0 extra`）。2026-12-12 04:52:45 重启后复核：`chcp` 报 936、四组编码（`-Command`、ASCII 脚本
  `-File`、带 BOM 脚本 `-File`、嵌套 `pwsh -File`）中文全正常、`pwsh` 的 `&&` 链通过、
  `pwsh7_status` 正常，宿主日志出现 `host.kernel.dsh-win-pwsh7` 的加载记录。
  一条诚实的边界：**版本号本身不可直接观测** —— 日志不带版本字段，且运行时文件与 0.3.0
  逐字节相同，所以这一格是「安装目录 0.3.1 + 启动晚于安装」的推断，不是直接读数。回滚材料：
  `node_modules/dsh-win-pwsh7.bak-0.3.0`、`package.json.bak-20261212-0447`、
  `pnpm-lock.yaml.bak-20261212-0447`。
- 0.3.0 已发布（2026-11-19）：npm `dist-tags.latest = 0.3.0`，`gitHead = f9a4384`，25 个文件，
  `shasum = e7db8b2b1ab0ac7526acb7b1c518f454b4c4fec5`，`integrity = sha512-zTv1t6YEt…`，带 SLSA
  provenance（Trusted Publishing）；Actions `ci` run `44441084461`、`publish` run `44441090815` 均 success；
  Release <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.3.0>；issue #1 已关闭并留下复核记录。
  ⚠️ npm 发布后有一段**异步处理期**：工作流最后一行是 "Your package is being processed and may take a
  few minutes"，约 20 秒后 registry 才可见；期间的 404 / 旧 `dist-tags` **不是失败信号**。
- 0.3.0 的两个变化合并在一版——
  ① 基线抬到 DSH `0.2.2-rc.5`（桌面壳 2.0.24-next），包级对账**零迁移**（12 个包在 rc.3 / rc.5
  的发布构建之间逐文件字节相同），新增 `tools/reconcile-build.mjs`（不进 `npm run check`）；
  ② **删除 UTF-8 过渡层**（`lib/utf8-console-bridge.js`、`Config.utf8Console`、
  `tools/check-utf8-bridge.mjs`、`tools/utf8-removal.mjs` 与 check 链），依据是关掉它之后在
  真实实例上的实测：`chcp` 回到 936，`powershell -Command` / ASCII 脚本 `-File` / 带 BOM 脚本
  `-File` / 嵌套 `pwsh -File` 四组中文全正常。四套门全绿（native 40 项、文档 24 篇）；
- 本机 profile 已装 `file:…/main/dsh-win-pwsh7-0.3.0.tgz` 并重启实测（宿主进程 09:45:38 晚于安装）：
  `chcp` 936、四组编码正常、`pwsh7_status` 正常、插件页配置卡只剩「PowerShell 7 路径」一项、
  旁路工具 `ops_bash` 中文正常；回滚材料：`node_modules/dsh-win-pwsh7.bak-0.2.11`、
  `package.json.bak-20261119-0945`、`pnpm-lock.yaml.bak-20261119-0945`；
- 0.2.11（回看）：npm `0.2.11`（2026-11-15），`gitHead = 3664bfd`，27 个文件，
  `shasum = 20f0692adc60d5eedee933598a760005e85eaba5`，带 SLSA provenance（Trusted Publishing）；
- GitHub：tag `v0.2.11` → `3664bfd`；Release <https://github.com/XinSpark/dsh-win-pwsh7/releases/tag/v0.2.11>；
  Actions：`ci` run `43647156761` success、`publish` run `43647161190` success（24s）；
- 0.2.11 内容：探针按读取周期去重（一次状态调用 3 → 1 次探针）、native 门 38 → 41 项
  （客户端槽位 `kind` + 渲染点 + 行 key 形状）、新增 `tools/utf8-removal.mjs` 判定工具；
  五套门全绿（host 2 tools / 1 prompt section、client 3 contributions / 8 dictionaries、
  UTF-8 bridge paths、native **41** checks、23 documents）；
- 本机 profile 已换成 `file:…/main/dsh-win-pwsh7-0.2.11.tgz`（hoisted 布局手工替换，保留
  `node_modules/dsh-win-pwsh7.bak-0.2.10` 与 `package.json.bak-20261115-0618`）；
  安装副本与 npm tarball **逐文件一致**；**重启 DSH 后生效**；
- 0.2.10 基线（回看）：DSH `0.2.2-rc.3`（桌面壳 2.0.23-next），native 当时 38 项；`dsh-pwsh-local`
  hash 未变，UTF-8 控制台桥仍需要；实例已安装 0.2.10，工具面保持 88 项（`pwsh` + `ops_bash`，
  无重复官方文件/shell 工具）；
- 本机 profile 使用 `file:E:/FXS/Data/DSH-Dev/plugins/dsh-win-pwsh7/main/dsh-win-pwsh7-0.2.10.tgz`
  的真实目录安装（不是 link），安装目录与 npm tarball 逐文件一致；
- 过渡层的上游跟踪 issue：UTF-8 控制台桥（#1）；dsh-ops 兼容桥（#2）已在 0.2.8 删除并关闭，
  触发条件是 dsh-ops 0.5.0 的「dsh-win-pwsh7 联动」。

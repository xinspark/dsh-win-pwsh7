# 版本兼容

> 验证基线、`engines.dsh` 规则与 DSH 升级对账流程。逐符号证据见
> [原生契约](native-contracts.md)；门的命令与覆盖见 [验收记录](../testing.md)。

## 当前基线

| 项 | 值 |
| --- | --- |
| 验证过的 DSH | **0.4.0-rc.1**（`package.json` 的 `dsh.verifiedAgainst`；桌面壳 0.4.0-rc.1 的 `app.asar`，12 个宿主包一致为 0.4.0-rc.1） |
| 桌面壳 | 0.4.0-rc.1（`app.asar` 248,395,180 字节；host / client / native 三套门从解包后的 `app.asar` 读取宿主包） |
| 插件版本 | 0.3.3（工作树已适配 0.4；四套门在 0.4.0-rc.1 上通过，待发版） |
| 支持范围 | `>=0.2.1-rc.3 <0.5.0-0` |
| 平台 | Windows 10/11 |
| 权限 | 不需要管理员权限 |

## engines.dsh 的上下界

- **下界** `>=0.2.1-rc.3`：低于此版本的 `ctx.shell.pwshPath` / `tools.guard` 契约不完整；
- **上界** `<0.5.0-0`：DSH 常常以“下一个补丁的预发布”发布修复（例如 0.2.2-rc.1）。
  把上界写成 `<0.2.2-0` 会让 loader 在每次补丁更新后**静默跳过**本包：不装、不报错，
  工具、gate、页面一起消失。上界因此按**次版本**划。

loader 跳过一个 bundle 时只把它记进 `skippedBundles`，屏幕上没有提示；唯一可见痕迹通常是
`patch: entry "win-pwsh7" not found`。这是 0.2.5 在 0.2.2-rc.1 上失效的原因，见
[经验 01](../experience/01-engines静默跳过.md)。

## DSH 升级对账流程

1. 记录新实例版本（桌面壳 + Harness 内核）与 `app.asar` 大小；
2. 设 `DSH_APP_DIR` 指向安装根 / `resources/app` / `resources/app.asar`；
3. 跑 **包级对账**：`node tools/reconcile-build.mjs --from <上一个验证过的内核版本>` ——
   它只比**两边都有的文件**的字节；退出码 1 表示真代码变了（先读那几个文件），0 表示
   **零迁移**：抬基线是声明，不是移植；
4. 跑四套门：`check-host`、`check-client`、`check-native-contracts`、`check-docs`；
5. native 门变红时，按 `docs/reference/native-contracts.md` 的符号逐项核对上游改动；
   **不要只改断言让它变绿**——先判断契约是否真的还在；
6. 复核客户端槽位仍存在（`plugins.row.config`、`plugins.detail.section`）、
   `TOOL_PWSH` 顺序仍可用、`PwshLocalExecutor.pwshPath` 仍是 getter；
7. 编码不再由本插件负责（0.3.0 删除了过渡层）：若怀疑宿主改了编码契约，用
   `0.3.0` 之前的 `--cp936` 实验思路重做一次对照（关掉任何前缀、控制台停在 936、看嵌套输出）；
8. 全绿后再更新 `dsh.verifiedAgainst`、`docs/reference/native-contracts.md` 的基线表与
   `CHANGELOG.md`；未跑过的版本不得写成“已验证”。

## 支持矩阵

| DSH | 结果 |
| --- | --- |
| `< 0.2.1-rc.3` | 不支持；loader 跳过 |
| `0.2.1-rc.3` ~ `0.2.1-rc.4` | 0.2.5 已验证 |
| `0.2.2-rc.1` | 0.2.6 验证加载；0.2.7 / 0.2.8 / 0.2.9 在该基线上发布 |
| `0.2.2-rc.3` | 0.2.11 五套门已验证（native 41 项；桌面壳 2.0.23-next） |
| `0.2.2-rc.5` | **0.3.0 四套门已验证**（native 40 项；桌面壳 2.0.24-next）；包级对账 **零迁移**——12 个包在两个版本的 npm tarball 里逐文件字节相同；UTF-8 过渡层在该基线上实机确认可删 |
| `0.2.3-alpha.4` | **0.3.1 四套门已验证**（native 40 项；桌面壳 2.0.25-next）；包级对账**有代码变化**（74 个文件 / 8 个包），契约全部保持 |
| `0.3.0-rc.1` | **0.3.2 四套门已验证**（native 40 项；桌面壳 2.0.27-next）；该版本此前被 `<0.3.0-0` 挡住（`bundle.skipped`），0.3.2 把上界放到 `<0.4.0-0` |
| `0.3.0-rc.2` | **0.3.3 四套门已验证**（native 40 项；桌面壳 2.0.28-next）；对账只有 2 个 `.d.ts` 注释链接变化，运行时 JS 零变化；实机 `plugin.snapshot` 报 active |
| `0.4.0-alpha.1` | 工作树四套门已验证（native 40 项；npm 包通道）；包级对账**有代码变化**（59 个文件 / 12 个包中 8 个有改动），契约全部保持；客户端 Remote 命名空间先取 0.4 的 `remote:<pkg>` 键，再回退 0.3 的 `remote.<pkg>` 键 |
| `0.4.0-rc.1` | **工作树四套门已验证**（native 40 项；桌面壳 0.4.0-rc.1 的 `app.asar`，12 包一致）；相对 alpha.1 仅 2 个运行时 JS 文件变化（`dsh-jobs` / `dsh-agent` 的 `workspace/session-stop` 监听改收 `{ sessionIds }` 与 `session stopped` 原因，本插件不监听该事件），其余为 `lib/types` 重建产物；合同全部保持 |
| `0.3.0` 正式版与其它 0.3.x | 在范围内，但**未经实测**：每出一个新构建都要重跑 40 项门 + 一次真实 `pwsh7_status`。上界按次版本划的理由见 `check-host.mjs` 与经验 01——收紧上界会让每个 DSH 补丁都变成一次静默消失 |
| `0.2.x` 更高补丁 | 范围内；升级后按上面的流程复核 |
| `0.4.x` 其它构建 | 在范围内，但**未经实测**；上界放宽到 `<0.5.0-0` 的依据是 0.4.0-alpha.1 与 0.4.0-rc.1 两次对账 |
| `>= 0.5.0-0` | 不支持；loader 跳过，等新版本适配 |

## 已知限制

- 客户端槽位的**名字、`kind` 与渲染点**已进 native 门（0.2.11 起读
  `dsh-client-ui-plugin-manager/lib/client.js` 的槽位声明）；门的**外观**与真实浏览器行为仍是发布前
  实机检查项；
- Store UI 安装是端到端行为，自动化门只驱动脚本与作业，不点真实 Store；
- 上游内部契约没有兼容承诺：升级失配时优先表现为“工具/页面静默消失”，不会破坏宿主数据。

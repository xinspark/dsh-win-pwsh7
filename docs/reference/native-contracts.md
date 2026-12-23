# Native contracts

This file records the installed-DSH facts `dsh-win-pwsh7` relies on. It is evidence for the
shared-library rule **native first** (`exp-native-first`): read the distribution, cite the symbol,
and re-check after an upgrade. Line numbers belong to the build below; symbols are the durable part.
Public documentation starts at [docs/README.md](../README.md); the upgrade checklist is in
[version compatibility](compatibility.md).

## Baseline

- DSH build: **0.4.0-rc.1** (every package below reports this version). Read from the installed
  desktop shell (DeepSeek Harness 0.4.0-rc.1, `app.asar` 248,395,180 bytes) unpacked into a
  temporary directory; the 12 harness packages are one coherent 0.4.0-rc.1 build.
- Plugin baseline: **0.3.3** worktree (`package.json` `dsh.verifiedAgainst` = **0.4.0-rc.1**),
  with `engines.dsh` at `>=0.2.1-rc.3 <0.5.0-0`. 0.3.3 shipped against **0.3.0-rc.2**; 0.3.2 was
  `0.3.0-rc.1`; 0.3.1 was `0.2.3-alpha.4`;
  0.3.0 removed the UTF-8 console bridge on **0.2.2-rc.5**; 0.2.11 was the probe-cost release on
  **0.2.2-rc.3** and added the three slot checks; 0.2.9 shipped against **0.2.2-rc.1**; 0.2.5 was
  verified against **0.2.1-rc.3 / rc.4**.
- The plugin itself is installed from a tarball; this file is about the **harness**, not the plugin.

### Package-level reconciliation, 0.4.0-alpha.1 → 0.4.0-rc.1

`node tools/reconcile-build.mjs --from 0.4.0-alpha.1` — **code moved**: 2 runtime JS files changed,
`dsh-jobs/lib/index.js` and `dsh-agent/lib/index.js`; everything else is rebuild output. Both edits
are the 0.4.0-alpha.2 `workspace-session-stop-session-ids` guide applied to the harness itself: the
`workspace/session-stop` listener takes `{ sessionIds }` instead of `{ sessionId }`, and the job
kill reason is `session stopped` instead of `session archived`. This plugin listens to neither
event and starts its install job over `jobs.start`; the job handle shape (`append`,
`updateProgress`) is untouched. `dsh-tools` added its compiled `lib/types/*.js` mirrors and
refreshed `lib/types/*.d.ts` and source maps (`lib/index.js` hash unchanged, chunk still
`shared-C64KO75P.js`); `dsh-pwsh-local` and `dsh-subprocess` carry type-declaration edits only.
`dsh-pwsh-sandbox`, `dsh-tool-pwsh`, `dsh-shell`, `dsh-jobs-local`, `dsh-config-editor`,
`dsh-system-prompt` and `dsh-scope` are byte-identical outside `package.json`. The 40-check gate
passes on 0.4.0-rc.1 without touching an assertion. No upgrade guide was published for
0.4.0-rc.1 itself — the newest guides in the package are the alpha.2 set (including
`workspace-session-stop-session-ids`, `ptc-remove-execution-mode`, `cordis-std-timer`,
`agent-loop-create`) and alpha.3's `llm-type-map-declarations`, and none of them names an API this
plugin calls.

### Package-level reconciliation, 0.3.0-rc.2 → 0.4.0-alpha.1

`node tools/reconcile-build.mjs --from 0.3.0-rc.2` — **code moved**: 59 files across 8 of the 12
packages (`dsh-tools`, `dsh-pwsh-sandbox`, `dsh-tool-pwsh`, `dsh-pwsh-local`, `dsh-jobs`,
`dsh-jobs-local`, `dsh-system-prompt`, `dsh-agent`); `dsh-shell`, `dsh-config-editor`,
`dsh-subprocess` and `dsh-scope` are byte-identical, and `dsh-jobs`'s `lib/index.js` hash did not
move either (its change is in `lib/types`). The content-hashed chunk moved again
(`shared-DQyaYz78.js` → `shared-C64KO75P.js`) with no contract broken. The 40-check gate passes on
0.4.0-alpha.1 without touching an assertion.

Upstream breaking changes in this jump, and how they land on this plugin:

- **Associated service keys** now use `:` instead of `.` (`remote.<ns>` → `remote:<ns>`,
  `connection.authentication` → `connection:authentication`, `uiSession.sessionStatus` →
  `uiSession:sessionStatus`). 0.4 still normalises the dot form; a later release drops it. The
  client half asks for `remote:<pkg>` first and falls back to `remote.<pkg>`, so one bundle serves
  0.3 and 0.4 hosts.
- `@deepseek-ai/dsh-agent` no longer exports `agentCarrier`; `Workspace.path` is gone in favour of
  `workspaceRegistry.environments.mainDirectory(...)`; `agent/request-error` became
  `agent/request-finish`. This plugin imports `defineTool` only and touches none of them.
- `ctx.on/once` boolean third argument became `EventOptions`; `JobRegistry` gained `detach()`.
  Neither is called by this plugin.

Contract-table line numbers below were captured on the 0.3.0-rc.2 build and have not been re-cited
for 0.4.0-alpha.1; the symbols are what the gate reads.

### Package-level reconciliation, 0.3.0-rc.1 → 0.3.0-rc.2

`node tools/reconcile-build.mjs --from 0.3.0-rc.1` — **two files differ, and both are type
declarations whose only change is a documentation link inside a comment**:

- `dsh-tools/lib/types/contracts.d.ts`: `.agents/notes/implemented/…` → `.agents/notes/archived/…`
- `dsh-shell/lib/types/types.d.ts`: the timeout-library Agent Note link → `util/timeout/README.md`

No runtime JS changed; ten of the twelve packages are byte-identical, and the
`dsh-pwsh-local` difference is the known channel drift, not a version change. The 40-check gate
passes on rc.2 without touching an assertion, and a live run reports the bundle active
(`plugin.snapshot`: `enabled:true`, `fiberPhase:"active"`). This is a **declaration-only**
baseline bump.

### Package-level reconciliation, 0.2.3-alpha.4 → 0.3.0-rc.1

`node tools/reconcile-build.mjs --from 0.2.3-alpha.4` — **code moved**: 40 files across 6 of the
12 packages (`dsh-tools`, `dsh-pwsh-local`, `dsh-shell`, `dsh-config-editor`, `dsh-system-prompt`,
`dsh-agent`), which is what crossing a minor should look like.

Three findings, in order of how much they matter to a plugin author:

1. **This was a *blocked* upgrade, not a broken one.** `0.3.0-rc.1` fell outside
   `engines.dsh = ">=0.2.1-rc.3 <0.3.0-0"`, so the host skipped the bundle
   (`dsh-app-boot/lib/index.js:9654` throws, `:9663` records it in `skippedBundles`). The profile
   log carries `Plugin dsh-win-pwsh7@0.3.1 is incompatible with dsh 0.3.0-rc.1`. The gate and
   every contract were fine the whole time — which is only knowable because the gate runs
   standalone. The range was widened to `<0.4.0-0` (by the minor rule).
2. **The content-hashed chunk moved again** (`shared-DzeEFgIh.js` → `shared-DQyaYz78.js`) while
   the three guard lines stayed at **1461 / 1477 / 1486** — the same numbers. That is now the
   evidence that a re-split moved no contract, instead of a path to remember.
3. **Reading a JSDoc mention as a call site is a real trap.** See
   [experience 10](../experience/10-提到不等于调用.md): the ordering assertion in 0.3.1 matched
   `lib/index.js`'s prose and passed for the wrong reason.

Upstream breaking changes in this jump: `dsh-tools` renamed `EnvironmentUnsupportedError` /
`EnvironmentUnavailableError` to `HostUnsupportedError` / `HostUnavailableError`, and
`ToolDefinition.environment` → `host`, `ctx.tools.setEnvironments` → `setHosts` — documented
upstream in `dsh/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.md`. This plugin
imports only `defineTool` and mentions none of them. Pure additions worth tracking: `dsh-shell`
and `dsh-pwsh-local` now expose `get program(): ShellProgram` — a public seam for "which
executable a command runs on", and the eventual replacement for the private `pwshPath` getter
this plugin reads.

### Package-level reconciliation, 0.2.2-rc.5 → 0.2.3-alpha.4

`node tools/reconcile-build.mjs --from 0.2.2-rc.5` — **code moved**: 74 files differ across 8 of
the 12 packages, which is what a minor release should look like. Nothing in the contract set
broke; the table below records the new build.

The finding worth carrying forward is about **file names**, not symbols. `dsh-tools` now ships its
pipeline in `lib/shared-DzeEFgIh.js` — a name derived from a content hash, therefore different on
every build — with `lib/pipeline.js` reduced to a 357-byte re-export. A gate that reads a
remembered path reports that as a broken contract. `tools/check-native-contracts.mjs` now
discovers `lib/**/*.js` and matches the symbols inside, which is the only form that survives both
a re-split and a re-hash (see [experience 09](../experience/09-文件名带哈希.md)).

### Package-level reconciliation, 0.2.2-rc.3 → 0.2.2-rc.5

`node tools/reconcile-build.mjs --from 0.2.2-rc.3` — **zero migration**. All twelve packages are
byte-identical between the two published builds once `package.json` is excluded (the version field
is the only thing that changes there). The contracts below therefore did not move; the gate's 41
checks pass on rc.5 without a single assertion change.

Two measurement rules earned their place here, and both are now built into the tool:

1. **Compare tarball to tarball.** The desktop shell carries its own copy of each package inside
   `app.asar`, and that copy is **not** byte-identical to the published tarball of the same version:
   `dsh-pwsh-local/lib/index.js` in the archive is 17,001 bytes with `PYTHONIOENCODING: "utf-8"` in
   `ENV_OVERRIDES`, while both rc.3 and rc.5 tarballs ship 16,816 bytes without it. Comparing the
   installed copy against the *previous* version's tarball reports that pre-existing channel drift as
   a version change — a false positive that would have justified a pointless migration.
2. **File counts and byte totals are not evidence.** The archive drops `lib/types/**` (`dsh-tools`:
   36 files here vs 66 in the tarball) and inlines nested dependencies (`dsh-config-editor` carries
   its own `node_modules/js-yaml`, 203 files vs 18). Only files **both** sides ship can be compared,
   and only byte equality answers "unchanged".

### Package-level reconciliation, 0.2.2-rc.1 → 0.2.2-rc.3

The package subtrees now include source and README files, so file counts and bytes are not
comparable with the rc.1 table; hashes are:

- `dsh-pwsh-local`, `dsh-pwsh-sandbox`, `dsh-shell`, `dsh-config-editor` and `dsh-scope` keep the
  same `lib/index.js` hash. The executor, sandbox subclass, `ctx.shell` service, config editor and
  scope contracts are unchanged.
- `dsh-tools`, `dsh-tool-pwsh`, `dsh-jobs`, `dsh-jobs-local`, `dsh-system-prompt`,
  `dsh-subprocess` and `dsh-agent` changed, but every asserted symbol still passes (38 at the rc.3
  re-check, 41 after 0.2.11 added the slot checks);
  the contract rows below point at the rc.3 lines.
- `dsh-pwsh-local` still pins only the .NET output encoding — **no `chcp`**, so the console code
  page is still 936 on a zh-CN machine. (At rc.3 that kept the transitional UTF-8 bridge; 0.3.0
  removed the bridge after measuring that this preamble alone is enough — see the rc.3 → rc.5
  section above.)
- `dsh-shell/lib/index.js` still exports the `ShellExecutor` service registered as `ctx.shell`
  (`:83`); the pwsh executor still subclasses it.

File counts and bytes are the package subtree of the installed package (0.4.0-rc.1: npm tarball;
earlier baselines: npm tarball from 0.4.0-alpha.1 on, `app.asar` before that); `lib/index.js
sha256` is the first 16 hex characters of the file the contract was read from. Recompute them on
the next upgrade instead of trusting this table. For the rc.1 → rc.2 step only `dsh-tools` and
`dsh-shell` changed (two `.d.ts` comments, no code); the rc.2 → 0.4.0-alpha.1 and alpha.1 → rc.1
steps are recorded in the delta sections above.

| Package | Version | Files / bytes | `lib/index.js` sha256(16) |
|---|---|---|---|
| dsh-tools | 0.4.0-rc.1 | 91 / 762,031 | `eb3d4e10ef64681b` |
| dsh-pwsh-sandbox | 0.4.0-rc.1 | 22 / 63,844 | `13a73e882f8b56d4` |
| dsh-tool-pwsh | 0.4.0-rc.1 | 26 / 156,658 | `41c4f4fedef156be` |
| dsh-pwsh-local | 0.4.0-rc.1 | 22 / 93,938 | `b43f225ae48aac90` |
| dsh-shell | 0.4.0-rc.1 | 18 / 71,096 | `258ec42b4392ba14` |
| dsh-jobs | 0.4.0-rc.1 | 36 / 115,113 | `2d97e4026cd27fcd` |
| dsh-jobs-local | 0.4.0-rc.1 | 30 / 155,050 | `e1de4b5ad353cc5a` |
| dsh-config-editor | 0.4.0-rc.1 | 18 / 77,256 | `344dc25df017178e` |
| dsh-system-prompt | 0.4.0-rc.1 | 26 / 191,116 | `556fe17b5079a1b2` |
| dsh-subprocess | 0.4.0-rc.1 | 23 / 101,112 | `04ae23eb9704bb8b` |
| dsh-agent | 0.4.0-rc.1 | 54 / 305,164 | `e233ddc25a2a04da` |
| dsh-scope | 0.4.0-rc.1 | 14 / 66,454 | `2829df71d76e0894` |

`dsh-tools/lib/pipeline.js` has been a 357-byte re-export since 0.2.3-alpha.4; the implementation
lives in `lib/shared-<content hash>.js` (`shared-C64KO75P.js` as of 0.4.0-rc.1). The contract
below cites symbols — never a file name and never a hash.

## Contracts the plugin relies on

| Fact | Symbol and evidence | Behavior verified | Used by |
|---|---|---|---|
| The `pwsh` tool is registered under that exact name and executes through `ctx.shell` | `dsh-tool-pwsh/lib/index.js:490-491` `defineTool({ name: "pwsh" })`; `:653` `execute`; `:674/685/697` `ctx.shell.resolve`; `:703` `ctx.shell.execute`; exports `name = "tool-pwsh"`, `inject` includes `tools`, `shell`, `systemPrompt` | A global guard on `exec.name === "pwsh"` sees the call; the path the tool spawns is the executor's resolved path | gate |
| The exact executable the pwsh tool will spawn | `dsh-pwsh-local/lib/index.js:157-163` `PwshLocalExecutor.pwshPath` getter; `:200-207` `argv()` uses it; `dsh-pwsh-sandbox/lib/index.js:118` `SandboxPwshExecutor extends PwshLocalExecutor`; `dsh-shell/lib/index.js:83` the `ShellExecutor` service registered as `ctx.shell` | `ctx.get('shell').pwshPath` is the live resolved path; reading the getter re-resolves when the declared config changes | gate / report |
| The executor caches the resolved path | `dsh-pwsh-local/lib/index.js` fields `declaredPwshPath` / `resolvedPwshPath`; getter only re-resolves when the declared value differs | An install performed while the host runs leaves the cached 5.1 path; writing a sentinel into `declaredPwshPath` forces the same getter to re-run the resolver. Feature-detected; without the fields the report prints pin + reload | install / status |
| A configured `pwshPath` is trusted as-is | `dsh-pwsh-local/lib/index.js:59-65` `resolvePwshPath`: a non-empty configured value is returned before any existence check | A pin pointing at a missing file fails at spawn; there is no fallback to 5.1 | config guidance |
| Default resolution order | `dsh-pwsh-local/lib/index.js:23-34` `candidatePwshPaths`; `:42-49` `candidateExists` | `%ProgramFiles%\PowerShell\7\pwsh.exe` → every PATH entry → `%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe`; a file or a reparse point qualifies | detection |
| Guards are global, synchronous, monotonic, and deny with a reason | `dsh-tools/lib/index.js:649` `guard`; `:657` `checkGuards` returns the first denial reason (0.2.1 exposed it as `guardReason`; 0.2.2 renamed it and removed `ToolRuntime.prepareExecution`); `:453-467` `restrict` requires an agent scope; `dsh-tools/lib/pipeline.js:402` reads the guards, `:404-418` materializes `content: [{type: "text", text: \`Error: <reason>\`}]`, `isError: true`, `error.message = reason` | A plain-context guard covers every agent; no later guard can force-allow; the model sees the reason as the tool error | gate |
| `tools/pre-execute` runs before guards | `dsh-tools/lib/pipeline.js:386` waterfall, then `:402` `checkGuards` | An async listener can refresh the gate for `pwsh` before the synchronous guard reads it | gate freshness |
| The install job handle exposes `append` and `updateProgress` | `dsh-jobs-local/lib/index.js:436-442`: `start` builds `handle = { append, updateProgress }`, calls `spec.run(handle)` | The existing install job spec is compatible; `jobs.start` requires a job controller for the owner | install job |
| `configEditor.entries()` only exposes `include`-owned rows | `dsh-config-editor/lib/index.js:31` filters `entry.parent.tree.ctx.fiber.entry?.id === "include"`; `:69` `edit` writes the profile patch | A Desktop-generated live executor row may not be addressable; scanning rows is not a reliable "what runs" source | report / config guidance |
| The pwsh prompt section has a stable placement | `dsh-system-prompt/lib/index.js:18` `TOOL_PWSH: 1010`; `:264` `SystemPrompt.getSectionOrder` | `getSectionOrder('TOOL_PWSH')` is the right anchor for `tool:pwsh-runtime` | prompt |
| Client slots used by the page still exist | `dsh-client-ui-plugin-manager/lib/client.js`: the `children` map of the `main` slot registration declares `"plugins.row.config":{kind:\`keyed\`,scope:\`root\`}` and `"plugins.detail.section":{kind:\`list\`,scope:\`root\`}`; two `renderSlot(\`plugins.row.config\`,{view:\`page\`,form},{entryKey:key})` / `renderSlot(\`plugins.detail.section\`,{subject})` call sites render them | The detail page, the configure section and the star section keep rendering; a renamed or re-kinded slot drops them **silently**, which is why `check-native-contracts` now asserts the declaration, the kind and the render site | client |

## Findings that changed the plan

1. **The gate reads `ctx.shell.pwshPath`, not a reconstruction from `configEditor.entries()`.**
   The executor itself resolves the path; `dsh-tool-pwsh` then uses `ctx.shell`. Reconstructing from
   rows misses the Desktop-generated live row and can disagree with the tool.
2. **`pwshPath` is a `PwshLocalExecutor` getter, not part of the `ShellExecutor` abstract type.**
   The plugin must feature-detect it and fall back to `shell.config.pwshPath.get()` +
   `resolvePwshPath()`, then to the default resolver. `check-native-contracts.mjs` guards the getter.
3. **`restrict` is the wrong mechanism for this requirement.** It requires an agent scope and hides
   the tool; the chosen behavior is call-time denial, which is `guard`.
4. **Config guidance is copy-paste, not a write.** `ConfigEditor.edit` exists, but the plugin must not
   write `pwshPath` or the user's profile patch; the current value is used only to render the patch.
5. **The prompt section order is 1010, not a guessed value.** Use `getSectionOrder('TOOL_PWSH')`.
6. **The executor's path cache needs a nudge after an install.** `pwsh7_status` must not call a
   cached 5.1 executor "native" just because the standalone resolver now finds a Store alias; the
   install and status paths force the getter to re-resolve, and fall back to pin + reload when the
   cache fields are absent.

## Re-verification

```powershell
$env:DSH_APP_DIR = 'E:\FXS\APP\DSH NEXT\resources\app.asar'   # install root, resources/app, or app.asar
node tools/reconcile-build.mjs --from <previous build>             # how much moved: tarball vs tarball
node tools/check-native-contracts.mjs                              # do the contracts still behave
```

On an upgrade: run the reconciliation first (it says whether the baseline bump is a declaration or a
migration), then the gate, then recompute the package table, and update the baseline only after the
gate is green. Do not claim a build is verified against a DSH version the gate has not seen.

## Known limits

- The rc.1 → rc.3, rc.3 → rc.5, rc.5 → alpha.4, alpha.4 → 0.3.0-rc.1, 0.3.0-rc.2 → 0.4.0-alpha.1
  and 0.4.0-alpha.1 → 0.4.0-rc.1 snapshots live in this file (the delta sections above).
  Older tables live in git history; capture the current table before the next baseline jump.
- The client slot names are checked against the live page, not by this gate; the client half's own
  gate covers its registrations. A slot rename remains a release-time inspection item.
- `engines.dsh` is a second gate on the same upgrade: the loader **skips a bundle whose range the
  running build does not satisfy, and prints nothing**. `tools/check-host.mjs` asserts the range
  ends at the next minor (`<X.<minor+1>.0-0`), because a bound on the next patch's prerelease
  silently uninstalls the plugin after every DSH patch release.

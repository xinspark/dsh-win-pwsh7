# Changelog

## Unreleased — DSH 0.4.0-rc.1

- **`engines.dsh` is now `>=0.2.1-rc.3 <0.5.0-0`.** `0.4.0-rc.1` falls outside the old
  `<0.4.0-0` bound, so the loader skipped the bundle; the bound follows the minor line, as
  `check-host.mjs` requires. `dsh.verifiedAgainst` is now `0.4.0-rc.1` (the installed desktop
  shell 0.4.0-rc.1, `app.asar` 248,395,180 bytes; its 12 harness packages are one coherent
  0.4.0-rc.1 build).
- **Client: the Remote namespace key follows DSH 0.4.** 0.4 names associated services with `:`
  (`remote:<pkg>`) instead of `.` (`remote.<pkg>`); the dot form is still normalised today and
  will be dropped later. The client half asks for `remote:dsh-win-pwsh7` first and falls back to
  the dot key, so one bundle serves both 0.3 and 0.4 hosts. `check-client` now exercises the
  colon key and adds a fallback check for the dot key.
- **Measured: alpha.1 → rc.1 moved two runtime files, contracts intact.**
  `node tools/reconcile-build.mjs --from 0.4.0-alpha.1` reports 2 runtime JS files changed:
  `dsh-jobs/lib/index.js` and `dsh-agent/lib/index.js` only switch the `workspace/session-stop`
  listener to the 0.4.0-alpha.2 `{ sessionIds }` request and the `session stopped` kill reason;
  this plugin listens to neither event and starts its install job over `jobs.start` unchanged.
  The rest is rebuild output (`lib/types/*.js` added, `lib/types/*.d.ts` and `.map` refreshed);
  `dsh-tools` keeps its `shared-C64KO75P.js` chunk. From the 0.3.0-rc.2 baseline,
  `--from 0.3.0-rc.2` reports 145 changed files across the same 8 packages
  (`shared-DQyaYz78.js` → `shared-C64KO75P.js`), and the 40-check native gate stays green
  without touching an assertion. None of the 0.4 breaking changes (`agentCarrier` removal,
  `Workspace.path`, `agent/request-error`, `ctx.on` options) is used by this plugin.
- **Verified.** Four gates green on 0.4.0-rc.1 (host, client, native 40, docs 26), read from the
  desktop shell's `app.asar`.

## 0.3.3 — re-verified on DSH 0.3.0-rc.2 (declaration only)

- **No runtime code changed.** The instance moved from harness `0.3.0-rc.1` (desktop shell
  2.0.27-next) to **`0.3.0-rc.2`** (shell **2.0.28-next**, `app.asar` 380,512,227 bytes).
  `dsh.verifiedAgainst` is now `0.3.0-rc.2`; `engines.dsh` stays `>=0.2.1-rc.3 <0.4.0-0`,
  which covers the build.
- **Measured: only two type-comment links moved.** `node tools/reconcile-build.mjs --from
  0.3.0-rc.1` reports two files, both `.d.ts` comments whose documentation link changed path
  (`implemented/` → `archived/`; Agent Note → `util/timeout/README.md`); no runtime JS changed,
  and ten of twelve packages are byte-identical.
- **Verified.** Four gates green on the new build (host, client, native 40, docs 26); the
  running instance logs no `bundle.skipped` and `plugin.snapshot` reports
  `enabled:true / fiberPhase:"active"`; live check: `chcp` 936, `pwsh` 7.6.9 with `&&` chain,
  the four nested-Chinese cases, and `pwsh7_status` reporting the Store family alias.
- **Stale docs corrected in passing:** README.md / README.en.md still advertised the
  `0.2.2-rc.5` baseline and `<0.3.0-0` range, and `compatibility.md` still listed `>=0.3.0-0`
  as unsupported — all now consistent with the 0.3.2 range change.

## 0.3.2 — the gate proved a comment, and `engines.dsh` had to move

- **Breaking for the range, not the code: `engines.dsh` is now `>=0.2.1-rc.3 <0.4.0-0`.** The
  instance moved from `0.2.3-alpha.4` to **`0.3.0-rc.1`**, which fell outside the old
  `<0.3.0-0` bound. The host did exactly what that bound asks for: `bundle.skipped`, with
  `Plugin dsh-win-pwsh7@0.3.1 is incompatible with dsh 0.3.0-rc.1` in the profile log — the two
  tools, the gate, the plugin page and the Remote endpoint were all absent. The first draft of
  this release used `<0.3.1-0` ("cover only what was measured") and the host gate rejected it:
  `check-host.mjs` pins the bound to the next **minor**, because a tight bound turns every DSH
  patch into another silent disappearance — the exact failure 0.2.5 shipped with (experience 01).
  The unmeasured surface is protected by the **gate**, not by the bound: the private fields this
  plugin refreshes (`declaredPwshPath` / `resolvedPwshPath`), the `pwshPath` getter, the two slot
  names and the row-config key are all asserted there, so a future build that moves them surfaces
  as a red gate instead of a broken user.
- **The ordering gate was passing for the wrong reason.** 0.3.1 replaced the remembered file list
  with a `lib/**/*.js` scan, but `pipelineFile()` returned the first file that **mentions**
  `tools/pre-execute` — and `lib/index.js` has a JSDoc line saying
  `fails as UNKNOWN_TOOL before tools/pre-execute`. So the assertion compared a comment offset
  against a method definition and went green, while the real ordering evidence sat in the
  content-hashed chunk. It now demands an actual
  `waterfall(<carrier>, "tools/pre-execute", …)` **call**, and reads the guard through
  `\.checkGuards\(` so a definition cannot stand in for a call. Two negative controls prove it:
  a criterion that never matches goes red on the missing waterfall, and reverting **only**
  `pipelineFile` to the loose form goes red on `checkGuards left the file that evaluates the
  waterfall` — the two edits only work together.
- **Verified on the new build.** Native gate **40/40** on `0.3.0-rc.1`; the guard triple sits at
  `shared-DQyaYz78.js:1461 / 1477 / 1486` — the same line numbers as the previous chunk, so the
  re-split moved no contract. `ENCODING_PREAMBLE` unchanged (the 0.3.0 bridge removal still
  holds), the executor's `get pwshPath()` / `declaredPwshPath` / `resolvedPwshPath` all present,
  and both client slots still declared and rendered.
- **Upstream breaking changes that do not touch this plugin.** `dsh-tools` renamed
  `EnvironmentUnsupportedError` / `EnvironmentUnavailableError` to `Host*` and
  `ToolDefinition.environment` to `host` (recorded upstream in
  `dsh/docs/upgrade-guide/v0.2.3-alpha.4/exec-host-rename/guide.md`); the plugin imports only
  `defineTool` and never mentions either name. The 0.3.0 line's only registered breaking change is
  the removal of `dsh-client-ui-rewind`.
- **What `<0.4.0-0` deliberately accepts.** It admits `0.3.0` final and any later `0.3.x`, none of
  which has been measured. The trade is explicit: a tight bound guarantees a user-visible
  disappearance on every DSH patch, whereas a loose bound risks a *silent* misbehaviour in a build
  nobody exercised — and those are precisely the things the native gate asserts against. The
  standing rule is unchanged: after **any** DSH update, run the 40-check gate and one real
  `pwsh7_status` call before trusting the range.

## 0.3.1 — re-verified on DSH 0.2.3-alpha.4, and the gate stops remembering file names

- **The native gate discovers its sources instead of remembering them.** 0.2.3-alpha.4 moved the
  tool pipeline into `dsh-tools/lib/shared-DzeEFgIh.js` — a **content-hashed** file name that is
  different on every upstream build — leaving `lib/pipeline.js` as a 357-byte re-export. The gate
  still read a fixed `['lib/index.js', 'lib/pipeline.js']`, so it reported the guard contract as
  broken while the contract (`tools/pre-execute` → `checkGuards` → `Error: ${denialReason}`) was
  intact in the split file. It now scans every `.js` under the package's `lib/`, and the ordering
  assertion fails with an explicit message if the waterfall and the guard reader ever land in
  different files. The judgement itself did not move: same symbols, same order, wider evidence.
- **Baseline moved to DSH 0.2.3-alpha.4** (desktop shell 2.0.25-next, `app.asar` 365,931,474
  bytes). `dsh.verifiedAgainst` is now `0.2.3-alpha.4`; `engines.dsh` stays
  `>=0.2.1-rc.3 <0.3.0-0`, which covers the build — the plugin loaded on it unmodified.
- **Measured, not assumed.** `node tools/reconcile-build.mjs --from 0.2.2-rc.5` reports 74 changed
  files across 8 of the 12 packages: a minor release that really moved code. Every contract the
  plugin leans on still holds — `ENCODING_PREAMBLE` unchanged, the executor's `declaredPwshPath`
  / `resolvedPwshPath` cache and `get pwshPath()` present, `TOOL_PWSH` still 1010, the tool still
  registered as `pwsh`.
- **No plugin runtime code changed.** Four gates green on the new build (host, client, native 40,
  docs 24). Live check on the running instance: `chcp` reports 936 (the bridge has been gone since
  0.3.0), a nested `powershell` prints Chinese correctly, `pwsh7_status` reports the Store family
  alias with nothing to configure.

## 0.3.0 — the UTF-8 console bridge is gone

- **Breaking: `Config.utf8Console` is removed**, together with `lib/utf8-console-bridge.js`,
  `tools/check-utf8-bridge.mjs` and `tools/utf8-removal.mjs`, and their lines in the `check` chain.
  A profile patch that still sets the key now reports an unknown config key — delete that line.
- **Why it went: the Host's own preamble was already enough.** Measured on DSH 0.2.2-rc.5 with the
  layer disabled **and the instance restarted** (`chcp` reports 936), four cases print Chinese
  correctly: `powershell -Command`, an ASCII-only script building the sample from `[char]` through
  `powershell -File`, a UTF-8 script **with BOM** through `powershell -File`, and both of those
  through a nested `pwsh -File`. The isolating experiment runs a control **without**
  `ENCODING_PREAMBLE` first — it mangles the sample — and only then with it; an experiment that
  cannot reproduce the defect does not get to report success.
- **The 0.2.5 root-cause note was half wrong, and that is now recorded.** The nested process does
  emit GBK under code page 936, but the outer pwsh decodes it through `[Console]::OutputEncoding`
  and re-encodes to UTF-8, so the collector never saw the bad bytes once the preamble was in place.
  `docs/experience/04` keeps both the original reasoning and the evidence that retired it.
- **A neighbouring problem is not ours**: a UTF-8 `.ps1` **without** a BOM is read as 936 by
  Windows PowerShell 5.1 and its Chinese turns into mojibake (`宓屽涓枃娴嬭瘯`). Write the script
  with a BOM (`-Encoding utf8BOM`) or stay on pwsh 7.
- **Baseline moved to DSH 0.2.2-rc.5** (desktop shell 2.0.24-next); `dsh.verifiedAgainst` is now
  `0.2.2-rc.5` and `engines.dsh` stays `>=0.2.1-rc.3 <0.3.0-0`, which already covers the build.
- **Zero migration, measured.** `tools/reconcile-build.mjs` compares the twelve packages this plugin
  depends on across two published builds: every file both tarballs ship is byte-identical, with
  `package.json` the only difference. The archive itself did change (273,810,296 → 273,991,626
  bytes) while none of the packages did — size is not evidence.
- **The first version of that tool reported a false change**, which is why it now ships with a rule
  instead of a table. The shell carries its own copy of each package inside `app.asar`, and that copy
  is not byte-identical to the published tarball of the same version: `dsh-pwsh-local/lib/index.js`
  in the archive is 17,001 bytes with `PYTHONIOENCODING: "utf-8"`, while **both** rc.3 and rc.5
  tarballs ship 16,816 bytes without it. Comparing the installed copy against the previous version's
  tarball reported that pre-existing **channel drift** as a version change. The tool now compares
  tarball to tarball (which decides the verdict) and prints channel drift separately as known noise.
- **Two measurement rules are now written down** in `docs/reference/native-contracts.md`: only files
  both channels ship can be compared, and only bytes answer "unchanged" — file counts and byte totals
  are packaging artefacts (the archive drops `lib/types/**`: `dsh-tools` is 36 files there vs 66 in
  the tarball; it inlines dependencies: `dsh-config-editor` is 203 vs 18).
- **Not gated, deliberately.** `tools/reconcile-build.mjs` needs the network, so it stays out of
  `npm run check`; `npm run check:reconcile` runs it by hand.
- **The removal criterion was an experiment, not a constant read.** The interim version of
  `tools/utf8-removal.mjs` gained a `--cp936` mode: force code page 936, inject the installed
  `ENCODING_PREAMBLE` in the host's order, print Chinese through a nested `powershell`, decode raw
  stdout as UTF-8 — the collector's path — with a control run **without** the preamble first. On
  pwsh 7.6.9 the control mangled the sample (`c7b6cc…`) and the preamble run returned the sample
  intact, which is what pointed at the bridge being redundant before the live check confirmed it.
  The tool was deleted with the bridge; the reasoning survives in `docs/experience/04`.
- **Verified locally:** four gates green on DSH 0.2.2-rc.5 (host 2 tools / 1 prompt section, client
  3 contributions / 8 dictionaries, native 40 checks on 12 coherent packages, 24 documents); live
  check on the restarted instance with the bridge off — `chcp` reports 936, `pwsh` runs 7.6.9,
  `echo a && echo b` chains, and all four nested-Chinese cases print correctly; `pwsh7_status`
  reports the Store family alias with nothing to configure.

## 0.2.11 — one probe per executable, and two judgements that used to need a human

- **A reading cycle probes each executable once.** `overridePath`, an executor row and
  `ctx.shell.pwshPath` routinely name the same file, and each reading probed it independently: one
  `pwsh7_status` call started **three** identical `pwsh -EncodedCommand` processes, and so did one
  gate refresh. `createProbeCache()` memoizes *the promise* for the duration of one cycle and the
  cycle only — no TTL, so nothing can go stale across the 60-second gate refresh (a timed cache is
  exactly what would hand a just-installed runtime's predecessor back to the gate). The install
  polling loop (`awaitRuntime`) deliberately keeps a fresh cycle per attempt.
- **The client slot map is a gate, not a release-time eyeball.** The native gate now reads
  `dsh-client-ui-plugin-manager/lib/client.js` from the installed build and asserts that
  `plugins.row.config` is still declared `keyed`, `plugins.detail.section` still `list`, that both
  are still *rendered* (`{view:"page",form}` / `{subject}`), and that the row-config entry key is
  still `<package>#<row id>`. A renamed or re-kinded slot costs this plugin its whole page
  **silently** — no error, nothing rendered — which is why it belongs in a gate.
- **The UTF-8 bridge removal is now mechanical.** `tools/utf8-removal.mjs` reads
  `ENCODING_PREAMBLE` and prints a verdict: exit 1 the moment upstream pins the console code page
  (with the six-step deletion contract), 0 while the bridge is still needed, 2 when it cannot tell.
  `--verify` is the README acceptance criterion as a command: it fails while any reference to the
  bridge remains, so the 0.3.0 deletion has an executable finish line. It also reports the second
  README criterion (a real CP936 console) as not decidable offline instead of guessing.
- **Two gates grew, none changed meaning.** Host gate: two new checks count probes per status call
  and per gate refresh. Native gate: **38 → 41** checks. Client, UTF-8 and docs gates unchanged.
- **Verified locally:** five gates green on DSH 0.2.2-rc.3 (host 2 tools / 1 prompt section,
  client 3 contributions / 8 dictionaries, UTF-8 bridge paths, native 41 checks, 22 documents).
  The probe-cost checks were red first (3 probes each) and green after the memo.

## 0.2.10 — re-verified on DSH 0.2.2-rc.3

- **No runtime code changed.** This is a baseline release after the local DSH-NEXT update to
  harness **0.2.2-rc.3** and desktop shell **2.0.23-next**. `dsh.verifiedAgainst` is now
  `0.2.2-rc.3`; `engines.dsh` stays `>=0.2.1-rc.3 <0.3.0-0`, which already covers the build.
- **All five gates pass on the new build:** host 2 tools / 1 prompt section, client 3 contributions
  / 8 dictionaries, UTF-8 bridge paths, native **38 checks**, 22 documents.
- **Native package table recomputed.** `dsh-pwsh-local`, `dsh-pwsh-sandbox`, `dsh-shell`,
  `dsh-config-editor` and `dsh-scope` keep their `lib/index.js` hashes; `dsh-tools`,
  `dsh-tool-pwsh`, `dsh-jobs`, `dsh-jobs-local`, `dsh-system-prompt`, `dsh-subprocess` and
  `dsh-agent` changed, but every asserted symbol still passes. `dsh-pwsh-local` still pins only
  the .NET output encoding (no `chcp`), so the UTF-8 console bridge remains necessary.
- **Live instance:** 0.2.10 is installed in the profile; `pwsh7_status` resolves PowerShell 7.6.9,
  the plugin page slots remain active, and the tool surface is unchanged (`pwsh` + `ops_bash`).

## 0.2.9 — a native file picker beside the PowerShell path

- **The `overridePath` field now has a "选择..." button.** It opens a hidden
  `<input type="file" accept=".exe">`; on Desktop the official preload bridge
  `__DSH_HOST_PATHS__.pathFor(file)` resolves the selected `pwsh.exe` to an absolute path and fills
  the draft. Ordinary browsers without that bridge get a localized "type the path instead" note;
  cancelling changes nothing. No Host dialog, Remote endpoint or profile write was added.
- **Eight dictionaries gained three keys** (`choose_path`, `picker_unavailable`, `picker_failed`).
  The client gate asserts the path row, the button label, the hidden input and its `accept`, the
  bridge call, and the existing key/placeholder/CJK rules.
- **Verified locally:** five gates green on DSH 0.2.2-rc.1 (host 2 tools / 1 prompt section, client
  3 contributions / 8 dictionaries, UTF-8 bridge paths, native 38 checks, 22 documents).

## 0.2.8 — the dsh-ops compatibility bridge is gone

- **dsh-ops now owns coexistence.** dsh-ops 0.5.0 added its native "dsh-win-pwsh7 link": when it
  detects this plugin it keeps the host `pwsh` visible so the plugin can manage its version, while
  `ops_bash` stays published and the preset switches hide the official file tools dsh-ops replaces.
  The link lives on the dsh-ops page, is order-independent, and needs no profile edit from this
  plugin. This closes issue #2.
- **Removed the bridge end to end.** Deleted `lib/dsh-ops-bridge.js`; dropped
  `ensureDshOpsCompat` / `mountDshOpsBridge` / `removeDshOpsCompatPatch`, `Config.dshOpsCompat`, the
  client coexistence switch and its sixteen dictionary entries, and the `dsh-ops-compat` row in
  `cordis.patch.yml`. The host gate's bridge/profile-patch tests became one static gate asserting
  the files, config key, patch row and module never come back; the client gate now renders one
  configuration card instead of two.
- **No more profile writes or tool masking.** The plugin no longer writes a profile patch, no longer
  hides official `read` / `glob` / `grep` / `bash` / `pwsh_persistent`, and no longer depends on
  `pluginManager`, `agents` or `tools.restrict` for coexistence.
- **Upgrade note.** dsh-ops **0.5.0+** is required for `pwsh` + `ops_bash` coexistence. If an older
  version left a `# dsh-win-pwsh7: ... (managed)` block in the profile patch, delete that block
  after upgrading; the new version neither owns nor rewrites it.
- **Verified locally:** five gates green on DSH 0.2.2-rc.1 (host 2 tools / 1 prompt section with
  the removal gate, client 3 contributions with eight dictionaries, UTF-8 bridge paths, native 38
  checks, 22 documents).
- **Verified live:** the instance runs 0.2.8 on port 53418; its 88-tool surface keeps `pwsh` and
  `ops_bash` and has no `read` / `glob` / `grep` / `bash` / `pwsh_persistent`; the Slots order is
  diagnostics(50) → star(80) → market source(90). npm reports `latest = 0.2.8`, 26 files and SLSA
  provenance at `gitHead = 4d58fff`.

## 0.2.7 — documentation split, star line and eight official languages

- **Public/private documentation split.** `docs/` is now the public library — navigation, design,
  configuration, troubleshooting, assembly contract, native contracts, version compatibility,
  acceptance record and project experience. `docs-private/` is the private library: only its README
  is tracked, everything else is ignored by `.gitignore`. `docs/native-contracts.md` moved to
  `docs/reference/native-contracts.md`.
- **Maintainer-facing files.** Added `MAINTAINING.md` (release / approval / DSH-upgrade rules),
  `CONTRIBUTING.md`, `SECURITY.md`, `.editorconfig`, `tools/check-docs.mjs`, and
  `.github/workflows/ci.yml`. The docs gate is part of `npm run check` and of the publish workflow.
  The native gate gained one check that intentionally turns red when upstream pins the console code
  page itself — that is the signal to remove the UTF-8 console bridge.
- **Star line on the plugin detail page.** It is now its own `plugins.detail.section` entry
  (`dsh-win-pwsh7.star`, order 80) with a localized `⭐ …` line (`star` in every dictionary,
  `.dw7-star-line`); it self-filters on `subject.pkg.name`, renders null on other pages, and sits
  before the market source row (order 90) that draws the footer's "view repository" action. It adds
  no repository link. The client gate asserts the id/order/locale, the self-filtering, the injected
  translator fallback, and that the line did not stay in the configuration or diagnostics cards. Its
  registration is isolated: a host that rejects the extra section only loses the line, never the
  settings card or the status section.
- **Eight official DSH languages.** The client half now registers `zh` / `en` / `ja` / `de` / `es` /
  `fr` / `pt` / `ru` dictionaries with an identical key set, and `locale/*.json` carries the package
  title/description in each language. Chinese and English are hand-written; the other six are
  machine translation (lightly proofread). `locale/*.json` is read at Host boot, so changing the
  package title/description needs a DSH restart; the UI dictionaries follow a page refresh. The
  client gate now enforces key parity, non-empty values, no CJK in non-Chinese dictionaries, and all
  eight locale metas.
- **No runtime behavior changed.** Detection, gate, install, dsh-ops coexistence and the UTF-8
  bridge are untouched; the host gate still reports the same two tools and one prompt section.
- **Verified locally:** five gates green on DSH 0.2.2-rc.1 (host 2 tools / 1 prompt section,
  client 3 contributions with eight locale dictionaries, utf8 bridge paths, native 38 checks,
  22 documents). The plugin is active on the live instance, and its Slots list shows
  diagnostics(50) → star(80) → market source(90).

## 0.2.6 — loads on DSH 0.2.2-rc.1 again

- **The plugin had gone silently inert on the 0.2.2 desktop build.** 0.2.5 declared
  `engines.dsh: ">=0.2.1-rc.3 <0.2.2-0"`. The loader skips a bundle whose range the running build
  does not satisfy, prints nothing, and reports it only as an entry in `skippedBundles`, so on
  DSH 0.2.2-rc.1 both tools, the guard, the page and the UTF-8 console bridge were absent. The
  only visible trace was `patch: entry "win-pwsh7" not found` on every recomposition, because the
  bundle patch that inserts that row never applied.
- `engines.dsh` is now `>=0.2.1-rc.3 <0.3.0-0` and `dsh.verifiedAgainst` is `0.2.2-rc.1`. The
  upper bound follows the **minor** line: DSH ships fixes as prereleases of the next patch, so a
  bound on the next patch's prerelease is a bound on "the next DSH update".
- `tools/check-host.mjs` now fails when the range ends at a patch prerelease
  (`<X.Y.Z-0`) instead of `<X.<minor+1>.0-0`; the check was mutation-tested by restoring the old
  range (red) and putting the new one back (green).
- `tools/check-native-contracts.mjs` follows the 0.2.2 split of `dsh-tools`: it accepts
  `checkGuards` (0.2.2) or `guardReason` (0.2.1), reads the `Error: <reason>` materialization from
  `lib/pipeline.js` when that file exists, asserts the pre-execute waterfall still runs **before**
  the guards, and drops `ToolRuntime.prepareExecution` (removed upstream; this plugin never used it).
  Green on 0.2.2-rc.1 in 37 checks.
- `docs/native-contracts.md` records the new baseline, the per-package delta from 0.2.1-rc.4 and
  the new guard symbols. `dsh-tool-pwsh` is byte-identical; `dsh-pwsh-local` only adds
  `PYTHONIOENCODING: utf-8`, so `ENCODING_PREAMBLE` still carries no `chcp` and the UTF-8 bridge
  stays.
- No tool, prompt, install, gate or page behavior changed.

## 0.2.5 — transitional Windows UTF-8 console bridge

- Added `lib/utf8-console-bridge.js`, a removable layer that wraps the same `ctx.shell.execute`
  the `pwsh` tool uses and prefixes Windows commands with `chcp.com 65001 > $null;`. A nested
  `pwsh -File` / `powershell -File` otherwise inherits the console code page (936 on a Simplified
  Chinese machine) and emits GBK, which the Host collector decodes as UTF-8 and renders as U+FFFD.
- `utf8Console` (default `true`) gates the layer. It fails open when the shell service, the
  executor shape or the config reader is unavailable, and restores the original executor when the
  plugin unloads. No tool, prompt, install or gate behavior changed.
- `tools/check-utf8-bridge.mjs` covers the prefix, opt-out, idempotence, restore and fail-open paths
  with a fake executor; it runs in the `check` chain.
- Removal contract: delete `lib/utf8-console-bridge.js`, its import and mount in `index.js`, the
  `utf8Console` config field, the bridge gate and its `check` entry, plus the README section and
  this note. The README records the exact steps and the `grep` acceptance check.

## 0.2.4 — plugin page aligned with the dsh-ops card language

- Restyled both contributions after the installed dsh-ops 0.5.0 branch: a 0.5px hairline card on
  `radius-lg` with a shaded card body, 13px/600 group titles, max-content fact labels, and the
  same input, button and focus-token metrics.
- Split the configure surface into two cards: the executor path sits in a shaded body, the
  dsh-ops coexistence switch sits in the card head, and save/reset follow the cards.
- The status section is one card now: title, refresh metric and action in the head, the facts in
  a shaded body, and the profile patch as a sunken preview block.
- Updated the client gate to assert the card language instead of the retired flat section.

## 0.2.3 — removable dsh-ops coexistence bridge

- Moved the bridge, profile-patch ownership, and pure name planning into `lib/dsh-ops-bridge.js`.
  `index.js` now mounts it in one place; `package.json` ships the module.
- Enabled coexistence declaratively from `cordis.patch.yml`; the plugin no longer writes an
  enable override into the profile. Turning the switch off writes only a marked disable override.
- Removal contract: delete the module, the mount line, the config field, the client switch, and its
  gate; the bundle patch disappears with the package. A switch-off override is the only possible
  profile residue and is removed by the plugin's cleanup when it runs.
- The bundle patch must come after `dsh-ops` in `dsh.profile.bundles`; otherwise the loader warns
  and skips it. The profile keeps `dsh-ops` before `dsh-win-pwsh7`.

## 0.2.2 — fix the dsh-ops bridge freeze

- Fixed the 0.2.1 hide/unhide oscillation that could pin the Host main thread when many sessions
  were restored. The bridge now plans from the host's **pre-restriction** `knownNames` /
  `restrictableNames` instead of the post-restriction `visible` set, and filters the deny list to
  names `tools.restrict()` actually accepts. The fallback path latches names it already hid.
- Added regression checks for the stable plan, the older-host fallback, and the scope-local
  `ops_bash` case that used to throw an unknown-global-tool warning.
- Restored `dshOpsCompat` to default-on after multi-session validation of the fixed bridge.
- The configuration page now uses the native `Switch` primitive and native setting-row layout for
  the coexistence toggle; labels and hints no longer expose raw config keys.

## 0.2.1 — dsh-ops coexistence bridge

- Added a default-on `dshOpsCompat` configuration row. When dsh-ops is installed, pwsh7 writes
  a marked `dsh-ops-compat` override into the active profile patch and enables it, so the native
  `pwsh` tool is visible again alongside `ops_bash`.
- The agent bridge re-hides the official `read` / `glob` / `grep` tools when their OPS
  counterparts are visible, plus the duplicate official `bash` / `pwsh_persistent` shell. It
  keeps `pwsh` and `ops_bash` and does nothing when dsh-ops is absent.
- The compatibility patch needs a DSH restart; turning the switch off removes only the block this
  plugin wrote. Uninstall cleanup is best-effort and leaves at most a harmless compatibility row.
- Added the plugin-page toggle with its own localized row and hint.

## 0.2.0 — 优化 Store 版 pwsh7 安装方式

优化store版pwsh7安装方式，重构项目前端设计和工程设计，使其符合原生DSH工程习惯和界面风格。

- Removed the retired internal `method: 'store'` / winget install route. `pwsh7_install` has only
  the Store-page script path plus the manual path; the tool schema never exposed the winget route.
- Removed the winget-only job spec, log follower, download measurement, failure-code translation,
  inline fallback, constants, imports, and their test fixtures. The host gate now drives only the
  Store-UI job, the VPN confirmation, the breaker, the disabled-row report, and activation.
- Deleted `docs/acceptance-0.13.0.md`, which described the retired metered/winget behaviour.
- READMEs no longer mention `installIfMissing`, the winget installer, or a "configuration card";
  they describe the current two install paths and the status card.
- Declared `engines.dsh` (`>=0.2.1-rc.3 <0.2.2-0`) so an untested DSH line is rejected at install.

## 0.16.6 — status card matching the official provider card

- The status section is now a native bordered card with an inner estimate/facts surface, matching
  the official speech-to-text provider card: card title, three facts (status, runtime, executor),
  footnote, and the compact Re-detect action.
- The Remote `status` endpoint now also returns the Host gate snapshot, so the card renders facts
  instead of the model-facing report. The client falls back to the report when an older Host
  answers without it.
- When the gate is present the raw report is no longer shown; the pasteable wiring patch remains
  available in the card.

## 0.16.5 — native plugin detail page

- The plugin page's two sections now match the native detail page instead of drawing their own
  cards: flat sections, 14px/500 section titles, the page's 32px section rhythm, 34px native inputs,
  28px outline actions for Re-detect and Copy, and the native settings-form Save/Reset with matching
  focus rings.
- The status report is native body text rather than a scrollable log box; the pasteable patch keeps
  a compact native code block and copy action.
- Removed the stale metered-network warning and its dictionary entries — the feature was already
  gone, but the client still carried its copy.
- The plugin card/detail description now describes the current behaviour (script or manual Store
  install; no metered preflight).

## 0.16.4 — make the companion recommendation an instruction to the model

- The completed script-install verdict now begins the companion text with `ACTION REQUIRED:`: the
  model must tell the user that dsh-win-pwsh7 is best paired with the dsh-ops plugin, offer to install
  it, and not install it without consent. The repository link and install command stay included.
- READMEs describe it as an instruction, not a passive recommendation.
- It is still emitted only in the completed script-install result.

## 0.16.3 — link the dsh-ops companion

- The completed script-install recommendation now includes the companion repository link:
  https://github.com/T-Auto/dsh-ops.
- Both READMEs link the same repository.

## 0.16.2 — recommend the companion only after the script install completes

- 0.16.1 appended the dsh-ops recommendation to every healthy `pwsh7_status` report. That was too
  broad: the request is a **one-time recommendation to the model after the script install
  completes**.
- The recommendation now appears only in the successful Store-UI job verdict, after the runtime is
  detected. `pwsh7_status`, manual installs, and the plugin page do not advertise it.
- READMEs and the host gate assert the narrower behavior.

## 0.16.1 — recommend dsh-ops after a working runtime appears

- `pwsh7_status` appends a companion recommendation once a usable PowerShell 7 is detected, and a
  successful Store-UI install includes it in the job verdict: **dsh-ops** — native file/PTC tools
  plus Windows host PowerShell integration — pairs well with this plugin. It is explicitly not
  installed automatically; the suggested command is
  `dsh plugin --profile <profile> add dsh-ops`.
- Both READMEs document the recommendation.
- Host gate asserts a healthy status report names `dsh-ops` and says it is not installed
  automatically.

## 0.16.0 — no startup auto-install, three-failure breaker

- **`installIfMissing` is gone.** The config field, its activation branch, the install-attempt report
  text and the client switch are removed. Starting the Host only detects and reports; installing is
  always an explicit `pwsh7_install` (or the manual Win+R path). This also removes the old winget
  startup route, so the only user-facing install methods are script install and manual install.
- **Three-failure breaker, per Host process.** Consecutive failed script installs are counted
  (exit 2/3/4/5 and job/spawn errors; a started-but-not-yet-installed click does not count). After
  3, `pwsh7_install` starts no job: it asks the user to check the network/VPN, and only accepts
  `userConfirmedFixed: true` after the user explicitly says it is fixed. That resets the counter and
  allows one retry; three more failures open the breaker again. Success and an already-installed
  runtime reset it. The failure text now begins by asking whether a VPN is active.
- **Tool schema** gains `userConfirmedFixed`; the block is enforced before the VPN confirmation, so
  repeating `vpnOffConfirmed: true` cannot bypass it.
- **Docs** rewritten to the current behavior: two install paths, VPN confirmation, Store notice,
  breaker, no metered preflight, three gates, no `installIfMissing`.
- **Tests.** Host gate covers the breaker/no-job path and the explicit-fix reset; activation must
  not start an install; client gate no longer expects the removed switch; all old config-driven
  install tests use `method: 'store'` internally.

## 0.15.1 — the Store script survives 5.1 encoding, and only two install paths

The 0.15.0 Store-UI script failed before opening the page with a parser error, not a VPN problem:
Windows PowerShell 5.1 decoded the inline text in the host's ANSI code page, and characters inside
the Chinese notice string became illegal tokens.

- **The script is a UTF-8 BOM file, not inline text.** `spawnStoreUi` writes it to a temporary
  `.ps1` with a BOM and launches `powershell.exe -File`; 5.1 reads BOM-prefixed files as UTF-8
  regardless of the console code page. The temporary directory is removed when the job settles.
- **Smart quotes are gone.** The Store notice uses 「安装」/「取消」 instead of curly quotes, which
  PowerShell 7 itself treats as string delimiters. The generated script now parses under both
  Windows PowerShell 5.1 and PowerShell 7.
- **Only two install paths are exposed.** The `pwsh7_install` schema no longer has a `method`
  parameter and the status/report text no longer offers a winget command: the tool is the script
  install (open Store, notice, click Install), and the other path is manual Win+R. The manual
  instructions remain in every report and failure message.
- **Tests.** The host gate still drives the Store-UI click/failure jobs and no longer expects a
  winget command in the report.

## 0.15.0 — VPN confirmation, Store notice, no metered probe, no context injection

The 2026-10-27 run exposed three usability gaps around the Store-UI install and one unnecessary
mechanism: the model could start an install without asking about the VPN; the Store window could be
closed because nothing explained it; the metered preflight was no longer relevant to the manual
Store page; and the injected status note was unwanted.

- **VPN is now a question, not a probe.** `pwsh7_install` requires `vpnOffConfirmed: true`. Without
  it the tool starts nothing and returns: ask the user whether a VPN is active, have them
  disconnect it and restart Microsoft Store, then call again. There is no adapter/default-route
  detection anywhere.
- **The Store window explains itself.** Before opening the page, the UI script shows a modal
  `MessageBox`: dsh-win-pwsh7 is about to open Microsoft Store and click Install; do not close the
  Store window; if a VPN is active, cancel, disconnect it, fully quit/restart Store, then retry.
  Closing the notice with Cancel exits cleanly and the job reports "cancelled at the Store notice".
- **Metered/network preflight removed.** `METERED_COST`, `NETWORK_COST_SCRIPT`, `networkCost`,
  `networkWarning`, the metered status warning and the install preflight are gone. `store-ui` is
  the manual Store page, where the metered queue behaviour does not apply; `method: 'store'` keeps
  the winget job but no longer probes the connection.
- **Context injection removed.** `agent.inject`, `createUserMessage`, the settled-state note and the
  related contract check are gone; the job output and `pwsh7_status` remain the sources of truth.
- **Tests.** The host gate asserts the confirmation gate starts no job, a store-ui click job, a
  page-not-loaded failure with VPN/manual guidance, and no network preflight; the probe environment
  stays isolated from the host's real PowerShell.

## 0.14.0 — open the Store page and click Install

The 2026-10-27 test proved that the manual Store page is the path that works, and that a script can
open it and invoke the same Install button with Windows UI Automation. `pwsh7_install` now defaults
to that route; winget remains available as `method: 'store'`.

- **`store-ui` (default).** It opens
  `ms-windows-store://pdp/?ProductId=9MZ1SNWT0N5D`, waits up to 90 seconds for the Store window, then
  invokes the localized Install / 获取 / Get / 更新 / Update button through `UIAutomationClient` and
  falls back to `LegacyIAccessiblePattern`. This is the same Store page and button a human uses.
- **A click is not a failed install.** The job reports "Store page opened and Install was clicked —
  downloading/installing in the background", tells the model not to retry, and asks it to poll
  `pwsh7_status`; a runtime found within the bounded re-check is reported as installed.
- **Page-load failure asks about the VPN.** If no Install button appears within the timeout — or the
  page cannot be opened/invoked — the report says the Store page did not load, and tells the user:
  disconnect any VPN, fully quit and restart Microsoft Store, then retry; manual Win+R steps remain.
- **VPN auto-detection is gone.** The 0.13.4 adapter/default-route heuristic was removed; the
  network probe is back to `<cost>|<profile>` and the only automatic connection gate is metering.
  The VPN question is asked only when the Store page fails to load, as the user requested.
- **`store` remains.** `pwsh7_install` with `method: 'store'` runs the existing winget background job
  with its queue hints and 30-second polling guidance.
- **Tests.** The host gate drives a successful Store-UI click, a page-not-loaded failure with VPN
  and manual guidance, and keeps all winget tests on `method: 'store'`; the probe environment is
  isolated from the host's real PowerShell so the gate is reproducible with PowerShell 7 installed.

## 0.13.4 — configure-it guidance, manual Store steps, VPN preflight

Two gaps from the 2026-10-27 run: the blocked `pwsh` call mentioned install and disable but not the
case where PowerShell 7 is already installed and only needs wiring, and the automatic install was
also blocked by an active VPN while the plugin only understood metering.

- **The denial and status now offer three ways.** When a usable PowerShell 7 is detectable, the
  first answer is "configure the executor": call `pwsh7_status` for the exact
  `pwsh-sandbox.pwshPath` patch, apply it to the active profile and reload DSH. Installing
  (`pwsh7_install` or manual) and disabling stay available. The status report says
  "Three ways forward" with the same split.
- **Manual Store install is spelled out.** Every install path prints:
  press Win+R, paste `ms-windows-store://pdp/?ProductId=9MZ1SNWT0N5D`, press Enter; outside a VPN the
  Store page for PowerShell 7 opens — click Install. A manual install is auto-detected; no pin.
  (The product id in the text is generated from `STORE_PRODUCT_ID`.)
- **VPN is detected and intercepted.** The Windows PowerShell 5.1 probe now also inspects active
  adapters whose name/description match common VPN/TUN clients, a default route through such an
  adapter, and `Get-VpnConnection`. A reading of `Unrestricted|<profile>|WireGuard` (or any active
  VPN) makes the install preflight refuse to start and returns: disconnect the VPN, fully quit and
  restart Microsoft Store, retry; or use the manual Store steps. `pwsh7_status` shows the same
  warning; a failed install re-checks and names the VPN if it appeared after the preflight.
  The adapter-name match is a heuristic — a false positive still leaves the manual Store install.
- **Tests.** The host gate asserts manual/configure text in the denial, a VPN preflight that starts
  no job and names the adapter, and the VPN status warning.

## 0.13.3 — queued Store, VPN, 30-second polling, context injection

The automatic Store download can sit in "Queued" indefinitely; the reports confirmed the cause is
the Store client/queue, not the plugin's preflight. This release makes that state actionable and
stops the model from waiting on one long `job_output` call.

- **The queue is a first-class recovery path.** The install start report, the 2-minute progress
  hint, and the failure verdict all say: pause/resume the PowerShell entry in Microsoft Store →
  Downloads/Library; if the Store itself is stuck, disable any VPN, fully quit and restart Microsoft
  Store; or install manually from `ms-windows-store://pdp/?ProductId=9MZ1SNWT0N5D`. A manual Store
  install is detected automatically, no `pwshPath` pin.
- **The model is told to poll in 30-second rounds.** `pwsh7_install` now says
  `job_output(wait:true, timeout_ms:30000)` then `job_list`; a `wait aborted` is not an install
  failure. This is guidance for the model, not a change to the job's own 15-second progress tick.
- **The settled state is injected into the agent context.** When the background job finishes, the
  owning agent receives a short `agent.inject()` note (feature-detected): runtime now effective,
  install failed with the queue/VPN/manual options, or installed-but-still-pinned. The prompt
  section alone could not tell a model that stopped looking.
- **The queue hint names VPN.** The progress line after `Started MSStore package execution` now
  includes pause/resume, VPN off + restart Store, and the Windows Update pause check.
- **Tests.** The install start report carries the 30-second/`timeout_ms:30000`/VPN text; the
  settled failure injects a note into a stub agent.

## 0.13.2 — the Store handoff is named correctly

The 2026-10-27 work-exp reports showed the automatic install failing on a **non-metered**
connection while the plugin still told the user to turn metering off. The failure path now re-reads
the connection, translates the Store error codes, and offers the recovery that actually worked:
the Store entry was parked in "Queued", and pause → resume started the download.

- **Failure attribution re-reads the connection.** `installVerdict` calls `networkCost` again;
  metered advice appears only for `Fixed` / `Variable`. An unreadable cost is explicitly not
  attributed to metering.
- **Store error codes are translated.** `wingetFailureCode` normalizes decimal exit codes to
  `0x…`, and `describeWingetFailure` explains `0x80D03801` (download/deployment), `0x80004004`
  (E_ABORT) and `0x80072EFD` (WinHTTP 12029).
- **Non-metered failures point at the queue and the manual fallback.** The verdict says to open
  Microsoft Store → Downloads/Library, pause and resume a "Queued" PowerShell entry, check Windows
  Update is not paused, and gives `ms-windows-store://pdp/?ProductId=9MZ1SNWT0N5D`. A manual Store
  install is detected automatically — no `pwshPath` pin is needed.
- **The handoff is visible in progress.** `Started MSStore package execution` is now a named phase;
  after `DSH_WIN_PWSH7_STORE_QUEUE_HINT_MS` (default 2 minutes) the progress line says the entry may
  be queued, and the stall line names both the queue and metering instead of only metering.
- **The gate stub formats `%s`** (OBS-01), so the host gate no longer prints the placeholder.
- **Tests.** A non-metered failure must not give metering advice; `0x80D03801` must be translated and
  keep the manual Store path; the metered preflight still starts no job.

## 0.13.1 — install, then actually usable

The 0.13.0 gate read the executor correctly but inherited the executor's own cache: `pwsh7_install`
could install PowerShell 7.6.9 while the running `PwshLocalExecutor` still resolved to 5.1, so the
tool stayed blocked and `pwsh7_status` could even answer "Nothing to configure". Both are fixed.

- **The install now nudges the executor cache.** `PwshLocalExecutor.pwshPath` re-resolves only when
  its declared config changes. After a successful install the plugin writes a sentinel into that
  cache and re-reads the getter, so the same running process resolves the new Store alias. No
  profile patch and no restart are needed when the concrete executor exposes the cache.
- **The nudge is feature-detected.** If a composition does not expose `declaredPwshPath` /
  `resolvedPwshPath`, the install report says so and prints the pin + reload patch instead of
  pretending the tool is ready. `tools/check-native-contracts.mjs` now guards both fields.
- **The status can no longer call a stale executor "native".** When the live executor still reports
  5.1, the report keeps the `running executor still resolves to Windows PowerShell 5.1` warning,
  prints the pin patch, and never says "Nothing to configure" just because the standalone resolver
  now finds a Store alias.
- **Failures that cannot be nudged are explicit.** `installVerdict` distinguishes "the running
  executor now resolves to 7.6.9" from "it still resolves to 5.1; pin pwsh-sandbox.pwshPath and
  reload DSH", so the user is not left with a contradictory success message.
- **The Re-detect button moved into the status section.** It used to sit in the detail page's
  head actions, away from the text it refreshes; it now renders beside the status title, where a
  reader looks for it. `plugins.detail.actions` no longer carries a second copy.
- **Tests.** A stale live 5.1 + resolver 7 case must not render "Nothing to configure"; a stubbed
  executor cache must be refreshed by the nudge; the contract gate asserts the cache fields exist;
  the client gate renders the section's own Re-detect and drives the Remote flow through it.

Measured against the 2026-10-27 work-exp report: install landed 7.6.9, the tool remained blocked
until a manual `pwsh-sandbox.pwshPath` pin, and status said "Nothing to configure" in the same
window. This release removes that manual step on the normal path and makes the fallback honest.

## 0.13.0 — enabled means gated

The plugin was observational: with only Windows PowerShell 5.1 it warned the model and let the
command run. This release makes the enabled state a contract. The model sees a call-time error
before dispatch, the user sees the install/configure/disable choices, and no PowerShell process is
started for a denied call.

- **The gate reads the executor, not a reconstruction.** `ctx.shell.pwshPath` is the exact
  executable `dsh-tool-pwsh` will spawn (`PwshLocalExecutor.argv()` uses it). The read
  feature-detects that concrete getter and falls back to `shell.config.pwshPath.get()` +
  `resolvePwshPath()`, then to the default resolver. `configEditor.entries()` only exposes
  `include`-owned rows, so a Desktop-generated live row could be missed; the report still lists the
  rows for diagnosis.
- **`ctx.tools.guard` denies `pwsh` before dispatch.** A per-context snapshot drives the guard; a
  `tools/pre-execute` listener refreshes it when the snapshot is unknown or older than
  `DSH_WIN_PWSH7_GATE_TTL_MS`, and `app-boot/config-reload` / `plugin-manager/changed` refresh it
  after profile changes. `pwsh7_status` and `pwsh7_install` are never gated.
- **The denial is self-contained.** It names the reason (5.1, broken pin, no PowerShell 7, unknown),
  says not to retry, and offers `pwsh7_status` (exact patch), `pwsh7_install` (after the user
  agrees), or disabling the plugin. The 5.1 prompt section now says the tool is blocked instead of
  advising the `;` workaround.
- **Install preflight.** `resolveWinget()` then `networkCost()`: the install starts only for
  `Unrestricted` with a readable profile. `Fixed` / `Variable` / `Unknown` / an unreadable probe /
  a missing winget returns a report naming the network and the setting to turn off, and registers
  **no job**. `installIfMissing` skips with the same reason instead of starting a doomed install.
- **Configuration guidance.** The report keeps the row's existing config fields (the `config` block
  is replaced wholesale), distinguishes add vs update, and states that `overridePath` only changes
  probing and recommendations — not executor wiring.
- **Client.** The diagnostics section derives a metered-network line and a fix block with the
  profile patch and a copy button from the report it already receives.
- **Native contracts.** `docs/native-contracts.md` records the 0.2.1-rc.3 package table and the
  symbols the plugin relies on; `tools/check-native-contracts.mjs` (36 checks over 12 packages)
  runs after the host and client gates and fails when a symbol or prototype disappears.
- **Tests.** Gate allow/deny, broken pin, own tools, pre-execute refresh, config reload, add/update
  patch, wholesale-config warning, overridePath-not-wiring, metered/unknown/no-winget starting no
  job, and the client's network line and copyable patch.

This is a breaking behavioral change for anyone who relied on the 5.1 fallback while the plugin was
enabled. Disabling the plugin restores the previous behavior; the plugin still never writes
`pwshPath` and never uninstalls PowerShell.

## 0.12.3 — the gates read the desktop build's nested harness

The desktop build (`DeepSeek Harness.exe` 0.2.1-rc.2) packs a different layout than 2.0.19-next: the
archive root carries only a shell — `dsh`, `node_modules`, `lib`, `package.json`, `renderer` — and its
`node_modules/@deepseek-ai` holds eight packages (cordis, cosmokit, dsh-api-gateway, dsh-brand,
dsh-deque, dsh-timeout, dsh-typert-protocol, schemastery), while all 306 harness packages sit under
`dsh/`. `0.12.2` accepted any root carrying `cordis`, so it picked the shell and the Host gate died
with `ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/dsh-tools'`.

- **The harness is recognised by carrying both `cordis` and `dsh-tools`**, not `cordis` alone, and a
  root or its `dsh`/`app` subdirectory is searched for it — `harnessAt()` in
  `tools/dsh-app-modules.mjs`.
- **The unpack now also takes `dsh/`**, so a packed desktop archive yields `<cache>\dsh`, and the
  `note — the harness packages come from an asar archive, unpacked for this run into …` line names it.
- **A cache created by an older release is not trusted**: it is reused only when the full harness is
  inside it, so upgrading the plugin repairs the stale unpack instead of failing again.
- **Measured**: new desktop install 30 s cold / 6 s cached, previous 2.0.19-next install 6 s cached,
  both gates green; no installation at all still prints the actionable note and exits 1.
- **The READMEs now describe all three layouts** and the "Releasing" sections explain that the tag
  publishes through CI (trusted publishing, OIDC) and that provenance requires `repository.url` to be
  byte-identical to the GitHub context.

## 0.12.2 — the gates read a packed DSH 2.0 install

DSH 2.0.19-next ships its packages inside `resources/app.asar`, and the Host gate could not find them
there: Node resolves nothing inside an archive, and the sibling `app.asar.unpacked` holds only five
packages (cordis is not among them), so the run ended in
`ERR_MODULE_NOT_FOUND: Cannot find package '@deepseek-ai/cordis'`. The plugin's own halves were never
affected — both load and run on 2.0.19-next — but nobody could re-run the gates on a 2.0 machine,
which is exactly when they are wanted.

- **`tools/dsh-app-modules.mjs` (new)** resolves the harness: `DSH_APP_DIR` first, then the nearest
  ancestor of the tools directory or the working directory that carries
  `node_modules/@deepseek-ai/cordis`. `DSH_APP_DIR` now accepts an install root, `resources/app`
  (an unpacked install), or `resources/app.asar` (a packed one).
- **A packed installation is unpacked once** into `%TEMP%\dsh-app-modules-<archive>-<size>-<mtime>` —
  only `node_modules` and `package.json`, staged under `<cache>.<pid>` and renamed into place, reused
  by later runs. Unpacking the real tree instead of re-implementing Node's resolution over the archive
  is deliberate: a hand-written resolver can disagree with Node on `exports` maps, conditions, and
  CJS/ESM, and that disagreement would show up as a green gate that proves nothing.
- **The hook and the Host gate use it**, and the gate says where the packages came from. A machine
  with no installation at all still fails the gate — with one actionable line naming the three
  accepted hand-offs, instead of a bare `ERR_MODULE_NOT_FOUND`.
- **Measured on 2.0.19-next**: 38 s cold (the unpack is most of it), 6 s on the cached second run,
  both gates green.

## 0.12.1 — first public release

`dsh-win-pwsh7` puts a real PowerShell 7 under the Harness `pwsh` tool on Windows. This is the first
release published outside its author's machine, and it is the behaviour the README documents:

- **Detection and reporting** — `pwsh7_status` reads the executor rows, validates an explicit path,
  refuses a version-numbered Store path as un-pinnable, and prints a pasteable profile patch for the
  version-stable Store family alias.
- **One install path** — `pwsh7_install` installs the Microsoft Store package as a background job.
  It reads the connection cost first, because Windows defers Store downloads on a connection marked
  as metered, and the remedy it offers is that setting — never a second installer. When PowerShell 7
  is not wanted at all, the other answer is to disable the plugin.
- **A failed exit is evidence, not a verdict** — the runtime is re-probed before a failure is
  reported, because the Store can finish an install after winget has already exited non-zero.
- **Progress that is measured** — the job follows winget's own diagnostic log for named phases
  (downloading, deploying, registering) and measures the installer download from the bytes on disk,
  because winget reports no numeric progress of its own.
- **A prompt section** — the model is told which PowerShell the executor actually runs, so it knows
  whether `&&` and `||` work before it writes a command.
- **Two offline gates** under `tools/`, shipped with the package so anyone can re-run them. They run
  unconditionally — the behaviour half is fixture-pinned (`PATH`, `LOCALAPPDATA`, `ProgramFiles`)
  rather than skipped on a machine that has the per-machine MSI — they cover job cancellation and
  both inline install fallbacks, and every assertion has been shown to fail under a deliberate
  mutation.
- **Reviewed independently before release** — three Open Code Review passes, 36 findings triaged.
  30 were confirmed and fixed. The material ones: a gate that silently skipped half its checks; all
  inline install paths taking a single-shot verdict instead of the bounded re-probe; a stall warning
  that had become unreachable; a cancelled job that kept working (twice — the re-probe loop was the
  second half); an activation-time install that reported nothing because it waited forever; a report
  that could name a disabled row as the runtime. 4 findings were refuted with citations (the harness's
  own schema dialect, the ecosystem's client descriptor shape, the optional `jobs` service, and the
  string-error envelope), and 1 is recorded as backlog: the module-level state a second application
  in one process would share.
- **Confirmed on the machine that found it** — the "a disabled row is never named as the runtime" fix
  is not theoretical. This profile carries `pwsh-sandbox` (disabled) beside
  `desktop-windows-pwsh-sandbox` (enabled), both pinning the same Store family alias; the report named
  the *disabled* row until the fix, and after the restart it names the enabled one instead.

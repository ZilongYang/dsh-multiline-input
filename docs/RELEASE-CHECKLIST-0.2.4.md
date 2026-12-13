# dsh-multiline-input 0.2.4 发版 / 执行检查清单

> 状态（2026-12-13）：0.2.4 是 **DSH 兼容范围统一放宽版**，把 `engines.dsh` / `dsh.compatibility.dsh` 的上界从 `<0.4.0-0` 放宽到 `<1.0.0-0`，**无功能代码变更**。上一版见 [docs/RELEASE-CHECKLIST-0.2.3.md](RELEASE-CHECKLIST-0.2.3.md)。

## 1. 变更范围

- [x] `package.json`：`0.2.3` → `0.2.4`；`engines.dsh` 与 `dsh.compatibility.dsh` 均为 `>=0.2.1-rc.5 <1.0.0-0`（下界保持 `0.2.1-rc.5`，上界由 `<0.4.0-0` 放宽到 `<1.0.0-0`）
- [x] 范围含义：**DSH 0.x 全程都允许安装与运行**——从 0.2.1-rc.5 起的任何 0.x（含 0.4、0.5 … 直到 0.9.x 的预发布）不再因为 minor 升级被判不兼容；**1.0.0 起才重新收紧**
- [x] 判定依据：DSH `evaluatePluginCompatibility()` 对 `engines.dsh` 调 `semver.satisfies(runtime, range, { includePrerelease: true })`；`<1.0.0-0` 接住 0.9.x 预发布、排除 1.0.0 的所有预发布（`1.0.0-alpha.0` 等）与正式版
- [x] `dsh.compatibility.dshReleases`：保留原条目，`0.3.0-rc.1` = `compatible`（已实测）；其它历史条目不动
- [x] 0.3.0 移除 / 改名 API 自查：`ctx.rewind`、rewind Remote、`sessionActivities`（改名 `sessionPanelActivities`）、`ctx.sessionProjections` 的 `checkpoint` / `restore` / `hydrate` / `cachedSnapshot`、`sessionProjectionCache.cachedPredecessorTitle`、`evaluateState` —— 全仓库无引用，无需迁移
- [x] 无功能代码变更：`client.js` / `index.js` / `locale/*.json` / `test/*` 未改动
- [x] 文档：README（Release 链接、兼容声明、已知限制、文档索引） / CHANGELOG / ROADMAP / 本清单

## 2. 代码与静态检查

- [x] `node --check client.js`、`node --check index.js`
- [x] `npm test`（`node --test`）**40 条全绿**（pass 40 / fail 0）
- [x] `package.json` / `screenshots.json` / `locale/*.json` 均可被 JSON 解析
- [x] `npm pack --dry-run`：tarball 文件清单正常、版本 0.2.4（37 files）

## 3. semver 复核（semver@7.8.5，`includePrerelease: true`）

范围：`engines.dsh = ">=0.2.1-rc.5 <1.0.0-0"`

| 版本 | 结果 |
|---|---|
| `0.2.1-rc.5` | ✅ 通过（下界） |
| `0.3.0-rc.1` | ✅ 通过 |
| `0.9.0-rc.1` | ✅ 通过（0.9.x 预发布被接住） |
| `0.9.9` | ✅ 通过 |
| `0.4.0` / `0.5.0-rc.1` | ✅ 通过（0.x 全程） |
| `1.0.0-alpha.0` | ❌ 拒绝 |
| `1.0.0` | ❌ 拒绝 |
| `0.2.1-rc.3` | ❌ 拒绝（低于下界） |

## 4. 实机验收

- [x] 本次无功能代码变更，沿用 0.2.3 在 DSH **0.3.0-rc.1** 桌面版的实机验收结论（2026-12-13，标题生成、应用正常）
- [x] 当前没有 0.4 / 0.5 宿主可测；放宽上界是**声明层**变更，不涉及运行时行为

## 5. 提交与发布

- [x] 本工作树分支本地提交：`chore(release): 0.2.4 — engines.dsh 上界放宽到 <1.0.0-0（消除 DSH minor 升级的兼容性窗口）`（`chore(release): 0.2.4 …`；本清单随该提交一起入库）
- [ ] tag `v0.2.4`（本次任务明确不执行）
- [ ] push（本次任务明确不执行）
- [ ] `npm publish`（本次任务明确不执行）
- [ ] GitHub Release、官网同步（待发布时按 README「发版」四步执行）

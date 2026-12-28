# dsh-multiline-input 0.2.5 发版 / 执行检查清单

> 状态（2026-12-28）：0.2.5 是 **DSH 0.4.0-rc.1 兼容验收记录版**——仅把 `0.4.0-rc.1` 记入 `dsh.compatibility.dshReleases`，**无功能代码变更**。上一版见 [docs/RELEASE-CHECKLIST-0.2.4.md](RELEASE-CHECKLIST-0.2.4.md)。

## 1. 变更范围

- [x] `package.json`：`0.2.4` → `0.2.5`；`dsh.compatibility.dshReleases` 增加 `"0.4.0-rc.1": "compatible"`；已有条目保留（`0.2.1-rc.5`、`0.2.2-rc.1`、`0.2.2-rc.2`、`0.2.2-rc.3`、`0.3.0-rc.1`）不动
- [x] `engines.dsh` 与 `dsh.compatibility.dsh` 保持 `>=0.2.1-rc.5 <1.0.0-0`（0.2.4 已放宽到 0.x 全程，本次未改）
- [x] 无功能代码变更：`client.js` / `index.js` / `locale/*.json` / `test/*` 未改动
- [x] 文档：README（Release 链接、兼容声明、已知限制、文档索引） / CHANGELOG / ROADMAP / 本清单

## 2. 代码与静态检查

- [x] `node --check client.js`、`node --check index.js`
- [x] `npm test`（`node --test`）**40 条全绿**（pass 40 / fail 0）
- [x] `package.json` 可被 JSON 解析，`version` = `0.2.5`，`dshReleases["0.4.0-rc.1"]` = `compatible`

## 3. 实机验收

- [x] 0.4.0-rc.1 桌面版由子龙实机验收通过：单行 / 多行切换、`Cmd/Ctrl+E`、历史召回、`Shift+Enter` 发送、设置里「多行输入」页

## 4. 提交与发布

- [x] 本工作树分支本地提交：`chore(release): 0.2.5 — 记录 DSH 0.4.0-rc.1 兼容验收（无代码变化）`（本清单随该提交一起入库）
- [ ] tag `v0.2.5`（本次任务明确不执行）
- [ ] push（本次任务明确不执行）
- [ ] `npm publish`（本次任务明确不执行）
- [ ] GitHub Release、官网同步（待发布时按 README「发版」四步执行）

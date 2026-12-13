# dsh-multiline-input 0.2.3 发版 / 执行检查清单

> 状态（2026-12-13）：0.2.3 是 **DSH 0.3.0-rc.1 兼容版**，只放宽 `engines.dsh` / `dsh.compatibility` 的版本上界，**无功能代码变更**。上一版见 [docs/RELEASE-CHECKLIST-0.2.2.md](RELEASE-CHECKLIST-0.2.2.md)。

## 1. 变更范围

- [x] `package.json`：`0.2.2` → `0.2.3`；`engines.dsh` 与 `dsh.compatibility.dsh` 上界由 `<0.3.0-0` 放宽到 `<0.4.0-0`（下界仍为 `>=0.2.1-rc.5`）；`dsh.compatibility.dshReleases` 补 `0.3.0-rc.1` = `compatible`
- [x] DSH 0.3.0 移除 / 改名 API 自查：`ctx.rewind`、rewind Remote、`sessionActivities`（改名 `sessionPanelActivities`）、`ctx.sessionProjections` 的 `checkpoint` / `restore` / `hydrate` / `cachedSnapshot`、`sessionProjectionCache.cachedPredecessorTitle`、`evaluateState` —— 全仓库无引用，无需迁移
- [x] 无功能代码变更：`client.js` / `index.js` / `locale/*.json` / `test/*` 未改动
- [x] 文档：README（版本徽章、兼容表、文档索引） / CHANGELOG / ROADMAP / 本清单

## 2. 代码与静态检查

- [x] `node --check client.js`、`node --check index.js`
- [x] `npm test`（`node --test`）**40 条全绿**
- [x] `package.json` / `screenshots.json` / `locale/*.json` 均可被 JSON 解析
- [x] `node -e` 用 semver@7.8.5 复核 `engines.dsh = ">=0.2.1-rc.5 <0.4.0-0"`（`includePrerelease` 语义）：`0.2.1-rc.5` / `0.2.2` / `0.2.2-rc.3` / `0.3.0-rc.1` / `0.3.0` 通过；`0.2.1-rc.3` / `0.4.0-0` 拒绝
- [x] `npm pack --dry-run`：tarball 文件清单正常、版本 0.2.3

## 3. 实机验收（子龙，DSH 0.3.0-rc.1 桌面版）

- [x] 2026-12-13：子龙在本机 DSH **0.3.0-rc.1** 桌面版验收通过（标题生成、应用正常）；整体通过，未逐条单独回执
- [x] 本插件在 0.3.0-rc.1 上正常加载 / 启停，无兼容性拒装或报错

## 4. 发布（验收通过后，待执行）

- [ ] 提交并推送本工作树分支（或合入 `main`）
- [ ] annotated tag `v0.2.3` 并推送
- [ ] `npm publish`（账号 `zlmix`；本机沙箱下先设 `npm_config_cache` / `npm_config_logs_dir`），回读 registry 与 tarball
- [ ] GitHub Release `v0.2.3`（non-draft，notes 取自 CHANGELOG 0.2.3）
- [ ] 官网 `https://dsh.zlmix.com/multiline-input/` 同步：`data/plugins.json`（`version` / `released` / `tested` / `site.updated`）、插件页与首页卡（`softwareVersion` / `data-version` / chip / 兼容表）、`sitemap.xml` 的 `lastmod`；`check-site` 通过后发布
- [ ] 发布后回填本清单「发布结果」与官网同步小节，并更新 README / ROADMAP 的链接与 npm `latest`

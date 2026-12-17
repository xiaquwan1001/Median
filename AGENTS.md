# Median（本仓项目规则）

Java/Android 浏览器，零第三方 UI 依赖（纯程序化 View）。轮次计划/门禁/报告在 `.pi/plans/median-fe-r1/`（`.pi/` 不进 git，但它是唯一事实源）。

## 仓库结构（2026-12-14 起）

- `main` = **上游 `bi-box/Median` 的最新提交 + 一个「fork 专属文档层」提交**。上游已合并 2.5.0–2.9.1 的全部改动（PR #52），代码上本 fork 与上游**无差异**。
- 文档层（`AGENTS.md`、`README.md` 的「本 fork 的改动」、`RELEASE_CHECKLIST.md` 的 fork 发布路径、`CHANGELOG.md` 顶部的 fork 签名说明、`.gitignore` 的 `.pi/`）**只属于本 fork，不进任何上游 PR**。
- 远端：`upstream` = `git@git.ustc.edu.cn:xqh/median-upstream.git`（上游的 USTC 只读镜像，GitHub 不可达时用它取上游提交）；`origin` = `bi-box/Median`；`fork` = `xiaquwan1001/Median`；`ustc` = 本 fork 的 USTC 镜像（夜间兜底推送）。

## 规则

1. **每次收尾必须推送并发布 fork 版本**（不等提醒）：`git push fork main` + tag `vX.Y.Z` + `gh release create`（附 APK/AAB/mapping/SHA256SUMS）。
   - 发版提交口径：`chore(release): X.Y.Z / versionCode N`（唯一真源 `app/build.gradle` 的 `medianVersionCode/medianVersionName`）+ `CHANGELOG.md` 新节 + `fastlane/metadata/android/{zh-CN,en-US}/changelogs/N.txt`。
   - 签名与验收判据：keystore `~/release.keystore`（alias `mykey`，口令在 keyring）；验收 = `apksigner` 证书 SHA-256 `a40fefb9…cbcdee2`（`CN=Xu Qianhui`）+ `aapt2 dump badging` 版本号对 + `tools/check_apk_trailing.py` PASS + Release 下载回来 `sha256sum -c SHA256SUMS.txt` 全 OK。全参命令（含 4 个 `MEDIAN_*` 环境变量与 `secret-tool` 取口令）→ `.pi/plans/median-fe-r1/RELEASE-2.8.2.md`「待做」。
   - 上游（`origin` = bi-box/Median）**只提 issue/PR，不直接发版**。
2. **给上游提改动一律走 topic 分支**：从 `upstream/main`（或 `main` 去掉文档层）切 `topic/<面>-<短名>`，一个 PR 一件事，**不带文档层提交**；发版/门禁/内部台账类提交不进 PR。拆分口径见 `.pi/plans/median-fe-r1/UPSTREAM-SYNC-r13.md`。
3. 发版/收尾流程细节与踩过的坑：`.pi/plans/median-fe-r1/RELEASE-2.8.2.md`（最新发版工作单）；历史：`RELEASE-2.5.1.md`、`REPORT-r7.md`、`BACKLOG-r7.md`。
4. 设备唯一 = 真机 P40 Pro `MDX5T20730009849`（模拟器退役）；跑设备门禁前读 `.pi/plans/median-fe-r1/DEVICE.md`。设备/CPU 槽一律走 `slots`：`slots run <项目>:<任务> --dev -- <cmd>` 拿按次租约、`slots run --jobs N -- <cmd>` 抢构建槽，结束自动释放（全局规则 11/17/31，不再手记 take/drop）。

## 任务板（机械任务队列）

- Board：`median-eb5bc75e`（由 cwd `/home/xuqianhui/Median` 自动派生；CLI 用 `--cwd .` 即可）。
- 入口：工具 `taskboard`（create/claim/progress/done）或 CLI `taskboard` / `/board`；状态真源在宿主机 board.db。
- 分工：**同一工作不双写** —— 未入板的待办可留在既有文档/交接路径（如 `.pi/plans/median-fe-r1/NEXT-ROUND.md`），已入板的只走板（claim/progress/done），不再另开一份清单。
- 本项目**仅手工 claim**（未加入 pump `allow.json`，不自动派发）。
- 任务指针：`.pi/taskboard-pointer.md`（仅 `<!-- BEGIN/END generated:taskboard-pointer -->` 块由板写，块外不动）。
- 收尾/漂移门：`taskboard index --check --board median-eb5bc75e`（漂移或文件缺失 exit 1；已接入 `tools/verify.sh`）。
- 收尾验证：`tools/verify.sh`（≈ `tools/static_checks.sh` + gradle 构建/体积/残余门禁）或 `.pi/plans/median-fe-r1/gate-r12.sh` 对应档位。

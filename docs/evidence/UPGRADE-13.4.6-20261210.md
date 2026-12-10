# 同步官方 13.4.6 记录（2026-12-10）

> 状态：**进行中**（代码同步完成；CI 构建与发布结果待补）
> 结论先行：`feat/no-sms-login-no-ads` 已 rebase 到官方 `4a0740dc2`（13.4.6 / 7421），
> 21 个本地提交全部重放成功、无冲突。独立审查发现上游 13.4.1 新增的 News feed 赞助帖未覆盖，
> 已补 `0e506f2c8`；最终 8 个文件、`+441/−5`。本次发版目标 `v13.4.6`。

## 1. 勘察与目标

| 项 | 值 |
|---|---|
| 任务 | 把 fork 同步到官方最新代码，构建并发布新版本 APK |
| 同步前基线 | 13.2.2（`21f7d109`，7303），tag `v13.2.2` |
| 目标基线 | **13.4.6**（`4a0740dc2`，`update to 13.4.6 (7421)`，2026-12-08） |
| 验证命令 | `./scripts/build-debug.sh` / `./scripts/build-release.sh`（本地）；CI `build-apk.yml`（实际采用） |
| 红线 | 不删除历史 Release；签名证书不得更换；不提交 keystore/密码；发布前必须过 CI 的 testOnly/签名/versionCode 三道门禁 |

跨版本：13.3.0、13.3.1、13.4.0–13.4.6 共 12 个上游提交（含 3 个 `update submodules`）。

## 2. 同步过程（rebase，保留 4 个代码提交）

```bash
git fetch upstream --tags --prune        # upstream/master = 4a0740dc2
git branch backup/pre-sync-20261210-1416 # 升级前备份指针
./scripts/sync-upstream.sh               # 等价于 git rebase upstream/master
# → Successfully rebased and updated refs/heads/feat/no-sms-login-no-ads.（21/21，无冲突）
```

- 冲突：**0 处**。上游 13.3/13.4 对 `LoginActivity.java` 改动很小，`MessagesController.java` 虽有大重构，
  但赞助消息接口 `getSponsoredMessages()` 位置与签名未变，7 个文件的 hunk 全部原样应用。
- 代码差异复核（相对官方新基线）：

```bash
$ git diff --stat 4a0740dc2..HEAD -- TMessagesProj TMessagesProj_App
 BuildVars.java                    |   4 +
 MessagesController.java           |   3 +
 video/VideoAds.java               |   4 +
 Adapters/DialogsSearchAdapter.java|   3 +-
 ChatActivity.java                 |   2 +-
 LoginActivity.java                | 413 +++++++++++++++++++-
 res/values/strings.xml            |  13 +
 7 files changed, 437 insertions(+), 5 deletions(-)
```

- `patches/` 已按新基线重新导出（`./scripts/export-patches.sh`，5 个补丁，`git am` 可重放）。

### 2.1 独立审查与补丁（reviewer，fresh）

审查对象 `4a0740dc2..HEAD`（fresh subagent，未参与实现），结论：**无编译阻断**；1×P1 + 2×P2：

| 级别 | 问题 | 处置 |
|---|---|---|
| P1 | 上游 13.4.1 新增 News feed 赞助帖（`NewsAds.Queue.load()` 无条件请求 `feed.getSponsoredMessages`，`NewsActivity.requestAds()/placeAds()` 无广告开关判断），rebase 后 News tab 会重新出广告 | **已修**：`0e506f2c8` 让 `NewsAds.getDesign()` 在 `HIDE_SPONSORED` 下返回 `DESIGN_OFF`，请求与渲染一起短路 |
| P2 | QR 轮询请求带 `RequestFlagTryDifferentDc`，弱网单次 >30s 时 native 会随机切主 DC，可能作废正在展示的二维码 | 记录不改（预存在行为，13.2.2 真机验证通过；DC 迁移已有显式 `loginTokenMigrateTo → importLoginToken` 路径） |
| P2 | 扫码 2FA 进云密码页前未调用 `TwoStepVerificationActivity.canHandleCurrentPassword()`，未知 KDF 时会停在 spinner | 记录不改（仅服务端下发未知 KDF 时触发；后续可单独修） |

审查同时核对了新增代码引用的 13.4.6 符号（`ConnectionsManager` 常量/`sendRequest`、`TL_auth_*`、`SlideView`、
`Theme`、`TelegramQRCodeWriter`）均存在；versionCode 门禁 `7421×10+9=74219` 与 `TelegramBuildAppPlugin` 一致。

## 3. 上游带来的构建变化

| 项 | 13.2.2 | 13.4.6 |
|---|---|---|
| AGP | 8.13.2 | **9.5.2** |
| Gradle wrapper | 8.13 | **9.9.2** |
| Kotlin plugin | 2.1.0 | 2.2.10 |
| JDK / SDK / NDK / CMake | 17 / 36 / 27.2.12479018 / 3.22.1 | 不变 |
| git submodule | 21 个 | **28 个**（新增 `jni/voip/webrtc`、`jni/mtproto-engine`、`jni/third_party/sqlite` 等） |

`build.gradle` / `gradle.properties` / `gradlew` 等构建文件与上游完全一致（fork 未再改），
CI 工作流仍使用 JDK 17 + SDK 36 + build-tools 36.0.0 + NDK 27.2 + CMake 3.22.1，与上游要求一致。

## 4. 本地构建：未执行（磁盘不足）

本机 `/` 仅剩约 1 GB（`df -h`：62G 已用 58G），而初始化 28 个 submodule + native 构建约需 15–20 GB，
因此本次**跳过本地构建**，以 CI 构建作为等价构建门禁（CI 与本地使用同一套工具链与签名文件）。
偏差影响：本地无法在推送前发现编译错误，若 CI 失败需修复后重新打 tag。

## 5. CI 构建与发布（待补）

| 项 | 结果 |
|---|---|
| workflow | `Build signed APK`（`.github/workflows/build-apk.yml`） |
| 触发 | 推送 tag `v13.4.6` |
| run | _待 CI 完成后补链接与结论_ |
| 门禁 | testOnly / 签名 SHA-256 / versionCode=7421×10+9=74219 |
| Release | _待补_ |

## 6. 回滚

```bash
git reset --hard backup/pre-sync-20261210-1416   # 本地放弃本次同步
git push --force-with-lease origin feat/no-sms-login-no-ads
# 若已发 Release：GitHub 上删除 tag/Release 或回退到旧 tag
```

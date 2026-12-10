# 同步官方 13.4.6 记录（2026-12-10）

> 状态：**完成**（代码同步 / CI 构建 / Release 校验通过；真机冒烟因设备离线未执行，见 §6）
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

## 2. 同步过程（rebase，保留原有 4 个代码提交 + 1 个审查补丁）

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
偏差影响：本地无法在推送前发现编译错误；实际 CI 两次构建均通过（见 §5）。

## 5. CI 构建与发布

| 项 | 结果 |
|---|---|
| workflow | `Build signed APK`（`.github/workflows/build-apk.yml`，id 414487948） |
| 预演 run | [48486708496](https://github.com/small-ora/telegram-android/actions/runs/48486708496)（`workflow_dispatch`，分支，45f4ecdc3）→ **success**，仅上传 Artifacts、不建 Release |
| 发布 run | [48489405605](https://github.com/small-ora/telegram-android/actions/runs/48489405605)（push tag `v13.4.6`，32244c1dd）→ **success**（06:41–07:13 UTC，约 32 分钟） |
| Release | <https://github.com/small-ora/telegram-android/releases/tag/v13.4.6> |

CI 门禁（构建日志 + 本地产物复核，均通过）：

| 校验 | 结果 |
|---|---|
| `android:testOnly` | 无该属性（`aapt2 dump xmltree` 无匹配），手机可直接安装 |
| 签名证书 SHA-256 | `a08d7dc323ddf71ef3201944397e0d3cce7d40847263e11f328b68bbe19229ab`（与历史 Release 一致，可覆盖升级） |
| versionCode / versionName | `74219` / `13.4.6`（=7421×10+9，afat 风味） |
| minSdk / targetSdk / compileSdk | 23 / 36 / 36 |
| 产物 | `tg-client-13.4.6-7421-arm64-release.apk`，47,080,549 字节 |
| SHA-256 | `fb2aa40b451f487ee7cad933657212c8f65596409c2424bd27cb7ccd5ca3cfc6`（下载后 `sha256sum -c` 通过） |
| ABI | 主库 `libtmessages.49.so` 仅 arm64-v8a（34.9 MB）；其余 ABI 只有小的辅助 so（与历史包一致） |

本次工具链实测：AGP 9.5.2 + Gradle 9.9.2 + JDK 17 + SDK 36 + build-tools 36.0.0 + NDK 27.2.12479018 +
CMake 3.22.1，`-Pandroid.injected.build.abi=arm64-v8a` 与 `-Pandroid.injected.testOnly=false` 在 AGP 9 下仍生效
（产物 45–47 MB、无 testOnly）。

## 6. 真机冒烟：未执行（设备离线）

`adb-connect` 多次返回「未找到设备」（无线调试未开启 / 不在同一网络）。本次未做真机安装与扫码/去广告冒烟；
建议拿到设备后按 `docs/UPSTREAM-SYNC.md` §2.2 补做：覆盖安装（同签名）、扫码登录（含 2FA）、
News tab 无广告、频道/搜索无赞助内容、视频查看器无贴片。发布判定以 CI 门禁 + 产物复核为准。

## 7. 回滚

```bash
git reset --hard backup/pre-sync-20261210-1416   # 本地放弃本次同步
git push --force-with-lease origin feat/no-sms-login-no-ads
# 若已发 Release：GitHub 上删除 tag/Release 或回退到旧 tag
```

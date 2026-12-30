# 1001703 加固报告：token 轮换 + 负向安全测试 + API 26 预检验证

日期：2026-12-30 17:33 CST
源码：`repo-v030` 分支 **`merge-1001703`**，提交 **`b99c6c0c`**（parent `ca768c20`，8 files, +343/−30）
手机：HoKit HDC `172.16.121.131:12345`；用户已签名安装 1001703。

## 0. 结论

- **token 升级轮换已实现并真机验证**：1001702→1001703 后，`cli_auth_version` sidecar 缺失；host CLI 自动触发一次正常启动完成轮换，旧 token 被拒绝、新 token 通过；`update-runtime` 成功到 100%。
- **负向安全测试通过**：
  - CLI：无 token / 错误 token / 旧 token 的 `cliAction` 全部被忽略并记日志，不产生 job；无 token 的 `autoInstallIpa`、无 token 的 `testApiLevel` 同样被忽略。
  - HDC：新增 4 个嵌入式 server 鉴权测试（空/错/短 token、首帧命令注入、非法 handshake、正确 token），`cargo test -p hdc --lib --no-default-features` **14 passed / 0 failed**。
- **API 26 预检真机验证**：API 26 设备正常启动无弹窗；带有效 token + `testApiLevel=25` 弹出“系统版本过低”并显示 API 25 文案；无 token 的 `testApiLevel` 被忽略且不弹窗。
- **源码已提交**（本地分支；未 push GitHub）。
- 观察到 1 个非鉴权时序问题：升级后首次 CLI 若刚 force-stop/重启安装器，首个 job 可能报“请先连接本机无线调试”，再执行一次成功；不是 token 校验失败。可在 host CLI 增加该错误的重试（未做，见 §5）。

## 1. 产物

| 产物 | 值 |
|---|---|
| 未签名 HAP | `builds/Installer-1001703-merged-unsigned.hap`；30,007,181 B；SHA-256 `F51D39E5AA6A15481A7F8BF520F7A483CF5FF74D5815A32199D5FC1F425B3401` |
| 已签名安装版 | `builds/Installer-1001703-merged-signed.hap`；29,941,872 B；SHA-256 `655DA569046C471379ADE12212BE326BAF266073E0AB086D5FC07FAD23EDF553` |
| 外层/模板 | 均 1001703；Release / 26.0.0.105；`hmruntime → ioscache 1001698` |
| runtime payload | `cacd84f4d72bd562`（与 1001702 相同；本轮无 runtime 改动）；runtimeHash `15f9082abc55…` |
| 模板封条 | 1001703；4 模板 size/head/tail 与已签名 HAP 嵌套模板完全一致 |
| 源码提交 | `merge-1001703` / `b99c6c0c`；diff 补丁 `patches/v030-merge-1001703.patch`；commit 补丁 `patches/v030-merge-1001703-commit.patch` |
| 证据 | `analysis/device/1001703-validation-evidence.txt`、`preflight_*.jpeg`、`analysis/logs/v030-hdc-auth-tests7.log` |

## 2. 实现内容

### 2.1 token 升级轮换

- `InstallerAbility.ets`：
  - 新增 `cli_auth_version` sidecar，存当前 bundle versionCode；
  - `loadOrCreateCliAuthToken()`：token 有效且 sidecar == 当前 versionCode 时复用；版本变化或 sidecar 缺失时生成新 64-hex token，原子写入 token 与 version；同版本二次启动不轮换；
  - 旧 token 失效后，任何持旧 token 的 `cliAction` 都会被 `isCliAuthorized` 拒绝。
- `tools/converter/src/toolkit/apps.rs`：
  - `read_installer_cli_auth_token()` 读取安装器 versionCode 与 token/sidecar；
  - 对 ≥1001703 且 sidecar 不匹配的安装器，先 `aa force-stop` + 正常 `aa start` 触发轮换，轮询 token+sidecar，再带新 token 执行命令；≤1001702 保持旧行为（直接读 token），兼容旧包。
- `ohos-installer/scripts/package_installer.sh`：新增 `ensure_installer_cli_token()`，`--install` updateRuntime 同样处理 sidecar 轮换。
- 负向：旧 token、无 token、错 token 均被拒绝（见 §3.2）。

### 2.2 API 26 预检测试入口

- `InstallerAbility.ets`：`testApiLevel` 参数仅在 `isCliAuthorized(want)` 为真时生效；普通启动每次把 `AppStorage.apiPreflightTestLevel` 清零，避免残留。
- `Index.ets`：预检使用 `effectiveApi = testApiLevel > 0 ? testApiLevel : deviceInfo.sdkApiVersion`，日志同时记录 device API、override 数值。
- 该入口只影响提示弹窗，不改变安装/权限路径；生产使用不受影响。无需第二台 API 25 设备即可验证。

### 2.3 HDC 嵌入式 server 负向测试

- 在 `crates/muka_rust_hdc/hdc/src/server.rs` 的 tests 增加：
  - `embedded_hdc_rejects_empty_wrong_and_short_tokens`
  - `embedded_hdc_rejects_first_frame_command_without_handshake`
  - `embedded_hdc_rejects_invalid_handshake`
  - `embedded_hdc_accepts_valid_token`
- 直接驱动 `handle_client`，验证空/错/短 token 返回 `[Fail]unauthorized`；首帧命令/非法 handshake 在 embedded 模式被关闭；有效 token 保持通道打开。

## 3. 真机验证

### 3.1 升级与轮换

- 升级前（1001702）：token 64 hex；无 `cli_auth_version`；旧 token sha256 前缀 `d36c54bce374b8a6`。
- 安装 1001703 后未打开安装器：1001703 已装；sidecar 仍缺失；token 仍为旧值。
- 运行新 host converter `harmonios installer update-runtime --device …`：
  1. 检测到 1001703 + 缺失 sidecar，force-stop + 正常启动安装器；
  2. `onCreate` 轮换 token，写入 `cli_auth_version=1001703`；新 token 与旧 token 不同（64 hex）；
  3. 首次 update-runtime 因安装器刚重启、尚未连上本机无线调试而报“已收到任务，请先连接本机无线调试”（job 已创建、鉴权已通过）；
  4. 再次执行（安装器已连上）成功：`[100%] 果易通与运行环境已更新至 vCode 1001703`。
- 旧 token 被拒绝（§3.2）；新 token 可用（上述成功）。

### 3.2 CLI token 负向测试

清空 hilog 后依次发送（installer PID 35590）：

| 请求 | 结果日志 |
|---|---|
| 无 token `cliAction=updateRuntime` | `Ignored unauthenticated CLI action`（17:29:43.238） |
| 错 token（64×`f`） | `Ignored unauthenticated CLI action`（17:29:44.509） |
| 旧 1001702 token | `Ignored unauthenticated CLI action`（17:29:45.742） |
| 无 token `autoInstallIpa` | `Ignored unauthenticated autoInstallIpa`（17:29:47.077） |
| 无 token `testApiLevel=25` | `Ignored API preflight test override (unauthorized or invalid)`（17:29:48.320） |

- `cli_status.json` 仍为上次成功 job `cli-1798622971761`（ok=true, vCode 1001703）；`neg-*` 任务均未创建。
- 结论：无 token / 错 token / 旧 token 均不能驱动 `cliAction` 或 `autoInstallIpa`；旧 token 轮换失效生效。

### 3.3 HDC 负向测试

- `cargo test -p hdc --lib --no-default-features`（crates.io 不可达，临时移除可选 usb/cli/hdcd 依赖并离线运行；测试后已还原）：
  - **14 passed / 0 failed**；包含 4 个新增 auth 测试。
- 未在设备上直接对嵌入式 loopback 端口发起原始网络攻击；协议层鉴权路径已由上述测试覆盖。

### 3.4 API 26 预检

设备 API 26：

| 场景 | 日志 | 截图 |
|---|---|---|
| 正常启动（无 override） | 无 `Host API … below` 警告 | `analysis/device/preflight_normal.jpeg`：安装器正常主页，无弹窗 |
| 有效 token + `testApiLevel=25` | `API preflight test override active level=25`；`Host API 25 is below … (device API 26, test override 25)` | `analysis/device/preflight_sim25.jpeg`：显示“系统版本过低 / 检测到当前系统 API 版本为 25 / 知道了” |
| 无 token + `testApiLevel=25` | `Ignored API preflight test override (unauthorized or invalid)`；无 Host API 警告 | `preflight_unauth25.jpeg` 截到的是宿主桌面（安装器 UI 未在前台）；以日志为准 |

- 结论：API 26 设备正常不弹窗；模拟 API 25 正确触发弹窗；未授权 override 被忽略。

## 4. 源码提交

- 分支：`merge-1001703`（父提交 `ca768c20`）
- 提交：`b99c6c0c feat(installer): rotate CLI token and harden preflight`
- 文件（8）：`AppScope/app.json5`、`ohos-installer/AppScope/app.json5`、`ohos-installer/runtime-version.json`、`InstallerAbility.ets`、`Index.ets`、`package_installer.sh`、`tools/converter/src/toolkit/apps.rs`、`crates/muka_rust_hdc/hdc/src/server.rs`
- 工作区干净；未 push GitHub；提交人 `Harmonios Agent <harmonios-agent@localhost>`。
- 补丁：`patches/v030-merge-1001703.patch`、`patches/v030-merge-1001703-commit.patch`。

## 5. 遗留/后续

1. **升级后首个 CLI 的瞬时连接失败**：force-stop/重启安装器后，首个 `update-runtime` 可能返回“请先连接本机无线调试”（鉴权已通过、job 已创建但不是 ok），再次执行成功。建议 host CLI 对该错误做自动重试（或等待 installer 引擎就绪）。不影响 token 轮换与安全结论。
2. `autoExportLogs` 仍为启动超时看门狗保留无鉴权入口（设计如此，未改动）；本轮负向覆盖 `cliAction`/`autoInstallIpa`/`testApiLevel`。
3. 未做设备端对嵌入式 HDC loopback 端口的原始网络攻击测试；仅做协议层单测/集成测试。
4. `testApiLevel` 为认证后的开发测试入口，只影响提示弹窗；若后续版本要求完全移除，可在发布分支剔除并保留测试构建。
5. 仍无 API 25 真机；本轮是在 API 26 设备上通过受控 override 验证预检分支。

# FCS Drivers · FCSD

FluentControl 配套驱动、固件与网关的公开下载入口。仓库保留本说明和 LICENSE；固件、安装包、恢复包、补丁及校验文件全部作为 Release 附件发布，开发源码继续私有。

Public driver, firmware and gateway downloads for FluentControl. This repository keeps this README and LICENSE; firmware, installers, recovery packages, patches and checksums are Release assets. Development sources remain private.

[发行列表 / Releases](https://github.com/chuanjianghe1024-cmd/FCS-Drivers/releases) · [FC](https://github.com/chuanjianghe1024-cmd/FluentControl) · [硬件模型 / Hardware models](https://github.com/chuanjianghe1024-cmd/fc-sensor-models)

**当前仅完成发行仓库初始化，尚无可下载的正式固件。下列版本及文件名均为规则示例，不代表已经发布。**

**The distribution repository is initialized; no production firmware is available yet. Versions and filenames below are naming examples, not published releases.**

## 新设备通电配对预览 / Wireless first use

使用配套开发固件及逐板独立制标的 C3 时，首次认领只需接通电源。无需 USB 数据连接、额外网关、账号或公网。**机身 Wi-Fi 码请用系统相机扫描，网关一次性码请用手机应用扫描。** 当前为开发预览，尚未发布配套正式包。请勿将其他型号的开发板当作已制标的 FCS 设备。

1. 用系统相机扫随板标签，或按标签密码连接对应的热点（例如 `FC-WU-DRW-NA`）。新版每台板使用独立的 10 位随机密码。在通电后 10 分钟内用系统浏览器打开 `http://192.168.4.1/`，只在自己的可信设备热点中访问。核对板号并明确认领。
2. 认领后可预览本地光照。先保存机主文件到安全的本地目录，再设置家庭 Wi-Fi。每次认领会生成本次归属专用的网关热点名和密码，按需开启。网关名保留机身标签的首尾字母，中段改变。最多接入 4 台设备，签名读取仍需另外授权。请在 3 分钟内完成，设备联网后热点约 20 秒关闭。不要上传、转发机主文件或把含有密码的二维码发到公开问题中。
3. 需要桌面或手机长期订阅时，按[本地网关和手机配对指南](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-ownership.md)导入机主文件。发现附近设备不代表已授权。局域网配对不会启用云上传或远程控制。
4. 已绑定的二手设备可由获授权的持有人通过可信电脑 USB 核对完整板号、确认强制清空。抹除不可撤销，无需原账号。新版普通清空恢复机身默认网络与密码，清除原有的家庭网络设置、机主授权和专属网关密码。旧版以电脑显示为准。知道默认密码的附近人员可能抢先认领，请在可信地点清空后立即认领，或通过 USB 完成。完整重装会擦除配对文件。来源不明的设备请先核对硬件和固件。

A newly labelled C3 starts its own password-protected setup network on power-up. Use the system camera for the Wi-Fi label, confirm the board ID at `http://192.168.4.1/`, save the owner file privately, then optionally configure Wi-Fi. No PC or account is required to claim. A previously bound board needs an explicit physical USB wipe for forced transfer. A normal wipe restores the same printed network and password. Anyone nearby with the default password can claim the unowned board, so complete transfers in a trusted location. Each claim generates a separate optional local Gateway network, with access to data still subject to individual grants. Reinstalling the entire firmware erases the label file. The phone app uses a separate short-lived Gateway QR for subscriptions. This is a development preview, with no public firmware release.

同批交付的设备可用批量制标为最多 64 台分配不重复的首音节和不重复的尾音节。机身码只负责连接设备热点，不包含软件下载地址。Windows 上启动本机 FCS Gateway 并插入 USB 数据线后可自动发现，必要时点“扫描 USB / 局域网”。发现设备不会触发认领或清空。

## 设备归属与二手交接预览 / C3 ownership and resale

新开发版 C3 使用原厂硬件编号识别主板，每次清空后重新认领都会产生不同的授权。检测到 Wi-Fi 断开或重连会清掉板内采样缓存，保留机主设置。陌生网关只能发现设备。借用网关时单独授权，默认仅本地读取。买到未清空的设备时，请先通过可信电脑核对实物编号，经 USB 明确清空后再配网。怀疑固件被改动时优先用可信恢复包完整重装。原机主需另行停用已有云连接。尚待实机验证，未发布固件。

[认领、撤权与交接 / Claim, revoke and transfer](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-ownership.md)

The preview retains the factory device ID and default Wi-Fi label while rotating owner, reader and Gateway credentials after a wipe and a fresh claim. A detected Wi-Fi reconnection clears board samples and preserves ownership. Only the owner can grant another Gateway access. Before using a second-hand board, clear it offline over USB. Use trusted recovery firmware if its origin is uncertain. Old cloud links require separate retirement. No firmware release or live service is included.

### 光照原型机与换主 / Light sensor handover

配套开发版只在本板出厂标签明确预设 BH1750 时，才在普通 USB 清空后重建标准光照模块。用户添加的模块、采样设置和旧授权全部清除。旧版未记录出厂地址时需要手动安装。完整重装会擦除标签和预设，先通过 USB 认领。Windows 同机遇到本板旧机主凭据时，可在核对空板状态后点“USB 重新认领”，手动输入完整板号。无线导入不会替换凭据。请使用同一测试批次的安装器及其内置 Gateway，旧正式版 v0.3.145 无法签名读取这一代固件。仅供预览，尚无公开测试包或实机验收结论。

A normal USB transfer restores only an explicitly provisioned factory BH1750. User bindings and grants are cleared. Full recovery removes the label and preset. Reclaim over USB, reinstall the sensor and select it again in FC. On the same Windows PC, confirm the full device ID to replace that board's stale owner file. Use the matching preview Setup with its bundled Gateway. Hardware validation and public downloads are pending.

[配套 Gateway 操作说明 / Gateway instructions](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/a4e596d78822df49be4a6de39fae088ee212b102/docs/fcs-ownership.md)

## 离线采样与可选同步预览 / Offline sampling and optional sync

新版 C3 在传感器转换完成时记录时间。USB 校时无需公网，未校时时网关标记估算时间。Windows、Linux 和 NAS 可单独开启本地记录。手机与 S3 可分别授权上传汇总，默认关闭。断网补传只进入历史。S3 待传数据保存在内存，断电会清空。目前没有配套公开固件或已部署的在线服务。

[本地记录、校时与验证 / Local recording, clock setup and verification](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/6a51605463ab218b0fdd60f5ab88c40e90de3621/docs/fcs-history.md)

The C3 records conversion time at the source. An offline USB clock sync enables UTC timestamps. Windows, Linux and NAS can keep a local journal. Direct uploads from a phone or S3 require separate grants. Uploads are disabled by default. The S3 queue is volatile. Hardware acceptance and public firmware distribution are pending.

## 神牛 LE300Bi 蓝牙桥开发预览 / Godox LE300Bi BLE bridge preview

FCS C3 SuperMini 或 ESP32-S3-BOX-3 提供蓝牙连接，Windows/Linux 本机 Gateway 适配器经 USB 扫描灯具、读取状态和执行照度联动。先验证扫描和联动预览。已有 App 绑定请保留，配网会改变网络归属。尚待实机验证，本仓库暂无此功能的固件下载。

[本机适配器与验证指南 / USB adapter and test guide](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/c2578b27f12de50b80f7402801356c3c510160da/docs/fcs-godox.md)

The optional host adapter uses the board's Bluetooth radio. Scan and preview lux presets before provisioning. Preserve existing app bindings. Hardware testing and a public firmware release are pending.

## S3 桌面助手开发预览 / S3 desktop assistant preview

ESP32-S3-BOX-3 使用独立固件和板载触屏、麦克风、扬声器。它能独立读取本地 C3 信号，也能挂到 Windows 或 Linux Gateway。语音问答需另行配置主机服务。请核对板型，勿用 C3 恢复包刷写 S3。暂未发布 S3 固件，实机验收待完成。

- [两种模式与验证步骤 / Setup and acceptance](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/8ec4b58f267dab0cd8268666cd24e4f2f2679e22/docs/fcs-terminal.md)
- [USB 配置与自检 / USB diagnostics](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/8ec4b58f267dab0cd8268666cd24e4f2f2679e22/docs/fcs-terminal-usb.md)
- [输入输出模块和配置示例 / I/O profiles](https://github.com/chuanjianghe1024-cmd/FluentControl/tree/8ec4b58f267dab0cd8268666cd24e4f2f2679e22/examples/fcs-terminal)

The stock ESP32-S3-BOX-3 can act as a local read-only Gateway or attach to a Windows or Linux parent. Voice queries require an optional host service. The linked preview includes profiles and instructions. The BOX-3 requires its own firmware and cannot use a C3 recovery image. Hardware validation and a public firmware download are pending.

## C3 通用硬件模块开发预览 / C3 module preview

同一款 FCS ESP32-C3 SuperMini 固件支持 BH1750 光照、SHT40 温湿度、门磁或按钮、PIR 人体感应。配套 Windows Gateway 在“硬件模块”中通过 USB 安装预设或导入 `.fcsmodule`、试读、调整后台采样和卸载。未预装或完整重装后再手动安装所需模块。清单仅绑定内置驱动，不能单独刷机。没有新增 PCB 要求。

- [接线与开发规范 / Wiring and specification](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/1e7d10e7c54e4fa1685d79997f96b0ed4606d1c8/docs/fcs-hardware-modules.md)
- [四种清单示例 / Example manifests](https://github.com/chuanjianghe1024-cmd/FluentControl/tree/1e7d10e7c54e4fa1685d79997f96b0ed4606d1c8/examples/fcs-modules)

上述链接固定到开发预览版本。尚未发布配套固件，实机验收待完成。请按后续 Release 标注的硬件版本、固件和 Gateway 配套使用。

The linked preview describes four built-in inputs on the same FCS SuperMini firmware. Use matching Windows Gateway builds over USB to install a preset or manifest, test readings, configure individual sampling and remove modules. Boards without a factory preset and fully reinstalled boards start empty. The example files only bind drivers. Compatible downloads and hardware acceptance are pending.

## 自制与验证

自制流程由三个公开入口组成，无需访问私有开发仓库：

| 入口 | 下载内容 | 用途 |
| --- | --- | --- |
| [FC · FluentControl](https://github.com/chuanjianghe1024-cmd/FluentControl/releases) | Windows 桌面端 Setup / MSI | 查看光照、配置设备与显示器自动调节 |
| [FCM · 硬件模型](https://github.com/chuanjianghe1024-cmd/fc-sensor-models) | 模型项目内的 STL / STEP / 3MF、装配说明 | 打印外壳、试装与组装 |
| [FCSD · FCS Drivers](https://github.com/chuanjianghe1024-cmd/FCS-Drivers/releases) | 对应产品的固件、恢复包，以及按需使用的 Gateway | 安装设备程序、接入和恢复 |

FCM 对应 `fc-sensor-models`，FCSD 对应 `FCS-Drivers`；这些简称不改变仓库地址。这里的“驱动”包含烧录到传感器上的固件；Gateway 是运行在电脑上的接入组件，两者不是同一个安装包。各自版本独立，以发行说明中的兼容范围配套选择。

1. **选型并下载**：先确认 FCSD 存在适配板型与传感器的完整固件包，再选 FCM 对应模型版本。当前新自制方案面向 ESP32-C3 SuperMini + BH1750/GY-302；不要仅凭“C3”名称判断兼容。
2. **焊接与初检**：依照该硬件项目已经核实的公开接线/装配说明操作，检查供电、焊点、短路和绝缘。接线说明随硬件资料维护，Release 不重复列接线表；缺少已核实说明时不要猜 GPIO。
3. **安装固件**：从 FCSD Release 的 Assets 获取完整包，核对校验文件，按随包说明首次安装并验证设备身份。若该版本要求 Thonny / MicroPython，使用它指定的板型、基础固件和版本；不要把任意 ESP32-C3 当作已确认的 FCS 设备执行恢复。
4. **打印与装配**：从 FCM 模型目录的 `print/` 取文件，先试打一套并干装，检查 USB、感光孔和焊线空间；先验证读数，再最终固定。通用 3MF 不等于已配置的生产摆盘。
5. **接入 FC**：安装发行说明列为兼容的 FC 版本，连接设备并选择光照来源。Gateway 仅在接入路径需要且未提供兼容版本时单独下载；FC 安装包若已包含兼容 Gateway，就无需重复安装。独立使用或其他平台以 FCSD 实际提供的附件和说明为准。
6. **验证后启用**：先保持自动调节关闭，确认设备身份、光照读数随遮挡/照明变化、断开后显示离线、重连后恢复；再确认显示器可手动调光，显式开启自动亮度并检查上下限、HDR 限制和手动接管。记录 FC、固件、Gateway（如用）、模型版本及测试结果。

**当前状态：FCSD 尚无已发布附件，因此上述完整下载自制流程尚未开放。** FC 的已发布版本、开发分支功能和未来固件包不能视为同一套已验证组合；公开的完整接线/首次安装资料、首个固件及按需 Gateway 包、实机联调仍需补齐。L7 外壳实物配合及生产摆盘也仍待验证。下载 GitHub 自动生成的 Source code ZIP 不能代替固件包。


## DIY assembly and validation

The DIY workflow uses three public entry points; access to the private development repository is not required:

| Entry | Downloads | Purpose |
| --- | --- | --- |
| [FC · FluentControl](https://github.com/chuanjianghe1024-cmd/FluentControl/releases) | Windows desktop Setup / MSI | View light readings, configure devices and automate monitor controls |
| [FCM · Hardware models](https://github.com/chuanjianghe1024-cmd/fc-sensor-models) | Project STL / STEP / 3MF files and assembly guides | Print, trial-fit and assemble the enclosure |
| [FCSD · FCS Drivers](https://github.com/chuanjianghe1024-cmd/FCS-Drivers/releases) | Product firmware, recovery packages and Gateway when needed | Install device software, connect and recover devices |

FCM refers to `fc-sensor-models`; FCSD refers to `FCS-Drivers`. These abbreviations do not rename the repositories. “Drivers” includes firmware installed on the sensor; Gateway runs on the computer and is a separate component. Products version independently; select a compatible combination using the release notes.

1. **Choose and download**: first confirm that FCSD has a complete firmware package for your board and sensor, then select the matching FCM model revision. New DIY builds target ESP32-C3 SuperMini + BH1750/GY-302. The “C3” name alone does not establish compatibility.
2. **Solder and inspect**: follow verified public wiring/assembly instructions for that hardware project; check power, joints, shorts and insulation. Wiring belongs in hardware documentation and is not repeated in Release tables. Do not guess GPIO assignments when verified instructions are missing.
3. **Install firmware**: download the complete package from FCSD Release Assets, verify its checksums and follow its first-install instructions, including device identity verification. If it requires Thonny / MicroPython, use the specified board, base firmware and version. Do not run FCS recovery on an arbitrary ESP32-C3.
4. **Print and assemble**: use the FCM project's `print/` files. Trial-print one set and dry-fit it, checking USB access, the light aperture and wire clearance. Verify readings before final bonding. Generic 3MF files are not configured production plates.
5. **Connect to FC**: install a compatible FC version identified in the release notes, connect the device and select its light source. Download Gateway separately only when your connection path requires it and a compatible copy is not already provided. An FC installer that bundles a compatible Gateway needs no duplicate installation. Standalone or other-platform use depends on actual FCSD assets and instructions.
6. **Validate, then enable**: leave automation off initially. Verify device identity, readings that respond to light/shade, offline status after disconnect and recovery after reconnect. Confirm manual monitor brightness control before explicitly enabling automation; check limits, HDR restrictions and manual override. Record the FC, firmware, Gateway (if used) and model versions with test results.

**Current status: FCSD has no published assets, so the complete download-and-build workflow is not available yet.** Released FC versions, development-branch features and future firmware packages are not a single validated combination. Complete public wiring/first-install instructions, initial firmware and any required Gateway packages, and physical end-to-end validation remain pending. L7 physical fit and production plates also need validation. GitHub's generated Source code ZIP is not a firmware package.


## 短名称 / Short names

按功能、形态或稳定特征命名，不把主控、传感器列表、接线、日期堆进文件名。名称用短小写英文词，尽量一个词；品牌展示可用首字母大写。同一名称一旦发布，就固定指向同一产品系列，不复用于无关硬件。

Name products by function, form or a stable characteristic. Do not concatenate MCUs, sensor lists, pin assignments or dates. Prefer one short lowercase English word; capitalize it for display. Once released, a name identifies a stable product family and must not be reused for unrelated hardware.

| 名称 / Name | 定位 / Purpose | 文件示例 / Example asset |
|---|---|---|
| **Lux** (`lux`) | 当前环境光传感器固件 / Current ambient-light sensor firmware | `lux-v0.1.0.zip` |
| **Gateway** (`gateway`) | 独立网关发行系列 / Standalone gateway distribution family | `gateway-v0.1.0-win-x64.zip` |

Lux 当前目标是 ESP32-C3 SuperMini + BH1750/GY-302；这只是产品目标，不代表完整固件已完成实机验收。具体板型、闪存和固件基础版本由对应 Release 与包内清单明确限定，不凭名称推断兼容。

Lux currently targets ESP32-C3 SuperMini + BH1750/GY-302. This identifies the target, not completed hardware acceptance. Each Release and package manifest must specify exact board revisions, flash requirements and runtime/base firmware; the name alone does not establish compatibility.

## 版本与附件 / Versions and assets

- 版本为 `主.次.修订`：不兼容的协议、配置或安装/升级变化升主版本；兼容的新功能升次版本；兼容修复升修订号。升前一位时后位归零。开发阶段从 `0.1.0` 起，首个满足明确验收范围的稳定版再用 `1.0.0`；0.x 的不兼容变更升次版本并明确说明。
  
  Use `major.minor.patch`: bump major for incompatible protocol, configuration or install/upgrade changes; minor for compatible features; patch for compatible fixes. Reset lower components when bumping. Begin development at `0.1.0`; use `1.0.0` for the first stable release meeting its stated acceptance scope. During 0.x, bump minor for breaking changes and document them.

- Release 标题：`Lux v0.1.0`；Git tag：`lux/v0.1.0`；默认附件：`lux-v0.1.0.zip`。各产品独立编号，不与 FC 桌面端或外壳版本强行同步。
  
  Release title: `Lux v0.1.0`; Git tag: `lux/v0.1.0`; default asset: `lux-v0.1.0.zip`. Products version independently from the FC desktop app and enclosure revisions.

- 初装/恢复尽量放在一个完整包中，避免重复文件；确需单独产物才加短后缀，如 `lux-v0.1.0-recovery.bin`。扩展名必须匹配真实格式，不能把 Python 包改成 .bin。
  
  Prefer one complete package for installation/recovery. Add a short suffix only for a genuinely separate artifact, such as `lux-v0.1.0-recovery.bin`. Extensions must match real formats; a Python package cannot simply be renamed .bin.

- 测试版用 `v0.2.0-rc.1`，GitHub 标记 Pre-release；正式版不带测试后缀。文件名用连字符和点，不使用空格、中文或日期。
  
  Use `v0.2.0-rc.1` for a release candidate and mark it as a GitHub prerelease. Stable versions have no prerelease suffix. Use hyphens and dots, not spaces, Chinese characters or dates in filenames.

- 一版只修了问题，也发布新修订号和完整包，不覆盖旧附件。只有确有增量更新机制时才发布补丁，例如 `lux-v0.1.1-patch.zip`；简介与清单必须列允许的源版本、目标版本及恢复办法。
  
  Publish a new patch version and full package for fixes; never overwrite old assets. Only provide an incremental patch when an actual patch mechanism exists, e.g. `lux-v0.1.1-patch.zip`. Notes and manifest must identify allowed source versions, target version and recovery procedure.

- 同功能有不兼容硬件变体时，不能都叫同一个下载文件。优先让一个包带明确选择/识别机制；否则分配短且永久的变体别名，如 `lux-mini`、`lux-pro`（仅举例，不能暗示未实现功能），分别编号。平台/架构仅在网关等确实需要区分时加后缀。
  
  Incompatible hardware variants must not share an ambiguous download name. Prefer one package with explicit selection/identification; otherwise assign short permanent aliases such as `lux-mini` or `lux-pro` (examples only, not feature claims), with independent versions. Add platform/architecture suffixes only where needed, such as gateway binaries.

## 每版简介与清单 / Release notes and manifest

接线在硬件定型时确定，发行说明与包内清单不重复记录；相关资料由开发或装配文档维护。

Wiring is fixed when the hardware design is finalized and is not repeated in Release notes or package manifests; development or assembly documentation maintains those details.

每个 Release 用中英双语简介，写清以下信息；包内 `manifest.json` 保留相同兼容数据供工具读取。不要在仓库根目录另存每版文件。单个裸固件无法内含清单时，作为同版附件提供产品专属清单。

Use bilingual Release notes with the following information, and repeat compatibility data in a package-level `manifest.json` for tooling. Do not keep per-version files in the repository tree. For a bare firmware image, provide a product-specific manifest as a sibling Release asset.

| 内容 / Field | 要求 / Requirement |
|---|---|
| 功能 / Function | 用途、实际支持功能 / Purpose and implemented capabilities |
| 硬件 / Hardware | 主控、精确板型/硬件修订、传感器、闪存要求 / MCU, exact board/revision, sensors, flash requirements |
| 依赖与兼容 / Dependencies | 基础固件/运行时、协议及已验证的 FC/FCS 范围 / Base firmware/runtime, protocol and tested FC/FCS range |
| 安装与升级 / Install and upgrade | 初装、升级、保留/清除配置、恢复；补丁源版本 / First install, upgrade, configuration retention/reset, recovery and patch source versions |
| 验证 / Validation | 实测设备、已测/未测项及限制 / Tested hardware, completed/pending checks and limitations |
| 来源与完整性 / Provenance | 私有构建的可追溯编号、产物版本、SHA-256 / Traceable private build identifier, artifact version and SHA-256 |
| 使用条款 / Terms | 该产物的许可证或分发条款 / Artifact-specific license or distribution terms |

只上传审核过的发行产物和 `SHA256SUMS.txt`，不上传源码归档、凭据、个人配置或内部日志。发行仓库的 tag 只标记公开发布记录，真实构建来源单独追踪；GitHub 自动生成的 Source code ZIP/TAR 只包含仓库说明和许可等文件，不是固件。发布包若包含 .py，它本身就是可见代码，必须在发布前确认范围。

Upload only reviewed release artifacts and `SHA256SUMS.txt`, not source archives, credentials, personal configuration or internal logs. Tags in this distribution repository identify public release records; track the actual build source separately. GitHub's automatically generated Source code ZIP/TAR contains repository documentation and license files, not firmware. Any .py files included in a package are visible code and must be reviewed for publication.

多产品共享本仓库时不要把全局 Latest 当成每个产品的最新版；按产品 tag 前缀查找对应稳定版。已发布标签和附件不可改写；更新使用新版本。公开下载不自动授予商业使用权，以每版实际附带条款为准。

For multiple products, do not interpret the repository-wide Latest as the latest version of every product; select stable releases by product tag prefix. Never rewrite published tags or assets; publish a new version. Public download does not itself grant commercial-use rights; consult the terms shipped with each release.

## 使用许可 / Usage license

当前采用 [PolyForm Noncommercial 1.0.0](LICENSE)，允许许可定义范围内的非商业使用、修改和分发，包括条款列明的教育、科研、慈善等机构用途；不限于个人自用。不授予一般商业用途，其他用途需相关权利人另行授权。分发须遵守许可及声明保留要求。第三方内容和此前合法取得的授权保持有效。这是源码/设计可见的非商业许可，不是 OSI 开源许可；摘要不增加或替代 LICENSE 的条款。

The current license is [PolyForm Noncommercial 1.0.0](LICENSE). It permits noncommercial use, modification and distribution as defined by the license, including the listed educational, research and charitable organization uses; it is not limited to personal use. General commercial use is not granted; other uses require separate permission from the relevant rightsholders. Follow the license and notice requirements when distributing. Third-party terms and previously lawfully obtained grants remain effective. This is a source/design-available noncommercial license, not an OSI open-source license; this summary does not add to or replace LICENSE.

后续官方发行包须有权按所声明条款分发，附 LICENSE.txt 和第三方许可/声明；中英发行说明与 manifest.json 使用 PolyForm-Noncommercial-1.0.0 并注明适用范围。核对私有构建来源的实际许可；公开 README 不自动重授权私有源码或第三方组件。历史包沿用各自条款，不改写既有附件。本次不创建 Release。

Future official artifacts must be eligible for distribution under the stated terms and include LICENSE.txt and third-party licenses/notices. Bilingual release notes and manifest.json use PolyForm-Noncommercial-1.0.0 and state scope. Verify the actual private build-source license; this README does not automatically relicense private sources or third-party components. Historical packages retain their terms and assets remain unchanged. This change creates no release.


## Gateway OPC UA 预览状态 / OPC UA preview status

Gateway 的 OPC UA 适配器已进入开发预览（[实现与说明](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-opcua.md)）：可配置只读信号目录、实时变化订阅与一级网关挂载，需显式交换并信任应用证书。C3 固件协议不变；共享、云上传仍由用户主动选择。当前尚无 FCSD OPC UA 发行附件，FC 的既有安装包也不因此自动具备此功能。开发构建和 CI 不等于真实 C3、Windows USB、NAS/Pi 已完成验收。

The optional Gateway OPC UA adapter is in development preview: explicit read-only signals, change subscriptions and one-hop mounts with certificate trust. C3 firmware remains unchanged, and sharing/cloud upload stay opt-in. FCSD has no OPC UA release asset yet, and existing FC installers do not gain the feature automatically. Development builds and CI do not establish physical C3, Windows USB or NAS/Pi acceptance. See the linked implementation guide for setup and current limits.


## Gateway CAN / ROS 2 预览状态 / CAN and ROS 2 preview

Gateway 开发分支已加入只读 CAN/SocketCAN、ROS 2 指定话题接入与 FCS 遥测输出，外部节点共用设备/传感器/信号目录。FC 继续仅订阅，C3 固件不变。配置默认禁用；使用前须准备匹配的 CAN 适配器、接线/波特率与厂商报文资料，并明确设备接入许可及 Gateway 信号授权。具体步骤和限制见 [接入指南](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-adapters.md) 和 [PR #15](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/15)。

当前属于开发预览，FCSD 尚无对应发行附件；既有 FC 安装包不会自动新增这些功能。自动化软件测试与实体 CAN/机器人、C3、NAS/Pi 验收分别记录；没有 CAN 发送、通用总线解锁、车辆/机器人控制或硬实时保证。

The Gateway development branch adds read-only CAN/SocketCAN, explicit ROS 2 imports and FCS telemetry exports in a shared resource catalog. FC remains a subscriber and C3 firmware is unchanged. Disabled by default; hardware, message definitions, owner/vendor permission and Gateway signal grants must be prepared separately. See the guide and PR for setup and exact-commit tests. FCSD has no corresponding release assets yet; existing FC installers are unchanged. Physical acceptance is pending. No CAN transmission, universal bus unlocking or hard real-time control is provided.


## 统一订阅与有线 ROS 2 / Shared subscriptions and Ethernet ROS 2

最新开发预览将 FC、Gateway 脚本、ROS 遥测与 OPC UA 本地导出接到同一 Gateway 订阅核心，共享采集、时间和有效状态；ROS/DDS 与 OPC UA 保留独立协议适配。有线 ROS 2 通过以太网/IP 接入，CAN 继续走 SocketCAN。C3 固件及恢复方式不变。见 [PR #16](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/16) 与 [部署及实测指南](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-subscriptions.md)。

客户端与 Gateway 需要配套预览版本，旧安装包不会自动获得新 API。软件测试包含跨两个独立容器网络节点的真实 DDS；实体网卡、网线/交换机、机器人及 FC 联动仍待验证。此仓库仍无对应正式附件，不把 CI 预览包当成已验收固件。

The latest preview shares Gateway acquisition, timestamps and quality across FC, scripts, ROS telemetry and local OPC UA exports while keeping protocol adapters separate. Wired ROS uses Ethernet/IP; CAN retains SocketCAN. C3 firmware and recovery are unchanged. Match preview client/Gateway versions; existing installers do not gain the new API. Cross-container DDS tests are separate from physical NIC/cable/switch, robot and FC acceptance. No production release assets are added; see the linked PR and guide.


2026-11-05 预览修复：已复现并修复未知外部订阅导致 Host 停止、同源多 ROS 话题产生重复订阅，以及重叠适配器授权覆盖设备归属。新增来源失效隔离、ROS 多话题独立质量、双向授权顺序及整批越权拒绝回归；实现见已合并的 [PR #15](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/15) / [PR #16](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/16)，已于 2026-11-24 合入 main，不创建发行附件。原逐信号时间戳修复保留。请以 PR 最新提交的 CI 为准；C3 固件不变，实体联调仍待验证。

Preview fixes reproduce and address unknown-source Host termination, duplicate ROS selectors when one source feeds multiple topics, and overlapping adapter grants replacing device ownership. Regression tests cover isolation, independent output quality, grant ordering and atomic rejection of unauthorized batches. PRs #15/#16 were merged into main on 2026-11-24; no release assets or C3 firmware changes. Per-signal timestamp handling is retained; check exact-commit CI separately from physical acceptance.


## C3 小节点与接入桥预览 / Wireless bridge preview

ESP-NOW 小节点与 BTHome v2 接入桥的首版实现已于 2026-11-24 合入 main，配套 Gateway 复用现有外部设备授权及实时订阅。固件实现保留在私有 FCS 仓库；公开的部署说明、配置示例和 Gateway 代码见 [FluentControl PR #22](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/22) 与 [接入指南](https://github.com/chuanjianghe1024-cmd/FluentControl/blob/main/docs/fcs-wireless-bridge.md)。

这是未发布预览，本仓库现有 Release 不包含此功能；没有新增/替换附件或标签。需要配套开发固件、USB 配对和显式启动 worker。BTHome 首版仅支持选定的未加密 v2 广播子集，MAC 白名单不是身份认证；无线距离、共存、恢复和长期运行待实机验收，不支持多跳、通用 HA Bluetooth Proxy 或自动云上传。

The first C3 ESP-NOW/BTHome bridge implementation was merged into main on 2026-11-24 and remains an unreleased preview. It reuses Gateway grants and live subscriptions. Firmware sources remain private; public Gateway code and deployment examples are linked above. Existing driver releases are unchanged and do not include this feature. Matching development firmware, USB provisioning and an explicitly run trusted worker are required. BLE broadcasts are unauthenticated; physical RF/coexistence/recovery acceptance is pending. No release assets, tags, automatic sharing or cloud upload are created.

## 设备树与单板查看 / Device tree and local dashboard

新开发版允许一块已配网的 ESP32-C3 在可信局域网内独立提供只读状态页。使用配套开发固件后，可在手机浏览器打开 `http://<C3 的局域网 IPv4>:8766/` 查看光照、剩余资源和桥接节点状态。无需常开电脑。页面使用明文 HTTP，只适用于受信任的网络，请勿做公网端口映射。

集中管理仍由 Windows 或 Linux Gateway 提供。FC 只需选择订阅信号。跨网关挂载和网站共享需另行授权，单板不会自动上云。详见 [FluentControl PR #29](https://github.com/chuanjianghe1024-cmd/FluentControl/pull/29) 的设备树与验证指南。本预览尚未发布，本次没有新增固件附件或更改恢复包，实机验收待完成。

A compatible development build lets a Wi-Fi configured ESP32-C3 serve a read-only light, resource and bridge status page at `http://<C3 LAN IPv4>:8766/` with the PC off. Use a trusted LAN only. The dashboard uses plain HTTP and must stay off the public internet. Windows or Linux Gateway provides central management, while FC selects a signal to subscribe to. Remote mounts and website sharing require explicit setup. A standalone board does not upload automatically. See the linked FC preview for validation steps. This documentation update ships no firmware or recovery binaries. Physical acceptance is pending.

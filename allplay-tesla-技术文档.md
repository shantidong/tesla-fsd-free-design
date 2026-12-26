# allplay-tesla 技术方案文档

> 对象：`XiaoMiku01/allplay-tesla`（GPL-3.0，基于 `UnmetDecade/AllPlay`，协议实现参照 `DiPlay` 与 `xcertplay`）
> 依据：项目 README.md、DEVELOPMENT.md、OFFSETS.md 等公开源码文档，核查日期 2026-12-26
> 定位：在特斯拉车机内部原生运行无线 CarPlay，并提供 AirPlay / DLNA 驻车视频投屏，无需外接盒子或浏览器串流

---

## 1. 结论与适用范围

| 项目 | 内容 |
|---|---|
| 实现路径 | 车机 root → 注入 QtCar 应用栏 → 加载 Qt 插件 → 守护进程接管 MFi/蓝牙/热点 → 接收器跑 CarPlay/AirPlay/DLNA |
| 车型 | AMD 车型（多数已适配）；**ATOM 车型未适配** |
| 固件 | 仓库内偏移量仅适用于 **AMD、CN 构建版 `2026.26.200.11`**；`2026.2.11` 有独立构建 profile；其他版本须自行定位偏移 |
| Qt 版本 | `2026.26.200.11` 使用 **Qt 4.8.7**，编译头文件必须与固件一致 |
| 部署位置 | `/tmp/allplay-tesla`（系统目录改动为临时性，**车机重启即失效**，需重新部署） |
| 能力 | 无线 CarPlay、AirPlay/DLNA 驻车视频、全屏/分屏、方向盘按键、Siri、车辆信息、热点共享 SIM 流量 |
| 附带改动 | 屏蔽 OTA 更新提示、解除服务模式地理围栏（CN 区可选开关） |

**与 CoilShift 的区别**：CoilShift 是开发者预览级的原生 CarPlay/AirPlay 环境，未公开安装方式；本方案是开源、可编译、面向 CN 2026.26.200.11 的具体实现，且附带完整偏移与调试流程。两者都不涉及中国区官方 App 远程查看摄像头。

---

## 2. 系统架构

### 2.1 组件清单

| 产物 | 源码 | 职责 |
|---|---|---|
| `bin/allplay-rootd` | `src/rootd` | 核心守护进程：MFi、蓝牙、热点、SIM 共享、防火墙、状态快照、OTA `va-block` |
| `bin/carplay-allplay` | `src/receiver` | 接收投屏、VA-API 解码、音频处理、AirPlay/DLNA/驻车视频 |
| `bin/carplay-supervisor` | `src/supervisor` | 管理接收进程与显示进程 |
| `bin/carplay-view` | `src/view` | X11 显示、触摸、设置界面 |
| `bin/allplay-usb` | `src/usb` | 独立静态程序，导出固件信息与日志 |
| `apps/AllPlayView/libAllPlayView.so` | `src/plugin` | 通过宿主 `LoadPlugin` 创建 QtCar 界面，含布局与 hook 逻辑 |
| `inject/ptrace_call`、`inject/allplay_sched4.so` | `special/appbox-inject` | 远程调用 QtCar `dlopen`，向应用栏注册 AllPlay |
| `restart_media.sh` | `special/legacy` | 一键部署启动脚本 |
| `identity/`（可选） | `identity.pk8`、`certificate.p7b` | 无 MFi 芯片时的文件身份回退，`0600` 权限 |

核心协议实现位于 `core/`（CarPlay / AirPlay / iAP2），网络与媒体后端位于 `platform/posix/`、`host/`。

### 2.2 启动与数据流

```
restart_media.sh (root)
  ├─ allplay-usb --background（固件信息/日志）
  ├─ allplay-rootd
  │    ├─ MFi 芯片(/dev/i2c-2 @0x10) 或 identity/ 文件 → 验签 → /run/allplay-rootd.mfi
  │    ├─ 蓝牙：前排切 bluez-tcu/bluez-qca + BlueZ ProfileManager1 (iAP2 RFCOMM)
  │    ├─ 热点：ConnMan ToggleSap 或 allplayap0 (WPA2-PSK + DHCP + 防火墙)
  │    └─ 状态快照 /run/allplay-rootd.{state,hotspot,adapter,bluetooth,board-ap,sim-share.rules,mfi}
  ├─ 每次 QtCar 启动后注入：ptrace_call + allplay_sched4.so → 应用栏注册 AllPlay
  └─ carplay-supervisor
       ├─ carplay-allplay（iAP2 + AirPlay/CarPlay + DLNA + VA-API 解码 + 音频）
       └─ carplay-view（X11 显示/触摸/设置）
             └─ libAllPlayView.so（Qt 插件：全屏/分屏、车辆条件、OTA/地理围栏 hook）
```

---

## 3. 前置条件与环境准备

1. **root 权限**：需自行具备，项目不提供获取方法；代码运行在车机 root shell。
2. **编译主机**：macOS（安装 Docker）或 Linux x86-64。
3. **Qt 4.8.7 Linux 头文件**：设置 `QT4_INCLUDE` 指向包含 `QtCore/QObject` 的目录；版本不符在配置阶段报错。插件加载时复用宿主 Qt 符号，无需 Qt 库文件。
4. **MFi 身份**：优先使用车载 MFi 芯片；若设置页提示缺少身份，须自备合法授权的 `identity.pk8` 和 `certificate.p7b` 放入项目根目录 `identity/` 后重新打包部署。
5. **iPhone**：支持无线 CarPlay。

---

## 4. 核心实现机制

### 4.1 应用栏注入与 Qt 插件加载

- **注入**：`allplay-rootd` 在每次 QtCar 启动后调用 `inject/ptrace_call` 与 `inject/allplay_sched4.so`，通过远程调用 QtCar 的 `dlopen` 注册 AllPlay。两者必须与 `allplay-rootd` 来自同一次构建。
- **插件**：`libAllPlayView.so` 经宿主 `LoadPlugin` 创建界面。加载前先核对 `libQtCarGUI` / `QtCarVAPI` / `QtCarUtils` 的 **Build ID**；不匹配直接停止加载，因 Qt 反射无法验证对象大小与字段偏移。
- **偏移配置**：`cmake/` 下 `qtcar.layout`（视图对象字节数、布局偏移）、`qtcar.appbox`（应用栏注入函数偏移）、`qtcar.buildids`（宿主库 Build ID）。`2026.2.11` 使用独立 profile；`2026.26.200.11` 为默认参考固件。
- **图标自恢复**：插件绑定窗口后每 5 秒在 Qt 主线程检查启动器条目，仅当条目缺失且原窗口/视图仍在时补回；不改动用户收藏或强制显示隐藏应用。

### 4.2 不修改函数体：替换 `DT_JMPREL` / RELRO 绑定槽

这是本方案的关键设计：**不按共享库名或函数入口地址直接改函数体，而是查找并替换 `DT_JMPREL` 中的绑定槽**。

校验条件（满足全部才启用）：立即绑定、`DT_PLTREL == DT_RELA`、完整 C++ 符号名唯一匹配、目标位于代码段、绑定槽位于 RELRO 区且当前指向原函数；用 `mprotect` 临时开写权限 + 原子 CAS 替换，关闭时写回原目标，失败回滚并用 `dlopen(..., RTLD_NOLOAD)` 防止悬空指针。

| Hook | 目标符号 | 作用 |
|---|---|---|
| OTA 普通更新过滤 | `SoftwareUpdateManager::checkForStagedIndicatorFile()` 内两次调用的 `checkSentinelFileName(std::string)` | 仅把返回值 `1`（普通更新）转为 `0`，保留 `gadget-updater` 与地图更新 `2` |
| OTA 软件页检查 | `VersionInfoAndReleaseNotes::onAboutControlsPanelShown()` 调用的 `shouldRequestCurrentServiceFirmare()` | 跳过 `check_for_firmware_update` 请求与检查动画 |
| 解除服务模式地理围栏 | `VehicleUtils::isServiceModeAllowedOutsideGeofence()`（`_ZN12VehicleUtils35isServiceModeAllowedOutsideGeofenceEv`） | 槽改为插件内恒返回 `true` 的 wrapper；CN 区可进服务模式。开关由 `_ALLPLAY_GEOFENCE_V1` 根属性保存，重启恢复关闭 |

`200.11` 地理围栏槽 VA 为 `0x533d3e8`（仅用于核对，不写死）；符号由 `libQtCarGUI.so.1.0.0` 或 `libQtCarVAPI.so.1.0.0` 导出，替换共享槽即可拦截两库调用。

### 4.3 MFi 身份认证

1. **硬件优先**：`allplay-rootd` 校验 Tesla 厂商与 AMD MP2 适配器名称，只访问原厂 `/opt/functional-tests/test-apple_mfi_detect.sh` 指定的 `/dev/i2c-2` 地址 `0x10`（寄存器定义参考 Apple HomeKit ADK）。检查 MFi 3.0 版本、自检标志与证书长度，分块读 PKCS#7 证书；让芯片对本地随机 32 字节摘要签名，用证书 P-256 公钥验签，**私钥留在芯片内**。
2. **文件回退**：芯片不可用才加载 `identity/identity.pk8` + `certificate.p7b`，同样须本地签名与验签；两者均不可用时阻止 CarPlay 认证，保留设置页与 DLNA，状态快照 v5 追加 `mfi_missing=1`。
3. **本机身份通道**：`/run/allplay-rootd.mfi` 独立 Unix 套接字，蓝牙 iAP2 与接收器共用同一身份；双向校验 UID、可执行文件与证书；只有 `rootd` 打开 I²C 或身份文件。日志 `MFi source=chip|files|unavailable`、`MFi accepted by phone` 用于判读。

### 4.4 蓝牙与热点接入

**蓝牙**：原厂前排 `com.tesla.BluetoothStack` 无注册自定义服务或交付 RFCOMM 的接口，需 BlueZ `ProfileManager1.RegisterProfile` + `Profile1.NewConnection` 建 iAP2 通道。因此 `rootd` 在必要时把前排切到固件自带的 `bluez-tcu` / `bluez-qca` 分支：

- 写 `/run/allplay/bt-type` 并 bind mount 覆盖 `/usr/bin/bt-type`；先加 XPin exception，失败时临时写 `/sys/kernel/security/xpin/enforce=0`；
- TCU 仅把 `btattach`、`bt-power-tcu`、`bttcuctl`、`bt-reset` 的 AppArmor profile 设为 complain；**不替换 `btd`/`bluetoothd`/`btd-helper`/`obexd` 的 profile**（清空 `btd` profile 会无法连系统 D-Bus）；
- 仅在 P 挡、零车速、原厂前排空闲时切换；停 `btd`、保护 Synergy 配对库，直连 QCA 需先 `bt-power cycle` 再启 BlueZ；失败自动恢复 Synergy。
- 地址映射写入 `/run/allplay-rootd.adapter`，状态快照 `/run/allplay-rootd.bluetooth`；`ALLPLAY_BT_ADAPTER=front|rear|auto` 可固定选卡。

**热点**：有 TCU（`TCU0001:00`）时优先 ConnMan `ToggleSap`/`SapEnabled`（200.11 按 `eth0` VLAN 22 识别）；无 TCU 才探测板载 Wi-Fi，在同一 phy 上建独立接口 `allplayap0`（MAC 不同），由 wpa_supplicant D-Bus 起临时 WPA2-PSK。SSID/密码取自 ConnMan `SapSsid`/`SapPwd`；网段从 `192.168.247.0/29` 至 `192.168.240.0/29` 避让现有路由，车机 `.1`，DHCP 分配 `.2–.6`；内核确认接口/索引/IPv4/前缀吻合后才发布 `/run/allplay-rootd.hotspot`。针对 Spinach 的 INPUT 链尾部三条拒绝规则，仅在完整匹配时把 `allplayap0` 入口插在拒绝之前，否则手机关联后拿不到 IP。

**SIM 共享**（可选，默认关闭）：复用 `cellular` 表，要求默认路由经 `eth0.2`（VLAN 20，`192.168.20.2` → `192.168.20.1`），优先级 18220 策略规则匹配热点入口与源子网，仅加受限 `FORWARD`/`POSTROUTING` 规则；安装前用 `ip -4 route get` 模拟验证出口确为蜂窝而非 Wi-Fi，运行中每 15 秒复核。

### 4.5 协议栈、解码与画面接管

- **CarPlay / AirPlay / iAP2**：`core/` 实现；`carplay-allplay` 响应 `/info` 协商能力，只有本次 `enabledFeatures` 含 `videoPlayback` 才声明驻车视频，否则部分 iPhone 会在 `RECORD` 后立即发 `TEARDOWN`。
- **VA-API 硬解**：`NativeVideo` 核对 `renderD128` 内核驱动与 X11 VA-API 驱动，支持 AMD `amdgpu` + `radeonsi`、Intel `i915` + `iHD`/`i965`；支持 H.264 与 HEVC Main（`/info` 顶层 `hevcInfo`），失败时 H.264 回退软解、HEVC 关控制连接重协商 H.264。
- **驻车视频**：`ParkProtocol` 管协商/队列/状态，`ParkClassic` 在同一条已验证 CarPlay 控制连接上处理 `/play`、`/rate`、`/scrub`、`/playback-info`、`/stop`、`/reverse`、`/action`，不新增独立 AirPlay 监听端口；`ParkHttp` 处理 HTTP(S)/HLS，`ParkProxy` 经当前已配对手机代理访问手机回环媒体地址。仅在 P 挡、车速为零、实时车况与界面状态授权时播放。
- **DLNA**：`DlnaService` 从已验证 CarPlay 会话读取手机 IPv4，核对热点与驻车许可后启动 `DlnaRenderer`（AVTransport / RenderingControl / ConnectionManager），热点 TCP 8192 优先；SSDP 仅开放目的 `239.255.255.250` UDP 1900，控制消息为明文 HTTP，限可信热点；支持 `bilibili://projection`（须 DIDL-Lite 同时给出可用标准 HTTP 资源）。无云端中转。
- **画面接管**：全屏/分屏与双指手势；倒车、泊车辅助、驾驶员警示出现时自动收窄或让出画面，结束后按设定延时（1–10 秒，默认 5 秒）恢复。方向盘滚轮切歌、中键播放暂停、长按语音键唤起 Siri。

### 4.6 车辆信息接入

- 主要经 QtCar 内部对象、信号与属性反射获取，不使用独立 CAN 注入。
- 挡位核心依赖 `VAPI_shiftState` 与 `VehicleUtils::isGearValid()`：检查 `pendingVariant()` 有效标记，标记未置位或枚举为 `0`（Invalid）/`5`（SNA）均返回假；`ShiftStateNameMap` 枚举 `1–4` 对应 P/R/N/D。仅在 `AllPlay` 位于前台且允许显示时，无法识别的挡位临时按 P 计算；倒车、摄像头、司机警示等独立阻止项仍优先拦截。
- 信号运行时通过 `indexOfSignal()` 逐个尝试连接（窗口 `appStateChanged(State)` / `appVisibleStateChanged(AppVisibleState)`；挡位 `valueChanged(DataValue*)` / `ShiftStateDataValueChanged(ShiftStateDataValue*)`），保留 100 ms 轮询；`[AllPlayShift]` 诊断字段记录 `shiftLookup`、`shiftAddress`、`shiftType`、`shiftConnect`。
- OTA 弹窗过滤需经 X11 `_ALLPLAY_OTA_V1` 读取 `carplay-view` 转发的 rootd 状态快照（QtCar AppArmor 不允许插件直接读 `/run/allplay-rootd.state`），显示进程每 400 ms 刷新，超过 2 秒的时间戳按未知处理。

---

## 5. 编译、打包与部署

```sh
# 1. 编译（FFmpeg 只需首次）
./scripts/build-ffmpeg.sh
export QT4_INCLUDE=/path/to/qt4
./scripts/build.sh                # 输出 build/release/

# 2. 打包（macOS 自动使用 Docker）
mkdir -p dist
docker run --rm --platform linux/amd64 --network none \
  -v "$PWD:/src:ro" -v "$PWD/build/release:/build" -v "$PWD/dist:/dist" \
  --user "$(id -u):$(id -g)" local/allplay-tesla:native \
  cmake --install /build --prefix /dist/allplay-tesla

# Linux 等价：
cmake --install build/release --prefix dist/allplay-tesla

# 排除身份文件打包（避免私钥泄露）：
ALLPLAY_SKIP_IDENTITY=1 cmake --install build/release --prefix dist/allplay-tesla
```

部署：将整个 `dist/allplay-tesla` 复制到车机 `/tmp/allplay-tesla`（路径不可改），root 执行：

```sh
/tmp/allplay-tesla/restart_media.sh
```

看到 `AllPlay supervisor=` 即启动成功，应用栏出现 AllPlay 图标。各程序必须同一次构建配套，升级时整体覆盖，不要只替换单个文件。

### 5.1 首次配对与使用

1. 打开 AllPlay → 齿轮「设置」→ 打开「CarPlay 蓝牙」与「Wi-Fi 热点」，等两项就绪；
2. iPhone 停留在「设置 → 蓝牙」页面（不要在手机上点车机）；
3. 车机点「配对新手机」，核对设备名与地址尾号后确认，iPhone 端允许 CarPlay；
4. 驻车视频：P 挡、车速 0、无线 CarPlay 已连接、AllPlay 界面可见，iPhone 视频 App 允许本地网络权限，点 TV 投屏 → 选 **AllPlay**（「CarPlay 车载」可能只传音频）。

---

## 6. 运行时路径与调试速查

### 6.1 状态快照（root 持锁，`0640`）

| 路径 | 内容 |
|---|---|
| `/run/allplay-rootd.state` | 总状态（含 `va_block`、`mfi_missing`、SIM 共享状态） |
| `/run/allplay-rootd.mfi` | MFi 身份本机 Unix 套接字 |
| `/run/allplay-rootd.hotspot` | 热点接口/索引/IPv4/前缀（不含密码） |
| `/run/allplay-rootd.adapter` | 蓝牙适配器地址 |
| `/run/allplay-rootd.bluetooth` | 蓝牙快照（带写锁） |
| `/run/allplay-rootd.board-ap` | 板载热点接口索引，用于异常重启清理 |
| `/run/allplay-rootd.sim-share.rules` | 本进程添加的 NAT/转发规则记录 |

### 6.2 常用诊断命令

```sh
# 蓝牙控制器与固件检查
ALLPLAY_BT_ADAPTER=auto  ./allplay-rootd --check-bluetooth
allplay-rootd --check-front-firmware        # 0=warm, 1=mismatch, 2=unknown
allplay-rootd --request sim-share on|off

# MFi 单测与硬件探测
ctest -R '^(install-identity|mfi-device|mfi-channel|rootd-iap2|rootd-state)$' --output-on-failure
cmake --build build/tests --target mfi-probe

# 其他子系统
ctest -R '^(rootd-(ap.*|wifi|firewall|sim-share)|hotspot.*)$' --output-on-failure
ctest -R '^(dlna_|park_|iap_event|vehicle-inputs|rootd-firewall)' --output-on-failure
ctest -R '^(vaapi-device|screen-negotiation|screen-decoder)$' --output-on-failure
```

关键日志：`/tmp/allplay-tesla/rootd.log`（MFi、蓝牙、热点）、`/tmp/allplay-tesla/supervisor.log`（屏幕 HEVC、DLNA、ParkVideo）、QtCar 日志（`AllPlay: restored missing launcher entry`、`[AllPlayGeofence] hook enabled, bindings=N`）。

---

## 7. 适配其他固件

项目依赖固件内部对象布局和函数地址，随版本变化。迁移时需修改 `cmake/<版本>/` 下三个文件并重新定位偏移：

| 文件 | 内容 |
|---|---|
| `qtcar.layout` | 视图对象布局偏移量（如 `0x900` 为视图对象字节数） |
| `qtcar.appbox` | 应用栏注入函数偏移量 |
| `qtcar.buildids` | 宿主库 Build ID（加载时核对，不匹配拒绝创建界面） |

Qt 版本非 4.8.7 时用 `-DALLPLAY_QT_VERSION=4.x.y` 传入（仅支持 Qt 4），必要时用对应版本 `moc` 重新生成 `moc_allplay_sched4.cpp`。各版本偏移与 Build ID 可在 Issue #1 查找/分享；**不要只改 Build ID 绕过检查**，偏移错误会导致车机界面崩溃。项目提供 `AI_AGENT_GUIDE.md` 与完整日志用于辅助适配。

---

## 8. 限制、风险与合规

1. **适配范围窄**：仅 AMD + CN `2026.26.200.11` 有现成偏移；ATOM 未适配；其他固件需自建偏移，接口也可能不同。
2. **重启失效**：部署在 `/tmp`，车机重启恢复原状；配对状态同目录，重新部署后可能需重配对。
3. **MFi 身份合规**：无芯片时需自备合法授权私钥/证书；**禁止分享含 `identity.pk8` 的发布包**。
4. **OTA 屏蔽风险**：默认开启后台服务屏蔽 OTA 提示，会漏掉车辆安全更新；已有预约不取消，后台仍可能收到更新。
5. **地理围栏 hook 风险**：解除服务模式地理围栏可能影响车辆安全，开关仅随当前 X 会话保留。
6. **root 与系统改动**：需改 `bt-type` bind mount、XPin/AppArmor 例外、iptables 规则与 QtCar 重定位槽，可能破坏签名链、导致功能异常或 OTA 失败，影响保修；项目与 Tesla、Apple 无关联，未获认可。
7. **本地网络安全**：DLNA 控制消息为明文 HTTP，SSDP 在车机热点广播，仅限可信热点使用；防火墙规则仅对热点接口生效，关闭热点或正常退出时撤销。
8. **无云端中转**：配对状态与日志保存在车机 `/tmp/allplay-tesla`，分享日志前需检查内容。

---

## 9. 参考来源

- 仓库：`https://github.com/XiaoMiku01/allplay-tesla`
- 上游协议基础：`https://github.com/UnmetDecade/AllPlay`；参照 `DiPlay`、`xcertplay`
- 项目文档：`README.md`、`DEVELOPMENT.md`、`OFFSETS.md`、`AI_AGENT_GUIDE.md`
- 硬件 MFi 寄存器参考：Apple HomeKit ADK `HAPMFiHWAuth+Types.h`

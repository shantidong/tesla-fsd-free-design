# 特斯拉车机合法自研技术指南

> 适用范围：自有车辆的第三方功能自研与技术学习（待开发）
> 核查日期：2026-12-26
> 原则：只做**功能扩展与本地配置**，不绕过付费授权、不篡改安全签名链、不用于公共道路违规操作

---

## 1. 边界定义

| 属于合法自研范畴 | 不属于本指南范畴 |
|---|---|
| 在自有车机上增加原生未提供的娱乐/互联能力（CarPlay、AirPlay、DLNA 投屏） | 绕过付费套件授权、伪造购买/订阅状态 |
| 读取与修改车机本地功能配置（带初值备份、回读校验、一键还原） | 篡改 AP/自动驾驶计算机的启动签名链或授权凭证 |
| 通过 U 盘触发建立本地 root SSH 通道，用于自检、日志导出、文件备份 | 向车辆总线注入未经验证的驾驶控制指令 |
| 研究 QtCar 插件加载、MFi 芯片认证、蓝牙/热点接入等系统机制 | 解除驾驶员监控、限速、区域合规等安全限制 |

**基本纪律**：操作前驻车、先备份原始值、先只读后写入；不修改涉及行车安全的配置项；明确知晓修改车机软件可能影响整车保修与 OTA 稳定性，风险自担。

---

## 2. 三条可核实的公开技术路线

### 2.1 路线 A：车机原生无线 CarPlay / AirPlay（`allplay-tesla`）

- 仓库：`https://github.com/XiaoMiku01/allplay-tesla`（GPL-3.0，基于 `UnmetDecade/AllPlay`）
- 能力：无线 CarPlay、AirPlay/DLNA 驻车视频投屏、全屏/分屏、方向盘按键、Siri、车辆信息、热点共享 SIM 流量
- 前置：AMD 车型、CN 构建版 `2026.26.200.11`、自有 root、Qt 4.8.7 头文件、MFi 芯片或合法授权身份文件
- 部署：`/tmp/allplay-tesla`，**车机重启后失效，需重新部署**；ATOM 车型未适配
- 关键机制：`ptrace_call` + `allplay_sched4.so` 注入应用栏 → `libAllPlayView.so` 经宿主 `LoadPlugin` 创建界面（加载前核对 Build ID）→ `allplay-rootd` 管 MFi/蓝牙/热点 → `carplay-allplay` 承载协议与 VA-API 硬解 → `carplay-view` 管 X11 显示
- 详细分析见同目录 `allplay-tesla-技术文档.md`

### 2.2 路线 B：本地 root SSH 通道与配置开关（`Tesla-USB-Root` 系）

- 仓库：`https://github.com/Kaiser-DMr/Tesla-USB-Root`；衍生 `https://github.com/SZK01010101010101/tesla-rootssh`
- 原理：车机固件 udev 规则读取 U 盘末尾第 `N-2` 扇区的 `E:REMOVE_CMD=...`（512 字节），拔盘时以 root 执行；脚本从本机 `HTTP:8000` 拉 `fixip.sh`，在车机起独立 `sshd:2222` 与 `revwatch.sh`，经反向 SSH 映射到电脑 `127.0.0.1:2200`
- 能力：配置开关表（`ldvs` 读全量、`sdv` 写并回读校验、320 项候选、初值 `initial_config.json`、改动 `config_changes.csv`、一键还原、导出 CSV）、自定义命令、文件管理（保存前 `.bak`）、Tailscale 远程入口
- 适用前提：车机固件支持 udev `REMOVE_CMD` 触发链且 `libblkid` 导出 `E:xxx` 环境变量；不同固件需实测
- 安全设计：反向 SSH `:2222` 仅 `rev` 用户 + 私钥、白名单仅允许转发 `127.0.0.1:2200/2201`；界面只监听 `127.0.0.1:8686`

### 2.3 路线 C：TLS/CA 信任机制研究（`mcu2-desktop`）

- 仓库：`https://github.com/MaizeShark/mcu2-desktop`，文档 `docs/mitm.md`
- 价值：公开记录车机 TLS 信任结构——车机程序使用自有 CA store；Tesla 客户端多按**文件路径**固定 CA（`/etc/ca.crt`、`/etc/tesla_motors-ca.crt`、`/etc/hermes-eng-ca/products-ca.crt` 等）；浏览器用 NSS 库（`/home/tesla/.pki/nssdb`）
- 用途：合法地观察与分析车机 HTTPS 流量、进行本地服务调试；文档同时明确列出二进制内置 pinning、双向 TLS（`/var/lib/car_creds/car.crt` + `car.key`）等防护边界
- 实测范围：Model 3 `2019.20.4.2`、Model S/X `2026.8.3`；新固件是否沿用同一结构需自行核实

---

## 3. 路线对比

| 维度 | A：allplay-tesla | B：root SSH / 配置开关 | C：TLS/CA 研究 |
|---|---|---|---|
| 目标 | 原生 CarPlay/AirPlay 投屏 | 配置读写与系统维护 | 流量分析与本地调试 |
| 是否需 root | 是 | 是 | 视环境（QEMU 镜像可离线） |
| 重启后 | 失效，需重部署 | `/home` 分区落地后可重连 | 依运行方式 |
| 硬件门槛 | AMD + 特定固件偏移 | udev 触发链 | 按车型/固件 |
| 主要风险 | 偏移错误致界面崩溃、屏蔽 OTA | 改错配置致功能异常 | 涉及 mTLS 与证书保管 |
| 授权合规 | 自制功能，不碰付费权益 | 仅改本地配置，建议只动已知项 | 仅用于自有车辆测试 |

---

## 4. 工程实践建议

1. **先只读后写入**：任何配置修改前先 `--dump` / 导出全量并保存初值，确认可还原再改动。
2. **版本绑定**：QtCar 类插件依赖 Build ID、对象布局与函数偏移；换固件必须重新定位，禁止强行绕过 Build ID 校验。
3. **最小权限与隔离**：本地服务只监听回环；测试用 MITM CA 与私钥仅存隔离环境，不随发布包分发；公开仓库中出现的第三方 CA 私钥一律视为已泄露，须自行重新生成。
4. **可回滚**：保留原始扇区备份、配置初值、`.bak` 文件；研究结束清理 `/home/tesla/fixip.sh`、`revwatch.sh`、`.ssh/sshd_tesla.conf` 与本机后台服务。
5. **不碰行车安全项**：不修改制动、转向、驾驶员监控、限速等与驾驶安全强相关配置；不在行驶中操作。

---

## 5. 参考来源

- `XiaoMiku01/allplay-tesla`：README.md、DEVELOPMENT.md、OFFSETS.md、AI_AGENT_GUIDE.md
- `UnmetDecade/AllPlay`（上游协议基础，参照 `DiPlay`、`xcertplay`）
- `Kaiser-DMr/Tesla-USB-Root`：README.md、`rootssh/README.md`
- `SZK01010101010101/tesla-rootssh`：README.md
- `MaizeShark/mcu2-desktop`：`docs/mitm.md`
- 特斯拉中国支持页「车辆安全防盗功能」（驾驶室摄像头隐私说明）
- 信任边界分析文档：MCU 与 AP 的硬件/签名链分离、离线闭环的形式化条件，只做原理与证据标注

---

## 6. 信任边界概念示意

自搭本地服务 ⇄ 车机 MCU 信任域（root + 本地信任锚），无外部网络参与，有效期/状态同步/证书信任在车机侧自洽。

![离线闭环与 MCU/AP 信任边界](offline-trust-boundary.svg)

图中仅表示架构层面的信任关系，不含实施步骤；「AP 是否独立校验来自 MCU 的授权」无公开可核实资料，标注为未核实项。

三条公开路线：allplay-tesla（原生 CarPlay/AirPlay）、Tesla-USB-Root / tesla-rootssh（U 盘 udev 触发 + 反向 SSH + 配置开关）、mcu2-desktop 的 `docs/mitm.md`（TLS/CA 信任结构与 mTLS 边界）。

---

## 7. 免责声明

本指南仅汇总公开技术资料与自有车辆功能自研的工程方法，与 Tesla、Apple 及文中各项目作者无隶属或授权关系；所有操作须在自有或获明确授权的车辆上进行，遵守当地法律法规，风险由操作者自行承担。

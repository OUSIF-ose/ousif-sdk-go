# ousif-sdk-go

> OUSIF Go SDK：连接器中台 Go 核心与客户端调用库。

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

## 关于 OUSIF

OUSIF 用适配器把厂商私有协议翻译为统一开放标准，让设备一次接入、全域互联，平台一次开发、多品牌即插即用。

- GitHub: https://github.com/OUSIF-ose ｜ Gitee: https://gitee.com/ousif
- 运行参考站点：https://152.136.39.242/ousif/
- 交流与调研演示：http://43.136.64.97/

## 本仓库定位

| 项目 | 内容 |
|---|---|
| 层级 | 开发者 SDK（Go） |
| 责任 SIG | Protocol SIG / Adapter SIG |
| 许可 | Apache-2.0 |
| 成熟度 | Go 核心为规划方向；当前参考实现栈见站点 |

## 与运行中台的对应

站点 v0.6.0 的运行环境是 Node.js 24 + React + SQLite WAL（单节点联调）。方案规划中的 Go 核心、PostgreSQL、EMQX、Kubernetes 与多租户集群**需要后续工程迁移与容量验收**，当前不代表已交付的生产能力。

SDK 应围绕站点已实现的契约设计：

- 设备身份与令牌鉴权；HTTPS JSON / WebSocket JSON / MQTT 5.0 桥 / Modbus TCP 只读桥
- 遥测消息 `message_id`、`boot_id`、递增 `sequence` 与 UTC ISO 8601
- 指令两阶段回执、幂等事务、控制租约代次、资源预留与任务时间窗

## 协议口径（V1.0 草案）

功能簇由命令、属性、事件三要素组成；能力 Level 1–3、数据保护 L0–L3 与一致性认证 L1–L4 分别声明。南向目标 Topic 为 `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`；18 位编码（2+4+12）是待标准会议共识的内部互联标识，厂商 SN 与法定识别码作为受控别名／引用。详见 `ousif-protocol-spec`。

## 参与共建

CLA/DCO 双轨；代码变更需单测、静态分析与安全扫描。开发者工具包：https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip 。GitHub/Gitee 通过镜像工作流对齐。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。

<!-- OUSIF-ENGLISH-SECTION -->
## English

> English companion for international contributors. The Chinese text above is the working source of truth; this section is maintained in sync with it.

**Scope:** OUSIF Go SDK repository: Go core and client library direction for the connector platform.

**Current state:** The Go core is a planned direction. The running reference stack is Node.js 24 + React + SQLite WAL; PostgreSQL, EMQX, Kubernetes and multi-tenant clusters require future migration and capacity acceptance.
**Contract to target:** device identity and token auth; HTTPS JSON / WebSocket JSON / MQTT 5 bridge / read-only Modbus TCP; telemetry `message_id`, `boot_id`, increasing `sequence` and UTC ISO 8601; two-phase receipts, idempotent transactions, lease generations, resource reservation and task time windows.
**Protocol baseline (revised blueprint):** capability clusters comprise commands, attributes and events; capability Level 1–3, data-protection L0–L3 and conformance-certification L1–L4 are declared separately. The target southbound topic is `ousif/{tenant_id}/{device_type}/{device_id}/{message_type}/{direction}`. The 18-character code (2+4+12) is a candidate internal interconnection identifier subject to standards-meeting consensus; vendor serial numbers and statutory identifiers remain controlled aliases or references. See `ousif-protocol-spec`.
**Toolkit:** [adapter kit v0.6.0](https://github.com/OUSIF-ose/ousif-cli/releases/download/adapter-kit-v0.6.0/ousif-adapter-kit.zip).

**Contributing:** Issues and pull requests are welcome. See [CONTRIBUTING.md](https://github.com/OUSIF-ose/.github/blob/main/CONTRIBUTING.md) and [ousif-docs/COMMUNITY.md](https://github.com/OUSIF-ose/ousif-docs/blob/main/COMMUNITY.md). Please label evidence as *implemented*, *simulated*, *pending integration* or *planned*; never present plans or simulations as certified results.

**License:** Apache-2.0.

**Mirrors:** [GitHub OUSIF-ose](https://github.com/OUSIF-ose) (international primary) | [Gitee ousif](https://gitee.com/ousif) (China mirror).

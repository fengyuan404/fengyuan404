<div align="center">

# 于丰源

**企业园区网 · 网络自动化**

网络工程大三在读 ｜ 找网络工程 / 网络运维实习

[邮箱](mailto:youfull@163.com) ｜ [GitHub](https://github.com/fengyuan404) ｜ [ShutterMap 在线体验](https://shuttermap.formyshot.icu) ｜ [ClipView](https://clipview.pages.dev/)

</div>

---

## 能做什么

- **园区网设计落地**：按部门与业务划分 VLAN / Trunk，接入—核心—出口三层标准化，15 台设备逐台配置并做故障切换验证
- **冗余与高可用**：MSTP 实例分组 + 双核心 VRRP 主备、LACP 链路聚合，任一点故障业务不中断
- **路由与出口管控**：OSPF 承载核心动态路由，全局 DHCP 集中分配，ACL 限制部门权限、Easy-IP 出网、静态 NAT 发布内网服务
- **Linux 服务器部署与运维**：Docker Compose 编排多容器服务，Caddy 自动签发与续期 HTTPS 证书，健康检查、数据卷持久化与定时快照回滚，SSH 密钥登录加固
- **脚本替代重复劳动**：Python 写采集 / 对账 / 巡检类工具，SQLite 落库，CLI + 本地面板

## 项目

### [enterprise-network-lab](https://github.com/fengyuan404/enterprise-network-lab) — 双核心冗余企业园区网

在华为 eNSP 上完整落地的中型园区网：5 个业务部门 + 独立服务器区，15 台设备（S3700 ×3 接入 · S5700 ×2 核心 · AR2240 出口）。

**技术难点**：MSTP 与 VRRP 的联动——按 VLAN 划分 MSTP 实例，让双核心既互为备份又分担负载，任一核心或任一条上行断开，业务都不中断。为此逐个场景做了断链、断核心、断聚合的验证并留了记录。

仓库含完整设计文档、逐设备配置、连通性与故障切换验证结果。

`eNSP` · `MSTP` · `VRRP` · `LACP` · `OSPF` · `ACL / NAT` · `DHCP`

### [ShutterMap](https://shuttermap.formyshot.icu) — 摄影机位工作台（已上线）

自部署的全栈 TypeScript 应用，跑在腾讯云 VPS（Ubuntu 24.04）上，从部署到日常维护都由自己完成。

**部署与运维**：

- Docker Compose 编排「应用 + Caddy」双容器；Caddy 自动申请并续期 Let's Encrypt 证书，提供 HTTPS 与反向代理；应用端口仅容器内网可达，不对公网映射
- SQLite 与图片 bind mount 至宿主机目录，容器重建、服务器重启不丢数据；配健康检查、启动顺序与 restart 策略
- SSH 改为 ed25519 密钥登录并关闭密码认证，云安全组仅放行 22 / 80 / 443；密钥与第三方 Key 只存服务器 `.env`
- cron 每日快照回滚实现演示数据自动复原；排查过 HTTP/3（QUIC / UDP 443）被安全组静默丢弃导致的页面白屏、Docker 端口发布绕过 UFW 等问题，并接入 GitHub Actions，每次推送自动执行 typecheck / test / build

`TypeScript` · `React` · `Hono` · `Docker` · `Caddy` · `Ubuntu` · `HTTPS`

源码：[fengyuan404/ShutterMap](https://github.com/fengyuan404/ShutterMap)

## 其他项目

| 项目 | 一句话 | 技术 |
| --- | --- | --- |
| [AllMyToken](https://github.com/fengyuan404/AllMyToken) | AI 编码平台的 Token 用量台账：归一化、去重、摆脱平台保留期 | Python · SQLite · CLI |
| [winaero-tweaker-zh](https://github.com/fengyuan404/winaero-tweaker-zh) ⭐10 | Windows 工具简体中文界面，1640 条人工翻译；原程序经 ConfuserEx 加固，改为运行时内存替换，不修改原版任何字节 | C# · .NET |
| [alaya-course-selection](https://github.com/fengyuan404/alaya-course-selection) | 选课系统后端，悲观锁防超选，含 E-R 图与 API 文档 | Java 17 · Spring Boot 3 |

## 技术栈

- **网络**：VLAN / Trunk、MSTP、VRRP、LACP、OSPF、ACL / NAT、DHCP、eNSP
- **编码**：Python（CLI 工具 · SQLite 落库 · 报表汇总）、Java / TypeScript / C#（项目涉及）
- **工程**：Git、Docker、GitHub Actions、MySQL / SQLite
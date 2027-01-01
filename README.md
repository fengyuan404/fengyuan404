<div align="center">

# 于丰源

网络工程 / 自动化运维

[邮箱](mailto:youfull@163.com) ｜ [ShutterMap](https://shuttermap.formyshot.icu) ｜ [ClipView](https://clipview.pages.dev/)

</div>

---

### [ShutterMap](https://shuttermap.formyshot.icu) — 摄影机位工作台（已部署上线并持续维护）

自部署的全栈 TypeScript 应用，跑在腾讯云 VPS上，完成部署并日常维护。

**部署与运维**：

- 使用 Docker Compose 编排应用与 Caddy 容器；配置反向代理及 Let's Encrypt HTTPS 证书自动签发与续期，使用 bind mount 持久化数据。
- 接入 Prometheus + Grafana 可观测性：服务端基于官方客户端暴露独立指标端口（请求量、错误率、耗时分位数 + 业务与进程指标），以 Docker Compose 部署 Prometheus / Grafana / node-exporter。
- 实施基础安全加固：配置 SSH ed25519 密钥登录并关闭密码认证，云安全组仅开放 22 / 80 / 443 端口；将域名及第三方密钥保存在服务器环境变量文件中，避免提交至代码仓库。
- 配置 Cron 定时快照与数据恢复；排查并处理 HTTP/3 访问异常、Docker 端口发布与 UFW 防火墙策略等部署问题。

`TypeScript` · `React` · `Hono` · `Docker` · `Caddy` · `Ubuntu` · `HTTPS`

源码：[fengyuan404/ShutterMap](https://github.com/fengyuan404/ShutterMap)


## 项目

### [enterprise-network-lab](https://github.com/fengyuan404/enterprise-network-lab) — 双核心冗余企业园区网

围绕 5 个业务部门及独立服务器区设计园区网拓扑，完成接入层、核心层与出口侧网络规划及设备配置。

**技术难点**：按业务划分 VLAN，配置 MSTP 实例、VRRP 双核心网关冗余与负载分担；通过 LACP 配置链路聚合，使用 OSPF 实现动态路由。
配置 DHCP 地址分配、ACL 部门访问控制及 Easy-IP 动态 NAT、静态 NAT；通过断链、核心设备故障等场景验证连通性与故障切换，并整理测试记录。


`eNSP` · `MSTP` · `VRRP` · `LACP` · `OSPF` · `ACL / NAT` · `DHCP`


## 其他项目

| 项目 | 一句话 | 技术 |
| --- | --- | --- |
| [AllMyToken](https://github.com/fengyuan404/AllMyToken) | AI 编码平台的 Token 用量台账：归一化、去重、摆脱平台保留期 | Python · SQLite · CLI |
| [winaero-tweaker-zh](https://github.com/fengyuan404/winaero-tweaker-zh)  | Windows 工具简体中文界面，1640 条人工翻译；原程序经 ConfuserEx 加固，改为运行时内存替换，不修改原版任何字节 | C# · .NET |
| [life_event_service](https://github.com/fengyuan404/life_event_service) | 殡葬服务机构后台：墓穴资源、租赁、缴费与祭扫预约全流程，三角色分权 | Vue 3 · Spring Boot 3 · MyBatis-Plus · MySQL 8 |


## 技术栈

- **网络**：VLAN / Trunk、MSTP、VRRP、LACP、OSPF、ACL / NAT、DHCP
- **Linux 与系统运维**：具备 Linux 常用命令及基础服务部署经验；使用Prometheus + Grafana 完成服务器指标采集与面板搭建；使用过 SSH 密钥认证、systemd、Cron、日志排查等运维操作。了解 Ansible自动化、 SNMP、Telemetry等网络协议。
- **语言**：Python、Java C/C++
- **工程**：Git、Docker、GitHub Actions、MySQL / SQLite、Docker Compose、K8s

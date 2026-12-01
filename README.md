<div align="center">

# 于丰源

**企业园区网 · 网络自动化**

网络工程大三在读 ｜ 找网络工程 / 网络运维实习

[邮箱](youfull@163.com) ｜ [GitHub](https://github.com/fengyuan404) ｜ [ShutterMap 在线体验](https://shuttermap.formyshot.icu) ｜ [ClipView](https://clipview.pages.dev/)

</div>

---

## 能做什么

- **园区网设计落地**：按部门与业务划分 VLAN / Trunk，接入—核心—出口三层标准化，15 台设备逐台配置并做故障切换验证
- **冗余与高可用**：MSTP 实例分组 + 双核心 VRRP 主备、LACP 链路聚合，任一点故障业务不中断
- **路由与出口管控**：OSPF 承载核心动态路由，全局 DHCP 集中分配，ACL 限制部门权限、Easy-IP 出网、静态 NAT 发布内网服务
- **自动化替代重复劳动**：Python 写采集 / 对账 / 巡检类工具，SQLite 落库，CLI + 本地面板，GitHub Actions 跑 CI
- **独立上线与维护**：自有域名 + Cloudflare Pages，从部署到长期运维一个人走完

## 项目

### [enterprise-network-lab](https://github.com/fengyuan404/enterprise-network-lab) — 双核心冗余企业园区网

在华为 eNSP 上完整落地的中型园区网：5 个业务部门 + 独立服务器区，15 台设备（S3700 ×3 接入 · S5700 ×2 核心 · AR2240 出口）。

**技术难点**：MSTP 与 VRRP 的联动——按 VLAN 划分 MSTP 实例，让双核心既互为备份又分担负载，任一核心或任一条上行断开，业务都不中断。为此逐个场景做了断链、断核心、断聚合的验证并留了记录。

仓库含完整设计文档、逐设备配置、连通性与故障切换验证结果。

`eNSP` · `MSTP` · `VRRP` · `LACP` · `OSPF` · `ACL / NAT` · `DHCP`

### [AllMyToken](https://github.com/fengyuan404/AllMyToken) — AI 平台用量台账

把散落在各 AI 编码平台本地库里的用量记录，收进一个可长期留存的统一台账。

- **零第三方依赖**：`python -m` 开箱即跑，CLI + SQLite + 本地可视化面板
- **只读访问**平台数据库，先做快照再分析，不改动任何原始数据
- 跨会话去重，避免重复记账导致的高估；报表按天 / 厂家 / 模型 / 免费与收费拆分
- GitHub Actions CI 通过

`Python` · `SQLite` · `CLI` · `CI`

## 其他项目

| 项目                                                                              | 一句话                                                                | 技术                        |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ------------------------- |
| [ShutterMap](https://shuttermap.formyshot.icu)                                  | 摄影机位管理，全栈单仓单进程、PWA 离线可用，[在线体验](https://shuttermap.formyshot.icu)   | TypeScript · React · Hono |
| [winaero-tweaker-zh](https://github.com/fengyuan404/winaero-tweaker-zh) ⭐10     | Windows 工具简体中文界面，1640 条人工翻译；原程序经 ConfuserEx 加固，改为运行时内存替换，不修改原版任何字节 | C# · .NET                 |
| [alaya-course-selection](https://github.com/fengyuan404/alaya-course-selection) | 选课系统后端，悲观锁防超选，含 E-R 图与 API 文档                                      | Java 17 · Spring Boot 3   |

## 技术栈

- **网络**：VLAN / Trunk、MSTP、VRRP、LACP、OSPF、ACL / NAT、DHCP、eNSP
- **编码**：Python（CLI 工具 · SQLite 落库 · 报表汇总）、Java / TypeScript / C#（项目涉及）
- **工程**：Git、Docker、GitHub Actions、MySQL / SQLite

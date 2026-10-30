# SUMP v2

> 一个「服务的互联网」式智能体系统：每个能力是**独立进程**（独立数据库、任意语言），按地址互相访问；智能体循环不存在于任何服务内部，而是 LLM 服务在网络上的**自我跳转链**。

**版本** v0.0.1-beta.1 · **许可** Apache-2.0 · **仓库** [NouSart/sump](https://github.com/NouSart/sump)

## 三条路径

| 我想…… | 去哪 |
| --- | --- |
| 先把它跑起来 | [快速开始](https://github.com/NouSart/sump/blob/main/docs/quickstart.md)——一条命令起全栈，门户 <http://127.0.0.1:9501/> |
| 写一个自己的服务 | [写一个服务](https://github.com/NouSart/sump/blob/main/docs/guides/add-a-service.md) |
| 读代码 / 改协议 | [协议契约](https://github.com/NouSart/sump/blob/main/docs/concepts/protocol.md) + [AGENTS.md](https://github.com/NouSart/sump/blob/main/AGENTS.md)（红线） |

## Wiki 页面

- **[[项目总览]]** —— 30 秒认识它、服务地图、五分钟跑起来、测试与协作
- **[[架构理念]]** —— 为什么这样设计：边界哲学、不驻留循环、数据哲学、明确不做的事
- **[[协议总览]]** —— 信封、消息类型、动作词汇、名片、跨语言踩过的坑
- **[[常见问题]]** —— 跑不起来、命令为什么不执行、为什么没有文件上传

## 仓库文档（权威版本）

Wiki 是**导读**，规范与细节以仓库为准：

| 文档 | 内容 |
| --- | --- |
| [docs/index.md](https://github.com/NouSart/sump/blob/main/docs/index.md) | 文档地图：我想做什么 → 读哪篇 |
| [docs/quickstart.md](https://github.com/NouSart/sump/blob/main/docs/quickstart.md) | 依赖、一键启动、14 个端口、测试、长期运行 |
| [docs/concepts/architecture.md](https://github.com/NouSart/sump/blob/main/docs/concepts/architecture.md) | 服务清单、一次对话怎么流动、数据归属 |
| [docs/concepts/protocol.md](https://github.com/NouSart/sump/blob/main/docs/concepts/protocol.md) | 协议契约与命名基线（改协议先看这里） |
| [docs/concepts/agent-loop.md](https://github.com/NouSart/sump/blob/main/docs/concepts/agent-loop.md) | 工具异步、会话记录、任务、经验网、复盘 |
| [docs/concepts/approval.md](https://github.com/NouSart/sump/blob/main/docs/concepts/approval.md) | 命令审批：裁决包、限额、用户裁决、边界 |
| [docs/concepts/roadmap.md](https://github.com/NouSart/sump/blob/main/docs/concepts/roadmap.md) | 三步走与四条失败条件 |
| [TODO.md](https://github.com/NouSart/sump/blob/main/TODO.md) | 唯一待办源 |

> Wiki 与仓库冲突时，**以仓库文档为准**；发现 Wiki 过期，直接改这一页或开 issue。

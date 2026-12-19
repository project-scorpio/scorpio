# Legacy 状态说明

> **状态：Legacy — 已归档（只读），不再维护。**
> 标记日期：2026-12-19

`project-scorpio/scorpio` 是 Scorpio 的上一代单体框架，覆盖模块化内核以及 ASP.NET Core、EF Core、EventBus / RabbitMQ、Quartz、AutoMapper、Auditing、Authorization、UnitOfWork、Setting、BackgroundJobs、ObjectMapping 等设施。本仓库已被后续拆分的两个仓库取代，自此仅保留源码、标签和历史提交，供查阅与迁移参考。

**Status: Legacy (archived, read-only).** No further features, fixes, dependency updates or compatibility support are provided for this repository.

## 当前活跃仓库

| 仓库 | 范围 |
| --- | --- |
| [Scorpio.Core](https://github.com/project-scorpio/Scorpio.Core) | 内核：Bootstrapper、模块与插件系统、依赖注入、Options、初始化、异常通知、本地化、计时器和工具库 |
| [Scorpio.Aspect](https://github.com/project-scorpio/Scorpio.Aspect) | AOP：AspectCore、Castle.Core、Autofac 动态代理集成 |

> 新线（Core / Aspect）目前只包含框架内核与 AOP。本仓库里的其余设施模块**尚未迁移**；依赖这些模块的项目请评估后使用旧版本，或自行迁移。

## 最后状态

- 最后开发分支 `dev`：`77f0eed`（2025-01-10，“升级依赖包”），版本号指向 `0.1.3`，未打对应发布标签。
- 最后正式发布：`0.1.2`（tag `0.1.2`，master `18e601e`，2022-11-24）。
- 本仓库已冻结为 GitHub 只读状态，不再接受 Issue、Pull Request 或推送。

## 给使用者的提示

- 本次仅标记 Git 仓库的 Legacy 状态，未修改 NuGet 上已发布的旧包，也未删除任何旧标签或提交。
- 新项目请使用 `Scorpio.Core` 与 `Scorpio.Aspect`。旧项目迁移前请先核对 API 差异及缺失的设施模块。
- 本仓库的代码和构建配置保持原样，不再进行构建或安全修复，不建议在新项目中使用。

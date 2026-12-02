# Ekko Studio + MiMo Code

[English](./ekko_studio.md) | [简体中文](./ekko_studio.zh-CN.md)

通过独立社区插件 [ekko-plugin-mimo](https://github.com/jinmu666666-cmd/ekko-plugin-mimo)，把官方 [MiMo Code CLI](https://github.com/XiaomiMiMo/MiMo-Code) 接入 [Ekko Studio](https://ekkostudio.xyz) 的 Agent 引擎。这不是小米或 Ekko 官方插件，也不是在 MiMo Code 进程内运行的原生插件。

## 1. 前提与安装

按 MiMo Code 的[官方安装说明](https://github.com/XiaomiMiMo/MiMo-Code#installation)安装 CLI，再安装 Ekko Studio。集成插件不安装或修改 CLI，也不改其他编程工具。需要 Node.js 22+。2026-12-02 实测环境为 Windows x64、MiMo Code 0.1.14、Studio 0.8.34；其他平台未认证。

在终端检查：

```sh
mimo --version
mimo providers whoami
mimo models
```

通过 CLI 支持的 `mimo providers login` 流程配置自己的、余额充足的 MiMo 账号或 provider。不要把 API key 写入公开问题、指南或插件清单。模型出现在 `mimo models` 只代表目录已配置，不代表凭据有效或有余额。插件沿用 CLI 的模型 ID 与限制，不覆盖上下文窗口，也不引入协议代理。

下载插件的 [Release](https://github.com/jinmu666666-cmd/ekko-plugin-mimo/releases/tag/v1.2.0)，解压后以超级管理员在 Studio 插件中心安装该目录，明确确认信任可执行代码。若当前 Studio 支持，也可用 `github:jinmu666666-cmd/ekko-plugin-mimo#<Release完整提交哈希>` 安装。启用 **MIMO Code**。

## 2. 配置

Agent ID 为 `plugin:mimo-agent/mimo`。选择 **global 模式**、**完全授权**，并从自己的 `mimo models` 中选择余额充足的 MiMo 模型完整 ID。插件使用 CLI 原生会话及模型/provider 配置，不把 Studio scoped 凭据写进 CLI。

1.2.0 的默认值 `apikey/gpt-6.2-sol` 是作者机器验证可用的第三方 provider 别名，**不是 MiMo 模型**，也不是随插件赠送的免费凭据。其他机器必须显式选择自己的可用模型。测试机器的全部已配置小米路由都失败了（402 余额不足或 401 凭据无效），`mimo-auto` 提示免费服务结束。因此不声称已成功验证有余额的 MiMo 模型调用。要专门使用 MiMo 模型，请先充值、登录并选择真实可用路由，不要假设默认别名在你的机器存在。

## 3. 首次运行与续接

在 Studio 新建 MIMO Code 对话，发送：`记住标记 EKKO_MIMO_TEST_42，只回复标记，不要调用工具。` 然后在**同一对话**发送：`我刚才让你记住什么标记？只回复标记，不要调用工具。` 两轮应返回同一标记。适配器把原生会话 ID 保存到 SDK v1 checkpoint，下一轮通过 `mimo run -s` 续接。

发行版的 `npm run test:live` 还会在两轮之间重建插件会话，在不重放历史文本的情况下验证原生续接。真实调用可能产生费用。源码/离线测试、全局安装副本和 Studio 托管 API 两轮测试均使用作者可用的第三方路由，不是余额充足的 MiMo 路由。

## 4. 安全与排错

- **只支持完全授权：** JSON CLI 不能呈现 Studio 审批卡。插件使用 `--yolo`，MiMo 未显式拒绝的工具可能直接执行。只对可信用户和工作目录启用，不能把审批模式伪装成已支持。
- **全局安装：** 使用操作系统用户的 CLI 凭据和会话，不按 Studio 账号隔离，不是多租户凭据安全边界。
- 402 表示所选 provider 余额不足，401 表示认证失败。在 MiMo Code 中处理；插件不生成密钥、不充值、不悄悄切到其他付费模型重试。
- 账号行显示原生登录状态及已配置凭据数，不保证凭据有效。用量行只是**本地近 30 天统计，非余额/配额**，没有实现供应商配额接口。
- 流式输出以消息段为单位。尚不支持 Studio 受管 MCP 注入、scoped 代理模型、引擎升级/卸载及 Studio 权限审批桥。CLI 原有 MCP 配置仍由 CLI 管理，不改其他 Agent 配置。
- CLI 版本与插件版本不同。图标只用于标识 MiMo Code，不代表官方背书。完整边界和许可证见项目 README、审计文档及声明。

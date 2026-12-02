# Ekko Studio + MiMo Code

[English](./ekko_studio.md) | [简体中文](./ekko_studio.zh-CN.md)

Use the official [MiMo Code CLI](https://github.com/XiaomiMiMo/MiMo-Code) as an Agent engine in [Ekko Studio](https://ekkostudio.xyz) through the independent [ekko-plugin-mimo](https://github.com/jinmu666666-cmd/ekko-plugin-mimo) integration. This is not an official Xiaomi/Ekko plugin and not an in-process MiMo Code plugin.

## 1. Prerequisites and installation

Install MiMo Code using its [official installation instructions](https://github.com/XiaomiMiMo/MiMo-Code#installation), and install Ekko Studio. The integration does not install or modify the CLI or other coding tools. Node.js 22+ is required. Windows x64, MiMo Code 0.1.14 and Studio 0.8.34 were tested on 2026-12-02; other platforms are not certified.

Verify in a terminal:

```sh
mimo --version
mimo providers whoami
mimo models
```

Configure your own funded MiMo account/provider through the CLI's supported `mimo providers login` flow. Never post API keys in an issue, guide or plugin manifest. A model appearing in `mimo models` does not prove that its credentials or balance work. The integration reuses CLI model IDs and limits; it does not hardcode a context-window override or insert a protocol proxy.

Download the plugin's [Release](https://github.com/jinmu666666-cmd/ekko-plugin-mimo/releases/tag/v1.2.0), extract it, and install the extracted plugin directory in Studio's plugin center as a super administrator, explicitly trusting executable code. Alternatively, install `github:jinmu666666-cmd/ekko-plugin-mimo#<full-release-commit>` if your Studio version supports that source form. Enable **MIMO Code**.

## 2. Configuration

The Agent id is `plugin:mimo-agent/mimo`. Select **global** mode, **full access** and the exact funded MiMo model ID returned by your local `mimo models`. MiMo native sessions and native model/provider configuration are used; no Studio scoped credentials are written into the CLI.

Version 1.2.0 defaults to `apikey/gpt-6.2-sol`, a local third-party provider alias verified on the author's machine, **not a MiMo model** and not a bundled/free credential. Other machines must explicitly choose their own working model. On the test installation, all configured Xiaomi routes failed (402 insufficient balance or 401 invalid credentials), and `mimo-auto` reported its free service ended. Therefore no successful MiMo-funded request is claimed. Fund/login/select a working MiMo route before using the guide specifically with MiMo models; do not assume the default alias is available to you.

## 3. First run and resume

Start a new Studio chat with MIMO Code. Ask: `Remember marker EKKO_MIMO_TEST_42. Reply with the marker only. Do not use tools.` In the **same chat**, ask: `What marker did I ask you to remember? Reply with the marker only.` Both replies should contain the same marker. The adapter stores the native session ID in an SDK v1 checkpoint and passes it to `mimo run -s` on the next turn.

The release's opt-in `npm run test:live` additionally recreates the plugin session between turns and verifies native resume without history replay. Real provider calls can incur charges. Source/offline tests, installed runtime and two hosted Studio API turns were tested using the author's working third-party route, not a funded MiMo route.

## 4. Safety and troubleshooting

- **Full access only:** JSON CLI does not expose Studio approval cards. The adapter uses `--yolo`; tools not explicitly denied by MiMo may execute without prompting. Only enable for trusted users and workspaces. Declaring an approval mode would be misleading.
- **Global installation:** the OS user's CLI credentials/sessions are shared, not isolated per Studio account. This is not a multi-tenant credential boundary.
- HTTP 402 means the selected provider lacks balance; 401 means authentication failed. Fix these in MiMo Code; the plugin does not mint keys, top up credit or retry with another paid model.
- Account rows show native sign-in and configured-credential count, not credential validity. Usage is **local 30-day statistics, NOT balance/quota**; no provider quota endpoint is implemented.
- Streaming is by message segments. Studio-managed MCP injection, scoped proxy models, engine upgrade/uninstall and the Studio permission bridge are unsupported. Existing CLI MCP settings remain the CLI's responsibility; no other agent configuration is changed.
- CLI and integration versions are separate. The icon identifies MiMo Code, not official sponsorship. See the project's README, audit and license notices for the complete boundary.

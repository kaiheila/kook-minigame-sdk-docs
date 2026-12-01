# 版本与支持范围

## 当前文档版本 1.4.0

SDK `1.4.0` 已发布到 npm 的 `next` 标签。本文更新于 2026-12-01。请按具体版本安装并提交锁文件。

```sh
pnpm add --save-exact @kookapp/kook-minigame-sdk@1.4.0
```

ESM 使用具名导入 `import { createKookClient } from '@kookapp/kook-minigame-sdk'`，CommonJS 从 `require(...)` 解构同名成员。更早版本的入口及权限行为可能不同，升级时对照[迁移指南](./guide/migration.md)。

## 1.4.0 游戏音量

- 新增 `client.audio.onVolumeChanged(listener)` 及公开类型 `AudioVolumeState`，提供当前音量快照和后续变更。
- 完成 `ready()` 后检查同名 capability。支持音量的宿主收到有效订阅后会显示游戏音量入口。
- 游戏将 KOOK 倍率应用到自己的音频输出，保留游戏内音乐、音效和静音设置。[接入游戏音量](./guide/audio-volume.md)

## 1.3.1 保留默认宿主来源

- 自动模式的 `allowedHostOrigins` 与默认来源合并、去重，始终保留 `https://www.kookapp.cn`。修复仅配置测试来源时，打包 PC 的固定 HTTPS 父页面不再被信任而导致启动超时的问题。
- 调用方传入列表仍须非空、最多 16 项；SDK 逐项校验后合并去重。默认来源无需重复添加，省略字段即可只用默认来源。
- 校验当前 parent Window、精确 HTTPS 来源及本次启动绑定的规则继续生效；不从消息、query 或 referrer 自动信任其他来源。
- 完整显式启动绑定仅使用绑定中的 `hostOrigin`，不参与上述合并。没有新增 API、capability 或 OAuth scope，wire `contractVersion` 仍为 `1`。

示例与升级注意事项见[迁移到 1.3.1](./guide/migration.md#upgrade-1-3-1)和[客户端参数](./api/client.md#create-client)。

## 1.3.0 新增外链和全屏

- `client.ui.openExternalLink({ url }): Promise<void>` 打开完整 HTTP/HTTPS 外链，保留 KOOK 消息外链的跳转提示和风险检查，不改变当前游戏地址。
- `client.ui.requestFullscreen(): Promise<void>` 请求当前宿主游戏承载全屏，与宿主按钮共用状态处理；重复请求保持全屏，取消使用 Esc 或宿主按钮。
- 两者从前台用户点击触发，先检查各自 capability。请求上限为 5 秒，恢复后不自动重放。
- 1.2.0 不含这两个方法。旧宿主可能未声明新能力，不能仅凭 npm 包版本假定可用。参数、成功含义和错误处理见[打开外链](./api/business.md#ui-open-external-link)与[请求全屏](./api/business.md#ui-request-fullscreen)。

## 1.2.0 新增主动离开

- `client.lifecycle.leave(): Promise<void>` 请求离开当前 KOOK 游戏。
- 调用前检查同名 capability，先完成游戏自己的退房或存档；KOOK 确认平台退出后关闭当前承载。
- 并发调用合并，失败可重试，断线恢复不自动重放。`destroy()` 仍只清理 SDK 本地资源。
- SDK 和 KOOK 的部署版本分别确认，旧客户端不声明能力时降级处理。详见[离开接口](./api/business.md#lifecycle-leave)。

## 1.1.0 已发布：SDK 内置启动通信

游戏直接 `createKookClient()` 并调用 `ready()`，SDK 接收启动数据、校验可信来源、请求重投并处理超时和清理。测试环境可配置 `KookAutoLaunchOptions`，已有显式绑定继续兼容。此版本不包含离开游戏接口。

## 保持兼容的接入契约

- 由 SDK 接收可信启动数据，完成 ready 后先展示可用内容，再按需 OAuth 授权；不调用 `authenticate()`。
- `Scope` 为开放字符串，名称及应用授权范围由服务端管理。默认申请 `get_user_info`，显式请求可只包含其他权限；`profile.basic` 兼容归一化。
- `availableScopes` 仅供提示，不是 SDK 的申请或授权事件白名单；实际授权以结果及事件为准。
- `session.get()` 接受可选完整 HTTPS `redirectUri`，其实际允许范围取决于宿主与 OAuth 后端，且必须与后端换码值一致。
- 基础登录不要求查询上下文。游戏可按需申请 `mini_game.context`，从后端查询实例、上下文及邀请目标。
- SDK 授权、授权码、OAuth token 和游戏登录态分别维护；撤销及终态连接不能靠再次 connect 复活。

## SDK 版本与宿主版本分别核对

| 行为                             | 需要确认什么                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------- |
| 配置测试来源后保留 PC 默认来源   | SDK 1.3.1 自动模式将 `allowedHostOrigins` 与默认来源合并；游戏自有来源检查也需同步                |
| 开放 scope 与 `redirectUri` 参数 | 固定使用支持当前公开类型的 SDK；宿主和 OAuth 后端仍决定应用实际获准范围                           |
| 自定义 OAuth 回调                | 当前已核对的 KOOK 宿主仍采用固定平台回调；SDK 能转发其他 HTTPS 地址不代表部署环境已允许           |
| 频道不传 roomId 的邀请           | 目标宿主须已接入原生频道游戏邀请分流；仅检查 `ui.openInviteModal` capability 不足以识别旧默认行为 |
| 社交、频道和参与者查询           | 目标宿主声明对应 capability，并取得当前所需授权                                                   |
| 断线恢复                         | 目标宿主提供有效恢复许可并确认原关系；SDK 本身不保留平台参与关系                                  |
| 游戏主动离开                     | SDK 1.2.0 起，检查 `lifecycle.leave` capability，先存档或退房再调用                               |
| 打开外链                         | SDK 1.3.0，KOOK 声明 `ui.openExternalLink`；保留消息外链安全流程                                  |
| 请求宿主全屏                     | SDK 1.3.0，KOOK 声明 `ui.requestFullscreen`；从前台用户点击发起                                   |

包发布不等于平台能力已在所有环境上线。真实验收分别记录 SDK 版本、宿主版本、环境和场景，不把模拟结果当作真实账号投递成功。

## 支持范围

发布包覆盖 PC/Web 的自动启动、ready、授权码入口、本地能力及授权检查、候选与参与者查询、原生邀请及官方服务器弹框、加载上报、主动离开、外链安全跳转、请求宿主全屏、游戏音量订阅、固定事件和受控恢复。可选能力以目标宿主实际声明及行为为准。

发布包提供 ESM、CJS、浏览器全局构建及 TypeScript 类型，使用 ES2020 原生能力，不内置 polyfill。Node.js 版本要求针对开发工具；游戏及其依赖仍需在目标 KOOK 环境验证浏览器兼容性。

广告、支付、快捷键、Rich Presence 和移动端游戏启动不在本版 SDK 支持范围内；保留错误码不代表存在对应 API。当前接入不需要 URL Mapping。

完整接入按[快速开始](./guide/quick-start.md)、[后端登录](./guide/server-login.md)、[上下文](./guide/context.md)及[接入检查](./guide/checklist.md)逐步验证。后续不兼容变化同时更新 API、类型快照和迁移说明。

# 获取游戏上下文

想知道“玩家从哪里打开游戏”“当前是哪个平台实例”“是否通过邀请进入”，按下面 4 步接入即可。基础流程是：**SDK 取实例编号 → 用户授权 → 游戏后端查询 → 使用返回字段**。

已经完成 `mini_game.context` 授权、且游戏后端持有有效 OAuth token 的项目，可以直接从第 3 步开始。

## 第 1 步：拿到游戏和实例编号

在已有 SDK 初始化代码里保留 `ready()` 的结果，不要为查询上下文重复创建客户端：

```ts
const environment = await client.ready()

// 第 3 步请求平台接口时要用到这两个值。
const gameCode = environment.gameCode
const instanceId = environment.instanceId
```

还没有接通 SDK？先照[快速开始](./quick-start.md#最小连通示例)完成 `createKookClient()` 和 `ready()`。

`instanceId` 是 KOOK 平台的小游戏实例编号；游戏自己的房间号是另一个概念。

## 第 2 步：让用户授权查询上下文

在游戏已有登录按钮中，把 `mini_game.context` 加到申请权限里。`state` 使用游戏后端为本次登录生成的值：

```ts
async function authorizeGameContext(state: string) {
  const environment = await client.ready()
  const authorization = await client.session.get({
    state,
    scopes: ['get_user_info', 'mini_game.context'],
  })

  if (authorization.status === 'cancelled') {
    // 用户取消了，本次停止；游戏页面和重试按钮保留。
    return null
  }

  // 发给游戏自己的登录完成接口，不是发给 KOOK 接口。
  return completeGameLogin({
    code: authorization.code,
    state: authorization.state,
    instanceId: environment.instanceId,
  })
}
```

上面的 `completeGameLogin` 是游戏自己的后端接口名称示例，需要替换为项目现有方法。游戏后端依次完成：校验本次 `state` → 用 `code` 换取 OAuth `access_token` → 执行第 3 步。换码请求和回调配置可直接参考[游戏后端登录](./server-login.md#oauth-回调与换码)。

如果游戏已有登录流程，只需增加该 scope、把本次 `instanceId` 带给后端，并在换码成功后查询 context，不必再增加一套登录。

## 第 3 步：游戏后端请求 context 接口

由**游戏后端**发送下面的请求：

```http
GET /api/v3/mini-game/context?game_code=游戏编号&instance_id=实例编号
Authorization: Bearer 游戏后端持有的OAuthToken
```

请求中各项从哪里取：

| 项目              | 从哪里取                                                          |
| ----------------- | ----------------------------------------------------------------- |
| KOOK API 服务地址 | 项目的平台环境配置，使用与 OAuth 换码一致的目标环境               |
| `game_code`       | 后端配置的本游戏编号，与第 1 步的 `environment.gameCode` 核对一致 |
| `instance_id`     | 第 1 步的 `environment.instanceId`                                |
| Bearer token      | 第 2 步换码得到的 OAuth `access_token`，保留在游戏后端            |

不要传 `user_id`；平台会从 token 判断当前用户。下面的 Node.js／TypeScript 函数可放在已有后端登录完成接口中，拿到 token 后调用：

```ts
interface ReadContextInput {
  apiOrigin: string
  gameCode: string
  instanceId: string
  accessToken: string
}

async function readKookContext(input: ReadContextInput) {
  const url = new URL('/api/v3/mini-game/context', input.apiOrigin)
  url.searchParams.set('game_code', input.gameCode)
  url.searchParams.set('instance_id', input.instanceId)

  const response = await fetch(url, {
    headers: { Authorization: `Bearer ${input.accessToken}` },
  })
  const result = await response.json()
  if (!response.ok || result.code !== 0) {
    throw new Error('游戏上下文查询失败，请重试')
  }

  const data = result.data
  if (
    data?.game_code !== input.gameCode ||
    data.instance?.instance_id !== input.instanceId ||
    data.instance.state !== 'active'
  ) {
    throw new Error('游戏或实例已变化，请重新打开游戏')
  }
  if (data.user?.participant_state !== 'active') {
    throw new Error('当前参与尚未生效或正在接管，请稍后重试')
  }

  return data
}
```

这个函数只负责换码后的 context 查询；`state` 校验、换码和游戏自己的登录态继续使用原有实现。后端把返回的 `data` 或游戏实际需要的字段放进自己的登录／启动响应即可，OAuth token 不返回前端。

## 第 4 步：选择你要的信息

假设游戏后端返回的数据保存为 `context`：

```ts
// 玩家这次实际从哪里打开游戏：优先读取这一组。
const openType = context.user.open_context_type
const openId = context.user.open_context_id

if (openType === 1 || openType === 2) {
  const channelId = openId // 文字／语音频道 ID
  // 用于游戏自己的频道大厅等业务。
}

// 平台实例编号与人数。
const instanceId = context.instance.instance_id
const participantCount = context.instance.member_count

// 只有下面两个条件同时成立，room_id 才是邀请指定的游戏房间。
const invitedRoomId =
  context.invite.status === 'joined_by_invite' && context.room.room_source === 'invite' ? context.room.room_id : null
```

| 你想获取什么           | 读取哪个字段                                                       |
| ---------------------- | ------------------------------------------------------------------ |
| 玩家本次打开位置       | `user.open_context_type` ＋ `user.open_context_id`                 |
| 实例最初在哪个空间创建 | `instance.context_type` ＋ `instance.context_id`                   |
| 平台实例编号           | `instance.instance_id`                                             |
| 当前平台参与人数／上限 | `instance.member_count`／`instance.member_limit`                   |
| 当前用户是否实例发起人 | `user.is_creator`                                                  |
| 是否经定向邀请加入     | `invite.status`                                                    |
| 邀请指定的游戏房间     | 同时检查 `invite.status`、`room.room_source` 后读取 `room.room_id` |

实例创建位置与玩家本次打开位置可能不同。例如实例最初在语音频道创建，玩家后来从游戏应用私信接受邀请：实例来源仍是语音频道，本次打开位置是游戏应用私信。需要“本次从哪里打开”时使用 `user.open_context_*`。

## context 类型对照

`instance.context_type` 与 `user.open_context_type` 使用同一套类型：

| 值  | 位置类型     | 对应 ID 的含义      |
| --- | ------------ | ------------------- |
| `1` | 文字频道     | 文字频道 ID         |
| `2` | 语音频道     | 语音频道 ID         |
| `3` | 用户私信     | 私信空间 ID         |
| `4` | 游戏应用私信 | 游戏应用私信空间 ID |

所有 ID 保留字符串，不转换为 JavaScript `number`。SDK 的 `text_channel/voice_channel/user_dm/mini_game_dm` 是环境字符串，不能直接作为这里的数字类型传入。

### 能直接获取服务器 ID 吗？ {#server-id}

**当前不能从这份响应直接取得服务器 ID。** 现有类型没有“服务器”，也没有 `guild_id` 字段；`type=1/2` 的 ID 是频道 ID。`ready()` 当前也不提供 `guildId/serverId`。

这不影响获取玩家的频道、私信、实例和邀请信息。服务器归属需要平台另行提供相应数据，不把频道 ID、实例 ID、游戏房间号或用户服务器列表第一项当作打开位置的服务器 ID。

## 完整响应示例

下面表示：实例在语音频道创建，当前用户从游戏应用私信接受定向邀请，目标是游戏自己的 `room_42`：

```json
{
  "code": 0,
  "message": "操作成功",
  "data": {
    "game_code": "game-demo",
    "instance": {
      "instance_id": "instance-demo",
      "state": "active",
      "version": 3,
      "context_type": 2,
      "context_id": "voice-channel-demo",
      "member_limit": 8,
      "member_count": 2,
      "start_time": "2026-11-17 12:00:00",
      "end_time": null
    },
    "user": {
      "user_code": "user-demo",
      "is_creator": false,
      "participant_state": "active",
      "join_time": "2026-11-17 12:05:00",
      "open_context_type": 4,
      "open_context_id": "game-dm-demo"
    },
    "invite": { "status": "joined_by_invite" },
    "room": { "room_source": "invite", "room_id": "room_42" }
  }
}
```

## 返回字段速查

| 字段                     | 类型             | 含义                                                                   |
| ------------------------ | ---------------- | ---------------------------------------------------------------------- |
| `game_code`              | `string`         | 对外游戏编号，核对是否为本游戏                                         |
| `instance.instance_id`   | `string`         | 对外平台实例编号                                                       |
| `instance.state`         | `string`         | 查询有效实例时为 `active`                                              |
| `instance.version`       | `number`         | 实例版本，可辅助识别旧数据                                             |
| `instance.context_type`  | `number`         | 实例创建位置类型，见类型对照                                           |
| `instance.context_id`    | `string`         | 实例创建位置的频道／私信空间 ID                                        |
| `instance.member_limit`  | `number`         | 平台实例参与人数上限                                                   |
| `instance.member_count`  | `number`         | 当前有效参与人数，含接管中；不含成员明细                               |
| `instance.start_time`    | `string`         | 实例成立时间                                                           |
| `instance.end_time`      | `string \| null` | 实例结束时间；有效实例为 `null`                                        |
| `user.user_code`         | `string`         | 当前 OAuth token 用户的对外编号                                        |
| `user.is_creator`        | `boolean`        | 当前用户是否实例发起人                                                 |
| `user.participant_state` | `string`         | `active` 有效，`taking_over` 接管中                                    |
| `user.join_time`         | `string`         | 本次首次加入时间，接管不刷新                                           |
| `user.open_context_type` | `number`         | 当前用户实际打开位置类型                                               |
| `user.open_context_id`   | `string`         | 当前用户实际打开位置的频道／私信空间 ID                                |
| `invite.status`          | `string`         | `none` 普通加入，`joined_by_invite` 经定向邀请加入                     |
| `room.room_source`       | `string`         | `invite` 邀请指定房间，`instance` 平台实例回退值                       |
| `room.room_id`           | `string`         | `room_source=invite` 时为游戏指定房间号；`instance` 时等于平台实例编号 |

上述字段均位于响应的 `data` 内。平台参与者数量不等于游戏自己某个房间的人数；context 不替代游戏后端的房间容量、成员和准入规则。

## 常见问题

### 已有游戏登录，还需要用户重新授权吗？

游戏后端持有的 token 已包含 `mini_game.context` 且有效时，直接复用它查询。之前只申请 `get_user_info` 时，需要从用户交互补申请 context 权限。不要用 `availableScopes` 是否包含它来决定能否申请，实际结果由宿主和平台判断。

### 能把请求放在游戏浏览器里吗？

SDK 提供启动结果与授权码；context 是游戏后端调用的 HTTP 接口。把查询放到游戏自己的后端，前端只接收业务需要的数据。

### room_id 等于 instance_id，是不是已经指定了游戏房间？ {#邀请目标与房间准入}

先看 `room_source`。`instance` 只表示平台实例回退值，游戏应展示首页、大厅或执行自己的匹配。只有 `invite.status=joined_by_invite` 且 `room_source=invite` 时，才按游戏指定的房间号核验并加入。目标不存在、满员或失效时显示具体原因；不悄悄创建替代房间。

频道游戏邀请让接收者进入目标频道打开游戏，由游戏安排大厅或匹配；指定房间时传 `roomId`。发送方式见[邀请目标与结果](./social.md#邀请目标与结果)。

### 查不到或正在接管，应该怎么办？ {#错误与重试}

保留已完成的基本登录，显示上下文查询失败或正在接管的原因，提供用户重试入口。不要用浏览器自报的频道号、旧平铺响应或旧缓存补齐本次结果。

### 弹出、重新打开或切号后要重新查吗？

启动绑定变化后，使用新 `ready()` 的 `gameCode/instanceId` 重新查询；退出、切号期间到达的旧响应丢弃。日志只记录查询阶段和非敏感错误，不打印 OAuth 凭据。

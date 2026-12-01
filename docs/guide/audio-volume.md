# 接入游戏音量

使用 `@kookapp/kook-minigame-sdk@1.4.0` 接收 KOOK 工具栏里的游戏音量和静音状态。PC 和 Web 使用同一个 API，`ready()` 后即可订阅，无需 OAuth 或游戏登录。

```sh
pnpm add --save-exact @kookapp/kook-minigame-sdk@1.4.0
```

## 复制接入示例

把下面的函数放到游戏启动流程里，在播放第一段声音前调用。传入已有的 `client` 和游戏的总音量设置函数。

```ts
import type { KookClient } from '@kookapp/kook-minigame-sdk'

export async function bindKookVolume(client: KookClient, setHostVolumeMultiplier: (value: number) => void) {
  setHostVolumeMultiplier(0)
  await client.ready()

  if (!client.hasCapability('audio.onVolumeChanged')) {
    setHostVolumeMultiplier(1)
    return
  }

  return client.audio.onVolumeChanged(({ volume, muted }) => {
    setHostVolumeMultiplier(muted ? 0 : volume)
  })
}
```

订阅成功时，首次回调已经应用了 KOOK 保存的音量。之后回调会在用户拖动滑条或切换静音时收到完整状态。旧宿主缺少该 capability 时，示例恢复倍率 `1`，游戏继续使用自己的音量设置。订阅失败时保留初始静音，让游戏画面继续加载，并提供重试入口。

## 接到游戏的音频输出

以下是 Web Audio 示例。在游戏自己的混音输出与扬声器之间接入一个独立的 `GainNode`，然后用它接收 KOOK 倍率。

```ts
const hostGain = audioContext.createGain()
hostGain.gain.value = 0
gameMixer.connect(hostGain)
hostGain.connect(audioContext.destination)

const volumeSubscription = await bindKookVolume(client, (multiplier) => {
  hostGain.gain.value = multiplier
}).catch((error: unknown) => {
  console.error('KOOK 音量订阅失败', error)
  // 游戏可继续渲染。重试时再次调用 bindKookVolume。
  return undefined
})
```

`gameMixer` 是游戏原有的总混音输出。它应只经 `hostGain` 连接扬声器。使用 Cocos、Unity 或其他引擎时，将倍率传给自己的总混音器。绕过混音器的 HTML 音频、视频也需要应用同一个倍率。

- 实际输出等于游戏原有输出乘以 KOOK 倍率。游戏音乐设为 `60%`、KOOK 设为 `50%` 时，实际倍率为 `0.3`。
- 静音或音量为 `0` 时输出为零。KOOK 恢复声音后，游戏内已经关闭的音轨仍保持关闭。
- 每次按最新值设置倍率。切场景或创建新音源时，也要沿用这个值。浏览器的播放许可继续按游戏原有流程处理。

## 退出与断线恢复

退出玩法时先停止游戏声音，再调用 `await volumeSubscription?.unsubscribe()`。游戏页面卸载时按原有流程调用 `client.destroy()`。同一个游戏客户端只需绑定一次，切场景时复用这次绑定。

SDK 在可恢复的断线期间保留已建立的监听。等连接恢复并完成 `ready()` 后，SDK 会重新订阅并交付最新状态。游戏在等待恢复时保持最后一次应用的倍率。

KOOK 在当前会话建立有效订阅后显示音量入口。请在 PC 和 Web 各验证一次，确认重开时从第一段声音起就应用已保存的静音，并检查背景音乐、音效和视频的实际声音。更多用例见[接入检查](./checklist.md#audio-volume)，签名见[音量订阅 API](../api/business.md#audio-on-volume-changed)。

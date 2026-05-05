# MusicPlayResolverManager

`MusicPlayResolverManager` 用于管理歌曲直链解析器。你可以通过实现 `IAsyncSongUrlResolver`，在播放前把原始 `SongInfo`
解析成真正可播放的直链结果。

## 适用场景

当你的模组需要在 Net Music 播放前，对歌曲信息做额外解析时，可以扩展这个 API：

- 根据歌曲元数据补全真实音频直链。
- 对特定平台的 VIP、鉴权、签名或跳转链接做二次解析。
- 在保留原始歌曲信息的前提下，按需改写 `songUrl`、`songTime` 等字段。

## 接口定义

**管理器路径**：`src/main/java/com/github/tartaricacid/netmusic/api/resolver/MusicPlayResolverManager.java`

**接口路径**：`src/main/java/com/github/tartaricacid/netmusic/api/resolver/IAsyncSongUrlResolver.java`

```java
public interface IAsyncSongUrlResolver {
    boolean canResolve(ItemMusicCD.SongInfo songInfo);

    CompletableFuture<ItemMusicCD.SongInfo> resolve(ItemMusicCD.SongInfo songInfo);

    default int getPriority() {
        return 0;
    }
}
```

| 方法                                          | 说明                              |
|:--------------------------------------------|:--------------------------------|
| `canResolve(ItemMusicCD.SongInfo songInfo)` | 判断当前解析器是否应接管这首歌。应尽量保持轻量，只做快速判定。 |
| `resolve(ItemMusicCD.SongInfo songInfo)`    | 异步解析歌曲信息，并返回最终可播放的 `SongInfo`。  |
| `getPriority()`                             | 解析器优先级，数值越大越先匹配。                |

## 注册方式

注册方式是**直接调用管理器**：

```java
MusicPlayResolverManager.registerResolver(new YourSongUrlResolver());
```

推荐在你自己的模组初始化阶段完成注册，并且**必须早于 `FMLLoadCompleteEvent`**。

`MusicPlayResolverManager.init()`
会在加载完成阶段对解析器排序并冻结列表，之后再调用 `registerResolver(...)` 会被拒绝并记录错误日志。

示例：

```java

@Mod.EventBusSubscriber(bus = Mod.EventBusSubscriber.Bus.MOD)
public final class YourCommonEvents {
    @SubscribeEvent
    public static void onCommonSetup(FMLCommonSetupEvent event) {
        event.enqueueWork(() ->
                MusicPlayResolverManager.registerResolver(new YourSongUrlResolver()));
    }
}
```

## 示例：为 VIP 歌曲补全直链

下面示例演示了一个最简单的解析器：当歌曲被标记为 `vip` 时，改写其播放地址并返回。

```java
public class ExampleVipResolver implements IAsyncSongUrlResolver {
    @Override
    public boolean canResolve(ItemMusicCD.SongInfo songInfo) {
        return songInfo.vip;
    }

    @Override
    public CompletableFuture<ItemMusicCD.SongInfo> resolve(ItemMusicCD.SongInfo songInfo) {
        songInfo.songUrl = "https://example.com/audio/vip-track.mp3";
        songInfo.songTime = 240;
        return CompletableFuture.completedFuture(songInfo);
    }

    @Override
    public int getPriority() {
        return 50;
    }
}
```

仓库中还提供了 `DefaultVipResolver` 作为最小示例实现，但它仅用于示例和测试，默认不会自动注册。

## 匹配流程与回退行为

Net Music 会按**优先级从高到低**遍历所有已注册解析器。第一个 `canResolve(...)` 返回 `true` 的解析器会被选中，并异步执行
`resolve(...)`。

- 如果解析成功，使用返回的 `SongInfo` 继续播放流程。
- 如果解析过程中抛出异常，管理器会记录错误并回退到原始 `SongInfo`。
- 如果没有任何解析器匹配，管理器会直接返回原始 `SongInfo`。

## 开发注意事项

1. `canResolve(...)` 只做快速判断，不要在这里发起阻塞网络请求。
2. `resolve(...)` 收到的是可直接修改后返回的 `SongInfo` 副本，通常只改动必要字段即可。
3. 优先级更高的解析器会先拿到机会，通用兜底逻辑应避免抢占专用解析器。
4. 若解析失败，优先返回原始信息作为回退结果，而不是抛出未处理异常中断播放链路。

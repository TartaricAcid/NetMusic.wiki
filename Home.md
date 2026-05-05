# Net Music Mod Wiki

欢迎来到 Net Music Mod 的开发者文档。

这里主要整理了对外开放的扩展 API，用于让其他模组接入 Net Music 的播放流程。

## API 文档

- [MusicPlayResolverManager](MusicPlayResolverManager)
  - 用于注册歌曲直链解析器，在播放前对 `SongInfo` 做部分调整（比如进行鉴权来获取临时直链地址）

- [AudioStreamHandlerManager](AudioStreamHandlerManager)
  - 用于注册音频流处理器，自定义不同 URL 的音频流获取方式。

## 注册说明

当前扩展机制均为**直接调用管理器注册**：

- `MusicPlayResolverManager.registerResolver(...)`
- `AudioStreamHandlerManager.registerHandler(...)`

可在 `FMLLoadCompleteEvent` 之前任意时刻完成注册即可。  
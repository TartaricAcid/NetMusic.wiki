# Net Music Mod Wiki

欢迎来到 Net Music Mod 的开发者文档。

这里主要整理了对外开放的扩展 API，用于让其他模组接入 Net Music 的播放流程。

## API 文档

- [MusicPlayResolverManager](MusicPlayResolverManager)
  - 用于注册歌曲直链解析器，在播放前对 `SongInfo` 做异步解析与补全。

- [AudioStreamHandlerManager](AudioStreamHandlerManager)
  - 用于注册音频流处理器，自定义不同 URL 的音频流获取方式。

## 注册说明

当前扩展机制均为**直接调用管理器注册**：

- `MusicPlayResolverManager.registerResolver(...)`
- `AudioStreamHandlerManager.registerHandler(...)`

不需要额外事件包装，直接在你自己的模组初始化阶段完成注册即可。  
请注意：注册必须发生在对应管理器完成初始化冻结之前。

## 适用方向

你可以通过这些 API 扩展 Net Music 的能力，例如：

- 为特殊平台补全真实播放直链
- 处理带鉴权、签名、Cookie 或特殊 Header 的音频请求
- 支持自定义直播流、分片流或私有音频地址

## 说明

本 Wiki 只整理对外扩展相关内容。  
具体实现细节、内置逻辑和源码结构请直接参考仓库代码。
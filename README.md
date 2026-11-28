# buckshot-roulette-android

《恶魔轮盘 / Buckshot Roulette v2.2.0.6》(Godot 4.1.1) 的原生安卓移植版资源仓库。

## 资源

- `game.pck` — 738,477,463 字节（704 MB），直接取自 PC 版内嵌 PCK，**贴图 / 模型 / 音频 / 字体 0 改动**，仅注入一个 Steam 空实现单例以绕开 Steamworks 依赖。
- `game.pck.part01` … `part64` — 同一文件的 64 个分片（每片 11,538,711 字节），供 App 端 64 线程并发下载。
- `manifest.json` — 分片元数据（总大小 / 片数 / MD5）。
- `BuckshotRoulette-2.0.1-online.apk` — 19 MB 启动器 APK，首次启动自动下载资源。

MD5: `544cf5edf07cf2cbe84e2b84766bf00c`

## App 端

首次启动 `SplashActivity` 并发探测 10 个 GitHub 加速镜像，选最快的一个，以 64 线程下载 64 个分片、按偏移直接写入预分配的 `game.pck`，支持断点续传与 MD5 校验；完成后以 `--main-pack` 启动 Godot 引擎。

## 限制

- 需要支持 Vulkan 的设备（原版为 Forward+ 管线）。
- Steam 联机 / 成就不可用（安卓无 Steamworks 运行时）。

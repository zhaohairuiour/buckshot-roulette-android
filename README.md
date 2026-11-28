# buckshot-roulette-android

《恶魔轮盘 / Buckshot Roulette v2.2.0.6》(Godot 4.1.1) 的原生安卓移植版资源仓库。

## 资源

- `game.pck` — 738,477,463 字节（704 MB），取自 PC 版内嵌 PCK，贴图 / 模型 / 音频 / 字体 0 改动，仅注入一个 Steam 空实现单例。
- `game.pck.chunk001` … `chunk176` — 4 MB 分片（共 176 片），供 App 端 64 线程并发下载，单片卡顿只损失 4 MB。
- `manifest.json` — 分片元数据；`BuckshotRoulette-2.0.2-online.apk` — 20 MB 启动器。

MD5: `544cf5edf07cf2cbe84e2b84766bf00c`

## App 行为

首启探测 11 个 GitHub 加速镜像速率 → 取最快前 3 个轮转 → 64 线程下载 176 个分片并按偏移直接写入预分配 `game.pck`；单片失败/超时（12 s 读超时、90 s 硬超时）自动换源重试，支持断点续传与整包 MD5 校验，成功后以 `--main-pack` 启动引擎。

## 限制

- 需支持 Vulkan 的设备（原版为 Forward+ 管线）。
- Steam 联机 / 成就不可用。

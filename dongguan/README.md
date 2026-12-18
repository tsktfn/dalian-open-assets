# 东关街 · 雨歇后的 201 路

[首页](../README.md) · [按图选模型](../MODELS.md) · [全部下载](../DOWNLOADS.md) · [来源与署名](../CREDITS.md)

| 201 路车厢 | 康德院门洞 | 华春照相馆 |
|:---:|:---:|:---:|
| ![木座与吊环](../preview/dongguan/interior.jpg) | ![大连字墙](../preview/dongguan/wall.jpg) | ![照相馆橱窗](../preview/dongguan/window.jpg) |

## 先挑一个版本

- **只拿一件模型**　[201 路电车](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG12-tram.zip) · [大连字墙](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG13-wall.zip) · [砖拱和木廊](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG14-arch.zip) · [照相馆](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG15-studio.zip) · [星海湾主桥](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG16-bridge.zip)。这些是已移到原点附近的静态集合。
- **给电车拍个近景**　[DG02 · 雨歇，东关街](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG02-street.zip) 有可转动的车轮与摆动吊环，片长 48 秒，15 个镜头。只想试试本机性能时先用 [三秒街景原型](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG01-tram.zip)。
- **沿着街口走进照相馆**　[DG03 · 画里的桥 · 六月一日](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG03-bridge.zip) 保留第八版的长镜头、父子与桥。想只用早期的画纸或海上场景，可以下载 [DG10 · 星海湾与画纸 · 独立场景](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG10-bay.zip)。早期 Paper 工程含本机字体引用，缺字时换用已获授权的字体。
- **直接用图**　[4K 静帧和海报](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG04-prints.zip) 有横、竖构图，[选帧与底片](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG06-frames.zip) 包含第六版选帧、车身试拍及第八版 4K60 的三张原始底片。

## 雨歇，东关街

![首版分镜](../preview/dongguan/contact.jpg)

解压 DG02，保留 mix.wav，用 Blender 5.3.1 打开 Dalian-After-the-Rain.blend。顶部场景列表的 00 是总剪辑。选择下列场景后，在时间线上输入帧号，小键盘 0 切换相机视图。

| 想看什么 | 场景 | 建议帧 | 可查找的名称 |
|:---|:---|---:|:---|
| 车头和吊环 | 01 长江路 | 207、393 | 201 路、转向架、受电弓 |
| 砖墙和门洞 | 02 东关街 | 469、541 | 老砖与石灰字、砖拱与木廊 |
| 门头与橱窗 | 02 东关街 | 600 | 华春照相馆 |
| 老相机与相纸 | 03 华春照相馆 | 697、774 | 桃花芯木与黄铜、旧照片 |
| 积水、雨滴与尾灯 | 04 雨滴与归途 | 44、1040 | 雨滴与银杏 |

[电车结构笔记](sources/TRAM.md) · [院落建模笔记](sources/SOURCES.md) · [正片与白模对照](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG07-study.zip) · [程序化制作源包](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG09-source.zip)

## 画里的桥 · 六月一日

| 东关街路口 | 案头的画 | 星海湾 |
|:---:|:---:|:---:|
| ![长江路](../preview/dongguan/crossing-8.jpg) | ![手绘的桥](../preview/dongguan/album-8.jpg) | ![海上的桥](../preview/dongguan/bridge-8.jpg) |

DG03 工程与 [第八版正片、版本对照](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG08-film.zip) 使用 24 fps。要从照片转场到同一时刻的海边，先对照总剪辑和各场景的帧号。[4K60 版](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG11-uhd.zip) 重新采样了动作，帧号另列。

| 镜头 | 场景与画面 | 总剪辑 24 fps | 场景内 24 fps | 成片 60 fps |
|:---|:---|---:|---:|---:|
| A | 01 街口到前院 | 1–696 | 1–696 | 1–1740 |
| B | 01 橱窗合影 | 697–792 | 697–792 | 1741–1980 |
| C | 02 蜡笔画与车票 | 793–972 | 397–576 | 1981–2430 |
| D | 03 童年海岸 | 973–1152 | 493–672 | 2431–2880 |
| E | 04 今日星海湾 | 1153–1488 | 673–1008 | 2881–3720 |
| F | 02 家庭相册 | 1489–1680 | 961–1152 | 3721–4200 |

[24 fps 机位记录](Camera-Track.json) 共 1,680 条记录。frame 为总帧号，k 为镜头代号，eye 为相机位置，axis 为朝向，lens 为焦距，focus 为对焦距离，shift 为镜头偏移。[60 fps 分段记录](60fps/) 每段均从 1 开始。机位与画面经过艺术调整，不能推算真实街巷尺度。

## 声音

[下载两版 WAV、MIDI 和配器记录](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/DG05-audio.zip)。Rain 文件夹对应 48 秒，Bridge 对应 70 秒。把同一版本的分轨从时间线开始对齐，试听混音时先静音分轨。下方 MP3 为便于预听而转码的副本。

- 《轨道上的潮汐》 [配乐](../preview/audio/tides.mp3) · [环境、车铃和快门](../preview/audio/tram.mp3) · [MIDI](Tides-201.mid)
- 《六月一日》 [配乐](../preview/audio/june.mp3) · [MIDI](June-1.mid) · [音符和演奏参数](June-1-notes.json)

## 重建范围

DG09 从 BUILD.md 开始，覆盖首版的生成和后期。第八版以可编辑 .blend、机位记录和输出为主。首版重建脚本无法一键生成第八版。场景由公开参考和美术设定共同构成，父子主要为背面和侧面机位设计，建筑背面和远楼细节有简化。早期工程说明保留了制作阶段的名称，下载以本页编号为准。

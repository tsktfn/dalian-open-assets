# 潮门 · 连续运镜与场景交接

[潮门](README.md)　·　[段落 CSV](Shots.csv)　·　[画面层 JSON](SceneLayers.json)　·　[章节](Chapters.txt)

![从机尾方向跟随歼-35驶向滑跃甲板](../preview/tide-gate/takeoff.jpg)

## 先从门洞看起

打开 TG12 的 Quayside.blend，定位到第 468 帧，门扇已经转开。打开 TG13 的 Rail.blend，也移到第 468 帧。把两张图按相同尺寸叠放，甲板在上，电车轨道在下。透过舱门的透明区域，就能看到轨道延伸进展厅。其他转场沿用同一时间基准。

## 八个独立画面层

文件中的帧号从 1 开始，起止帧都计入。每秒 24 帧，同一时刻可以有多层重叠。工程输出采用 3840 × 1728。成片的调色、热流、题字和混音另在后期完成。

| 下载 | Blender 文件 | 覆盖帧 | 查看帧 | 画面关系 |
|:---|:---|:---|---:|:---|
| [TG12](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG12-deck.zip) | Quayside.blend | 1–507 | 95 | 从大连湾到甲板。门打开后，433 至 507 帧把 Rail 放在下层。 |
| [TG13](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG13-gallery.zip) | Rail.blend | 433–900 | 651 | 镜头从轨面让到车侧，车尾让出东关街。721 至 900 帧，下层接 Bridge。 |
| [TG13](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG13-gallery.zip) | Bridge.blend | 721–1152 | 933 | 双桥相对。光圈从 985 至 1152 帧让出下层 Bowl。 |
| [TG13](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG13-gallery.zip) | Bowl.blend | 985–1455 | 1288 | 球场升起，中圈长出手轮。在 1448 至 1455 帧，让相同的轮毂从球场光线过渡至展厅光线。 |
| [TG13](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG13-gallery.zip) | Return.blend | 1448–1616 | 1539 | 第二扇门。从门内往外看，底层用 Departure。 |
| [TG12](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG12-deck.zip) | Departure.blend | 1448–2040 | 1720 | 25 架折翼驻机和一架主角机。前 169 帧与门洞衔接，末段经三维体积云过渡。 |
| [TG14](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG14-aerial.zip) | Mist.blend | 2013–2076 | 2033 | 前景体积云。歼-35 在此作为遮挡物。云雾按线性透明度叠在两段空中镜头之前。 |
| [TG14](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG14-aerial.zip) | Dalian.blend | 2017–2688 | 2226 | 穿云后跟随战机。与 Departure 重叠 24 帧，两侧按同一轨迹摄影。镜头渐渐升高，在大连海岸上空收尾。 |

| 预览 | 预览 | 预览 |
|:---:|:---:|:---:|
| ![门内的轨道](../preview/tide-gate/gate.jpg)<br>433–507　甲板与电车 | ![从展厅看向机群](../preview/tide-gate/return.jpg)<br>1448–1616　展厅与甲板 | ![从港口上方飞向云层](../preview/tide-gate/flight.jpg)<br>2013–2076　飞行与云层 |

## 剪辑与声音的十六个定位点

下表按影片中的段落划分，和上方画面层的覆盖边界不同。时间码按时、分、秒、帧书写。第 1 帧对应 00:00:00:00，48 kHz 下每帧对应 2000 个采样。[下载配乐和分轨](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG17-sound.zip)　·　[下载透明题字](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG18-title.zip)

| 段号 | 入点 | 首帧 | 内容 |
|:---|:---|---:|:---|
| A | 00:00:00:00 | 1 | 大连湾 · 舰与船厂 |
| B | 00:00:03:12 | 85 | 舷号 · 浪上 |
| C | 00:00:07:12 | 181 | 弧线 · 舰艏至舰岛 |
| D | 00:00:11:12 | 277 | 甲板 · 一扇门 |
| E | 00:00:16:12 | 397 | 转动 |
| F | 00:00:18:00 | 433 | 第一次 · 推进 |
| G | 00:00:21:03 | 508 | 穿过潮汐盘 |
| H | 00:00:25:12 | 613 | 201 路 · 一声铃 |
| I | 00:00:30:12 | 733 | 东关街 · 字墙 |
| J | 00:00:37:12 | 901 | 星海湾 · 倒悬的桥 |
| K | 00:00:48:00 | 1153 | 梭鱼湾 · 海上升场 |
| R | 00:01:00:12 | 1453 | 第二次 · 归航 |
| S | 00:01:08:00 | 1633 | 歼-35 · 掠过甲板 |
| T | 00:01:24:12 | 2029 | 云隙 · 星海湾 |
| U | 00:01:36:00 | 2305 | 眼底 · 山与城 |
| V | 00:01:44:00 | 2497 | 山海之间 · 潮门 |

# 梭鱼湾 · 从海面到看台

[首页](../README.md) · [100 个机位](CAMERAS.md) · [27 幅晨景](MORNING.md) · [拍摄手记](MAKING.md) · [来源与署名](../CREDITS.md)

![比赛夜的梭鱼湾](../preview/bay/FN.jpg)

## 按用途取材

| 用途 | 直接下载 | 打开后先看 |
|:---|:---|:---|
| 做背景或搭景 | [球场本体](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY17-arena.zip)、[工作船](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY18-boat.zip)、[磁带](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY19-tape.zip) | [静态集合用法](../MODELS.md) |
| 讲解建筑结构 | [SY01 · 72.4 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY01-model.zip) | SuyuBay.blend 场景 02 第 170 帧，六组构件分开 |
| 重拍比赛与海港 | [SY02 · 862.8 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY02-stadium.zip) | 62620_3D.blend 场景 03，自由换机位 |
| 拍清晨空场 | [SY03 · 322.6 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY03-morning.zip) | Morning.blend 第 1–27 帧，每帧一个机位 |
| 看海湾与幕墙 | [SY04 · 704.4 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY04-seafront.zip) | Seafront.blend 的 01 远景与 02 近景 |
| 做日夜对照 | [SY05 · 207.0 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY05-morning.zip) | 同编号 Morning 和 Match，27 幅晨景中有 22 幅另拍夜景 |
| 做海报或调色 | [海报与剧照](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY07-press.zip)、[线性底片](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY08-negatives.zip) | 无字图、透明标题、16 张 EXR 和 4 张晨景 PNG |
| 拿场内屏幕与贴图 | [SY11 · 42.6 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY11-graphics.zip) | art 中的票根、旗帜、灯箱和手机屏幕 |
| 重新剪辑 | [SY15 · 1.48 GB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY15-edit.zip) | 62620-Edit.blend 内场景 00 和 Media 文件夹 |

## 建筑、球网与摄影机

| 日光模型 | 从海上看 | 足球撞网 |
|:---:|:---:|:---:|
| ![日光模型](../preview/model/S1.jpg) | ![船上看球场](../preview/bay/FC.jpg) | ![足球和球网](../preview/bay/FH.jpg) |

SY01 是 1∶500 展示模型。按集合编号找台基、看台、双螺旋步道、外墙、灯桥和罩棚。可直接查看[分解图](../preview/model/E170.jpg)和[平面、剖面与立面 SVG](Section.svg)。

SY02 是比赛夜的六场景工程，球场中圈为原点，X 向东、Y 向北、Z 向上，单位米。场景 01 的第 228 帧看罩棚，476 看海港，751 看看台，1127 看球网，1997 看港湾全景。场景 02 的第 103 帧看磁带，1458 看按键，1800 看手机。

如果切帧后取景跳回原镜头，切到 03 外景或 04 道具，选中相机按 Ctrl + 小键盘 0。这两处与正片共用模型，修改前建议另存副本。05 是海报，06 是环视。看台与林带用了视口简化，最终渲染可能消耗更多内存。

- [机位表](Cameras.csv) 有 100 条记录。先按镜头名或相机代号查场景与参考帧，再看位置、焦距、视场与画幅。
- [运动表](CameraMotion.csv) 覆盖 2,100 帧，24 fps，帧号从 1 开始。旋转四元数按 w、x、y、z 排列。[球路数据](Flight.json) 可配合进球特写查阅。
- [下载全部机位图和制作过程](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY10-cameras.zip) · [下载制作源包](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY12-source.zip)。源包先读 README.md，按需选择 Model、Standalone 或 Audio 等步骤。在独立目录运行，核对 Blender、字体和依赖位置。工程说明中的目录按制作时的目录结构书写。

## 五处 360° 环视

[下载 8192 × 4096 等距柱状全景](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY06-panoramas.zip)。把 JPG 放进支持 360° 的查看器。配套 [JSON](panorama/) 记录机位和初始视角。在 SY02 切到场景 06，输入相应帧号，用 Cycles 检查球面投影。

|预览|预览|预览|
|:---:|:---:|:---:|
| ![双螺旋跑道](../preview/panorama/VR1_mini.jpg)<br>**VR1** 双螺旋跑道 · 第 560 帧 | ![南看台上空](../preview/panorama/VR2_mini.jpg)<br>**VR2** 南看台上空 · 第 751 帧 | ![北门上空](../preview/panorama/VR3_mini.jpg)<br>**VR3** 北门上空 · 第 1237 帧 |
| ![中圈金雨](../preview/panorama/VR4_mini.jpg)<br>**VR4** 中圈金雨 · 第 1401 帧 | ![航道上空](../preview/panorama/VR5_mini.jpg)<br>**VR5** 航道上空 · 第 1953 帧 |  |

## 剪辑、字幕与声音

《第62620人》长 87.5 秒。[HD 放映版](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY14-film.zip) · [4K 放映版](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY16-uhd.zip) · [海港无字幕片段与进球特写](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY13-clips.zip) · [中英文 SRT 和 VTT](captions/)

SY15 便携剪辑版要整体解压。保留 Media 目录，切到 00 场景的电影剪辑工作区。第 08 轨使用 1920 × 864 的无字代理。原始 4K ProRes 底片没有随包分发，第 09 轨预留给自备画面。关闭 08，启用 07，可从三维场景重新渲染，光学效果与调色需另做。要改字幕，关 10 并开 11、12。13 负责片头和片尾计数。

[下载 48 kHz 六分轨、立体声和 5.1 混音](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.0.0/SY09-audio.zip)。01–06 分别是口哨、道具、看台、海湾、球网和配乐，起点相同。环境轨和动作轨有长段留白，试听球网可跳到约 46 秒。下方 MP3 是预听副本。

[口哨](../preview/audio/whistle.mp3) · [海湾](../preview/audio/harbour.mp3) · [看台](../preview/audio/crowd.mp3) · [球网](../preview/audio/net.mp3) · [配乐](../preview/audio/voice.mp3) · [MIDI](ExtraVoice.mid)

场景根据公开资料重建，楼位、岸线、训练场、座位分区与人物运动有艺术调整。画面和录音均非赛事现场记录。详见[取景依据](sources/Research.md)和[音源、材质、字体](sources/Credits.md)。

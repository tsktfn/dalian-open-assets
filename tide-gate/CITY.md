# 海岸拼装 · 在大连替换一个地标

[潮门](README.md)　·　[TG09 电影版海岸 · 424.1 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG09-coast.zip)　·　[TG11 九个图层 · 215.1 MB](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG11-landmarks.zip)

![局部地标与引桥的拼装预览](../preview/tide-gate/kit.jpg)

## 先换星海广场

1. 解压 TG11，打开 Dalian_Kit.blend。第 1 至 5 帧分别查看海岸、大桥、广场、城堡与球场。
2. 在“大连 · 海岸拼装”集合里选 SQ 对应的空物体。保留它的位移和旋转，把实例集合换成自己的广场模型。原件以米为单位，基点在广场中心的水面高度。
3. 切换回第 3 帧查看广场，检查步道和海岸能否接上。如果更换大桥，请同时检查主跨与两侧引桥。要在新文件里自动组装，可在物体模式下运行包内 Parts/Compose_City.py 一次。重复执行会添加新的实例。

## 四个基点

坐标取自影片的美术模型，供模型拼接和视角复现使用。位置与高度含艺术调整。采用以东经 121.585°、北纬 38.876° 为中心的 WGS84 等距方位投影。下表单位为米，Z=0 对应片中的水面。旋转角在 Blender 的 XY 平面内绕 +Z 逆时针为正。

| 地标 | 编号 | 东 | 北 | 高 | 绕 Z 轴 | 定位方式 |
|:---|:---|---:|---:|---:|---:|:---|
| 星海湾大桥主跨 | BRG | -579.35 | -1028.24 | 0.00 | -8.95° | 主跨中心在水面上的投影。替换主跨时对齐两岸引桥接头。 |
| 星海广场 | SQ | -172.00 | 580.00 | 0.00 | -9.00° | 铺装中心，角度对应椭圆短轴。 |
| 城堡酒店 | CASTLE | 439.00 | 174.00 | 44.00 | -22.00° | 台地与塔群的基点。远景体量。 |
| 梭鱼湾足球场 | SY17 | 3033.00 | 8386.00 | 2.67 | -15.24° | 球场中心，SY17 的本地原点已投放在这里。 |

[基点 CSV](sources/Anchors.csv)　·　[GeoJSON](sources/Anchors.geojson)　·　[投影](sources/Dalian_AEQD.prj)　·　[原点、轴向与角度](sources/Origin.json)　·　[九层放置表](sources/Placement.csv)

## 在别的引擎中使用

- 原生文件中 X 朝东、Y 朝北、Z 向上。GLB 内 X 朝东、Y 向上、−Z 朝北，单位都是米。若使用原生 glTF 变换，可直接读 TG11 的 Parts/Placement.json 中每个条目的 glTF_translation_m 与 glTF_rotation_xyzw。
- 如果项目使用厘米，X 朝北、Y 朝东、Z 向上，目标位置可写成 (100 × north_m, 100 × east_m, 100 × up_m)。先检查引擎导入器是否已经转换过轴向与单位。
- TG09 已把地标放进整体城市。TG11 单件按局部原点制作。将整体模型与同一地点的局部件重叠会产生双影，请先隐藏或移走需要替换的部分。船厂、舰体与展厅使用独立的布景坐标。

## 地理数据来源

城市底图 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)，经 [Geofabrik](https://download.geofabrik.de/asia/china/liaoning.html) 取得。区域提取、投影、标签精简与估高后的地理数据库遵循 [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)。[TG09](https://github.com/tsktfn/dalian-open-assets/releases/download/v1.1.0/TG09-coast.zip) 的 Geography/Base/shore.ndjson.gz 提供可机读数据，Geography/Derived 保存建筑、地形等派生内容。地形使用 USGS SRTM，经 [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) 提供。请保留[原始署名和修改说明](sources/CREDITS.md)。

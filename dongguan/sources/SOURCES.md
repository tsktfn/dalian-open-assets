# 雨歇，东关街　院落与橱窗

片中 18 至 27 秒，摄影机沿着一条用红砖、木门和旧式橱窗围合的动线，从康德院的“大连”字墙转向华春照相馆。三段镜头共用一座三维院落。站在门外能透过门洞看到的灯、照片和自行车，走进去仍在原处。

## 实景依据

- [《大连日报》2024 年 11 月的街区采访](https://dalian.runsky.com/2024-11/08/content_6249145.html)记录了康德院的红砖围墙、“大连”字样和阶梯式坐席。墙体开口、浅色墙基、上层窗格与白字的相对位置另参照了[东关街摄影集](https://confusingstone.pixnet.net/blog/posts/8234827379)及[紫荆网图文报道](https://bau.com.hk/web/article/1413460751866724352/web/content_1413460751866724352.html)。
- [大连市西岗区政府转载的《大连日报》报道](https://www.dlxg.gov.cn/xwzx/xgyw/187658.htm)介绍了华春照相馆旧址的相机陈列、摄影体验和街区影展。黑板上的 1928 年取自[《今传媒》对东关街老商号的记述](https://media.people.com.cn/n1/2016/0526/c404394-28382512.html)。
- 为让观众穿过门洞后便能看到照相馆，创作时重新安排了院落与店铺的位置。绿色镶金门头、两侧拱廊、室内陈设、雨后秋景、招牌字体及街巷尺寸均带有美术设计成分。场景没有测绘精度，不能据此推断实际步行路线或还原某一年的街区原貌。

## 模型与画面

| 镜头 | 时间轴帧 | 镜头参数 | 画面 |
|---|---|---|---|
| G | 433–504 | 28.1 mm，f/3.2 | 从低处侧移到门洞正中，银杏叶从窗前飘过 |
| H | 505–576 | 25.6 mm，f/4.25 | 穿过木梁与砖廊，显出完整的照相馆门头 |
| I | 577–648 | 31.2 mm，f/2.32 | 从鎏金字俯向左侧橱窗，焦点移到老相机 |

- 墙体逐砖生成，字形按每块砖的表面裁切，灰缝处自然断开。拱砖、木廊、窗框、门头花饰、雨水篦子、摄影器材、自行车、花盆、树枝和银杏叶均为三维几何。叶片和沿玻璃滑落的水滴用关键帧控制。
- 橱窗的街景相片来自本项目的 201 路电车工程及成片 L 镜头。旧照片的纸边和褪色由几何与材质节点生成。小像用程序绘制剪影。外部报道及游客照片仅作观察参考，没有置入画面。没有使用卫星影像、航拍或私人档案。
- 文字由本机 Windows 字体转为网格，包括华文行楷、华文新魏、华文中宋、黑体和 Bahnschrift。构建脚本使用这些本地字体，查看已打包的场景无需安装字体文件。
- 天空及部分基础表面使用项目已有的 [Poly Haven CC0 素材](https://polyhaven.com/license)，包括 [Kloppenheim 01 Pure Sky](https://polyhaven.com/a/kloppenheim_01_puresky)、[Asphalt 02](https://polyhaven.com/a/asphalt_02)、[Weathered Brown Planks](https://polyhaven.com/a/weathered_brown_planks)、[Red Brick 03](https://polyhaven.com/a/red_brick_03)、[Brick Wall 001](https://polyhaven.com/a/brick_wall_001)、[Concrete Wall 004](https://polyhaven.com/a/concrete_wall_004) 和 [Rusty Metal 02](https://polyhaven.com/a/rusty_metal_02)。

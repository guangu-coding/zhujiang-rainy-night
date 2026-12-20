# 珠江新城 · 雨夜 / 黄昏 3D 城市

用 three.js 从零构建的珠江北岸城市夜景，单文件、零依赖、可直接双击打开。

**在线体验**：https://guangu-coding.github.io/zhujiang-rainy-night/
（国内备用线路：https://zhujiangxinchen-night-from-peng.traesite.cn）

![蓝调时刻](docs/shot-bluehour.jpg)
![雨夜](docs/shot-rainy-night.jpg)
![猎德大桥](docs/shot-bridge.jpg)
![黄昏全景](docs/shot-dusk.png)

## 功能

- **双天气**：雨夜 ⇄ 黄昏，电影感运镜转场，天色、雾色、窗灯、水面反射同步过渡
- **六个机位**：全景总览、广州塔、CBD、猎德大桥、江畔步道、高空俯瞰
- **电影漫游**：自动运镜动画
- **Dolly Zoom**：推拉镜头同时反向变焦，主体不变、背景急剧伸缩
- **全城灯光秀**：楼群窗格彩色光带流动，保留暖色窗光做底
- **车流光轨**：猎德大桥 34 辆车的长曝光拖影
- **一镜到底**：21 秒连续镜头，从江面拉到 96 米高空
- **延时摄影**：车流加速、天色推进
- **城市声景**：车流底噪、江风、船笛，音量随镜头高度变化
- **拍照 / 分享**：一键导出画面、复制带机位的分享链接

## 技术

| 模块 | 做法 |
|---|---|
| 渲染 | three.js 0.160，本地内联，无 CDN |
| 天空 | 自定义 ShaderMaterial，`uDusk` 插值雨夜/黄昏两套色阶 |
| 楼群 | `mergeGeometries` 合并为单 mesh，窗格、楼层、冠灯全部在片段着色器里程序化生成 |
| 水面 | 镜像相机 + 768×432 RT 平面反射，菲涅尔混合 |
| 后处理 | EffectComposer + UnrealBloom + 自定义调色 pass |
| 音频 | Web Audio 程序化雨声 + `<audio>` BGM + AnalyserNode 频谱驱动楼群脉冲 |

### 关键取舍

- **单文件交付**：`index.html` 内联全部依赖，代价是 1.17 MB 体积，换取"双击即开、零部署成本"
- **合并 draw call**：300+ 栋楼合并成一个 mesh，靠顶点属性区分个体，避免逐个绘制
- **关闭抗锯齿**：`antialias: false`，改用后处理补偿，省下约 15% 帧时间
- **反射降分辨率**：反射 RT 只有主画面的 1/4，肉眼几乎不可辨

## 运行

```
git clone https://github.com/guangu-coding/zhujiang-rainy-night.git
```

直接打开 `index.html`。或起本地服务：

```
npx serve .
```

## 开发方式

本项目以 AI 协作（vibe coding）方式完成：由我定义产品体验与技术方向，通过多轮迭代验收，驱动 AI 生成与修改代码。累计 12 个版本里程碑，每版打 Git tag 可回溯。

## 版本

`v1.0.0` 首版 → `v1.1` 生长动画修复 → `v2.0` 移除城市生长 → `v2.5` 街道细节 → `v2.9` 楼群体量 → `v3.0` 空间错位 → `v3.1` Dolly Zoom → `v3.2` 灯光秀修正

## 说明

背景音乐 `bgm.mp3` 仅用于个人演示，版权归原作者所有，如需商用请自行替换。

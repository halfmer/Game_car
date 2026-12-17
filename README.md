# APEXLINE · 环球公路旅行（开源蒸馏试玩版 / Open-Source Distilled Playable Demo）

**[下载单文件 Demo](https://github.com/halfmer/Game_car/raw/refs/heads/main/index.html)** · 保存为 `index.html`，用支持 WebGL2 的浏览器打开即可离线游玩。

## 2026 年 12 月 17 日更新 · 星湾游乐园与四角挑战

### 新增玩法

按 `M` 打开地图，前往 **星湾奇幻游乐园 · 正门广场**。停车后按 `U` 下车，走到设施入口按 `E` 体验，按 `C` 切换视角。

- **八项设施支持第一人称视角**。可以坐矿业飞车打靶，乘海盗船、飓风飞椅、摩天轮或旋转木马，也可以开碰碰车、跑卡丁车，或坐星光巡游小火车看夜景。
- **嘉年华游戏街**有套圈、飞镖打气球、力量锤和记忆灯阵。完成其中两项即可获得一颗通票星。
- **四角挑战**各有地图标记。开车到发光棱晶旁按 `E` 开始，挑战中再次按 `E` 可退出。首次集齐四枚徽章可额外获得 3,000 CR 和 1,500 XP，进度随本地存档保存。

| 方位与目的地 | 玩法 | 通关目标 |
| --- | --- | --- |
| 西北 · 赤壁丹霞 | 追光测速门 | 依次冲过 6 道门，过门均速达到 90 km/h |
| 东北 · 雪原林海 | 冰湖连漂环 | 在 75 秒内漂过至少 3 个不同冰环，累计 6,000 分 |
| 东南 · 群岛长堤 | 灯塔接力 | 依次点亮 7 座灯标，每过一标补满氮气并增加 8 秒 |
| 西南 · 热带雨林 | 图腾寻踪 | 沿梯田和瀑布寻找 8 枚翡翠图腾，连续收集可延时 |

### 操控优化与问题修复

- **人物移动**　步行和冲刺速度均提升 50%。起步逐渐加速，松键后自然减速。待机、行走、跑动、起跳、下落和落地动作连续过渡。
- **游乐设施**　矿业飞车按轨道实际距离行进，减少坡顶和坡底的顿挫。高速旋转时平滑衔接画面与镜头。海盗船受重力回摆，顺势按 `W` / `S` 能越荡越高，松键后摆幅逐渐减小。
- **主环路**　修整四角接缝、支路交汇处的护栏和路面碰撞，修复车辆高速过弯时被接缝突然挡停的问题。
- **道路交通**　增加分区域车流和多款民用车辆，路口车辆沿转弯路线行驶，过弯时按弯道曲率调整车速。

本次发布仍为单文件 Web 试玩版。园内可乘坐星光巡游小火车。独立的 Unity 六站观光电车及 Windows 启动器不包含在此版本中。

---

> **AI 辅助生成标注（AI-Assisted Generation Notice）**  
> 本项目的程序化场景、渲染与物理调优、打包适配及部分文档均在**人工主导设计、审查与实机验证**下由 **AI 辅助生成**。详情请参阅 [AI_DISCLOSURE.md](./AI_DISCLOSURE.md)。
>
> **开源界限声明（Open-Source Scope Notice）**  
> 本仓库仅公开发布**蒸馏、压缩后的单文件可运行 WebGL2 试玩版（`index.html`）**及相关说明、许可与第三方致谢文档；**不含**可读原始工程源码（`src/`）、内部烘焙/基准/自动化测试工具链（`tools/`、`tests/`）、原始提示词（Prompts）、Unity 工程、原始 `.blend`/参考美术素材及第三方版权音乐。详情请参阅 [OPEN_SOURCE_BOUNDARY.md](./OPEN_SOURCE_BOUNDARY.md)。

---

## 项目简介

**APEXLINE · 环球公路旅行** 是一款基于 **WebGL2 + WebAssembly（Rapier 3D 物理引擎）** 的浏览器端开放世界驾驶试玩 Demo，支持零安装直接运行：

- **即开即玩**：单文件 `index.html` 内置 WebGL2 渲染管线、Rapier 3D 刚体/悬挂物理、Draco 几何解码器、Basis Universal KTX2 纹理转码器及多线程 Web Worker 地形流式加载；
- **多样化地貌与驾驶体验**：支持公路巡航、漂移、越野、上下车步行探索、水上载具、动态昼夜与全局天气（晴/雨/雾/雪）；
- **零版权音频依赖**：本开源试玩版已彻底剥离本地第三方音乐文件，默认使用内置的 **Web Audio API 程序化合成器电台**，同时支持玩家在浏览器本地导入自己的音频文件（仅在浏览器本地播放，不上传服务器）。

---

## 快速开始（运行与部署）

### 方式 1：本地直接打开
下载本仓库后，直接用现代浏览器（Chrome / Edge / Firefox，需支持 **WebGL2**）双击打开根目录下的 `index.html` 即可开始试玩。

### 方式 2：本地静态服务器运行（推荐）
```bash
# Python 3
python -m http.server 8080

# 或 Node.js
npx serve .
```
然后在浏览器访问 `http://localhost:8080`。

### 方式 3：一键部署到 GitHub Pages
本仓库已内置 `.nojekyll`，推送到 GitHub 后：
1. 进入仓库 **Settings → Pages**；
2. Source 选择 **Deploy from a branch**，分支选 `main` / `/ (root)`；
3. 保存后即可通过 `https://halfmer.github.io/Game_car/` 在线游玩。

---

## 基础操作说明

| 功能 | 键盘默认按键 |
| :--- | :--- |
| 加速 / 刹车倒车 / 转向 | `W` `S` `A` `D` 或 方向键 |
| 手刹 / 漂移 / 跳跃 | `Space` |
| 氮气推进 / 奔跑 | `Shift` |
| 上下车 | `U` |
| 切换汽车、两轮载具或步行 | `B` |
| 设施互动 / 开始或退出挑战 | `E` |
| 切换镜头视角 / 自由镜头 | `C` / `V` |
| 菜单 / 帮助 | `P` / `H` |
| 世界地图 | `M` |
| 驾驶时切换拍照模式 / 步行时做动作 | `Z` |

---

## 开源界限一览

| 分类 | 本仓库状态 | 说明 |
| :--- | :---: | :--- |
| 蒸馏压缩版可玩入口（`index.html`） | **已开源（Apache-2.0）** | 无可读源码注释与内部路径，已适配离线/GitHub Pages 与内置合成器电台 |
| 开源文档、界限声明、AI 标注与第三方许可 | **已开源（Apache-2.0）** | `README.md`、`LICENSE`、`NOTICE`、`OPEN_SOURCE_BOUNDARY.md`、`AI_DISCLOSURE.md`、`THIRD_PARTY_NOTICES.md` |

完整条款请阅读 [OPEN_SOURCE_BOUNDARY.md](./OPEN_SOURCE_BOUNDARY.md)。

---

## 第三方组件与资产致谢

本试玩版内置以下合规开源库与 CC0 公共领域素材，完整许可信息见 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)：

- **Rapier 3D SIMD 0.21.0** (Dimforge) — Apache License 2.0
- **Google Draco Decoder** — Apache License 2.0
- **Binomial Basis Universal Transcoder** — Apache License 2.0
- **Poly Haven 扫描材质与 HDR 天空** — CC0 1.0 Universal

---

## 许可证（License）

本仓库公开发布的蒸馏试玩产物与文档遵循 **[Apache License 2.0](./LICENSE)** 开源协议，具体适用范围以 [OPEN_SOURCE_BOUNDARY.md](./OPEN_SOURCE_BOUNDARY.md) 与 [NOTICE](./NOTICE) 为准。

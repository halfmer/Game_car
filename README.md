# APEXLINE · 环球公路旅行（开源蒸馏试玩版 / Open-Source Distilled Playable Demo）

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
| 上下车 / 登船上岸 | `F` |
| 切换载具 / 步行模式 | `V` |
| 切换镜头视角 | `C` |
| 暂停菜单 / 设置 | `Esc` |
| 世界地图 | `M` |
| 拍照 / 动作 | `Z` / `E` |

---

## 开源界限一览

| 分类 | 本仓库状态 | 说明 |
| :--- | :---: | :--- |
| 蒸馏压缩版可玩入口（`index.html`） | **已开源（Apache-2.0）** | 无可读源码注释与内部路径，已适配离线/GitHub Pages 与内置合成器电台 |
| 开源文档、界限声明、AI 标注与第三方许可 | **已开源（Apache-2.0）** | `README.md`、`LICENSE`、`NOTICE`、`OPEN_SOURCE_BOUNDARY.md`、`AI_DISCLOSURE.md`、`THIRD_PARTY_NOTICES.md` |
| 原始工程源码（`src/`） | **闭源保留** | 核心物理、渲染器、世界生成、关卡与 UI 原始源码不开源 |
| 离线资产管线与性能测试工具（`tools/`、`tests/`） | **闭源保留** | 模型烘焙、KTX2 压缩、自动化基准与回归测试脚本不开源 |
| AI 开发提示词与内部设计审计文档（Prompts / `docs/`） | **闭源保留** | 全部提示词与内部重构审计报告不开源 |
| Unity 工程、`.blend` 源文件、参考图与版权音乐 | **闭源/剔除** | 不包含任何受第三方版权保护的音视频与参考图 |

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

# 开源界限声明（Open-Source Scope & Boundary）

本文档明确界定本 GitHub 仓库的**开源内容范围**与**闭源保留边界**，以避免授权范围产生歧义。

## 1. 本仓库公开发布并遵循 Apache-2.0 的内容

仅限本仓库实际提交并公开的文件：

1. `index.html`：经过蒸馏、打包与 AST 压缩混淆（Minified）后的单文件 WebGL2 可玩试玩版（Demo）；
2. 本仓库内的公开说明、边界声明、AI 披露、第三方致谢及配置文档（`README.md`、`LICENSE`、`NOTICE`、`OPEN_SOURCE_BOUNDARY.md`、`AI_DISCLOSURE.md`、`THIRD_PARTY_NOTICES.md`、`.gitignore`、`.nojekyll`）。

上述公开发布文件按 [LICENSE](./LICENSE)（Apache License 2.0）及 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md) 所载明的第三方协议提供。

## 2. 明确不开源（闭源保留）的内容

以下内容**不包含**在本仓库内，也不在本仓库的 Apache-2.0 授权范围内，其全部权利由原作者单独保留：

1. **原始可读源代码（`src/`）**：包括但不限于物理封装、车辆动力学调校源码、WebGL2 渲染器源码、程序化世界与道路生成算法源码、AI 交通/行人系统源码、任务/事件/UI/音频系统源码；
2. **核心构建、烘焙与自动化 QA 工具链（`tools/`、`tests/`）**：包括模型与 LOD 烘焙脚本、纹理压缩管线、硬件性能基准回放框架、穿模扫描器及自动化回归测试套件；
3. **全部提示词（Prompts）与内部研发文档（`docs/`）**：包括用于 AI 辅助研发的系统提示词、架构重构提示词、调优指令、审计报告及实验数据；
4. **未公开工程与原始美术工程文件**：包括 Unity 工程文件、Blender（`.blend`）原始高模与工程文件、开发期参考图（`ref_Art/`）及内部测试截图/日志；
5. **第三方版权音频**：本开源版已完全剔除本地商业/版权音乐，仅保留本地 Web Audio API 程序化合成音效。

## 3. 使用边界提醒

- 允许依据 Apache-2.0 协议下载、运行、部署（如 GitHub Pages）及学习交流本仓库公开发布的蒸馏试玩产物；
- 未经作者明确书面许可，不得将本仓库的公开发布视为对任何闭源源码、原始工程文件、提示词或未公开资产的授权；
- 本仓库内置的第三方开源组件（Rapier、Draco、Basis Universal）与 CC0 素材（Poly Haven）各自继续受其原始许可证约束，二次分发时请保留 [LICENSE](./LICENSE)、[NOTICE](./NOTICE) 与 [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)。

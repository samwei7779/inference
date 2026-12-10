<!-- Ultralytics 🚀 AGPL-3.0 License - https://ultralytics.com/license -->

# 项目结构说明

本文面向首次阅读仓库的开发者，介绍 workspace 组成、主要目录职责，以及一次推理请求在原生 Rust 与浏览器构建中的流转方式。

## 项目概览

`ultralytics-inference` 是一个 Rust workspace，包含原生推理库/命令行程序和浏览器 WebAssembly crate。另有 `web/` 下的 TypeScript npm 包，它封装 WASM 绑定并为 ONNX、TFLite 模型选择相应的浏览器推理后端。

```mermaid
flowchart TB
    workspace["Rust workspace<br/>Cargo.toml"]
    core["根 crate: ultralytics-inference<br/>Rust 库 + CLI"]
    wasm["crates/web<br/>ultralytics-inference-web<br/>WASM 绑定"]
    npm["web/<br/>@ultralytics/yolo<br/>TypeScript npm 包"]
    ort["ONNX Runtime<br/>原生后端"]
    ortweb["ort-web<br/>浏览器 ONNX 后端"]
    litert["LiteRT.js<br/>浏览器 TFLite 后端"]

    workspace --> core
    workspace --> wasm
    npm --> wasm
    npm --> litert
    core --> ort
    wasm --> core
    wasm --> ortweb
```

根 `Cargo.toml` 将 `.` 与 `crates/web` 声明为 workspace 成员，但 `default-members` 只有根 crate。因此，从仓库根目录执行普通 `cargo build` 或 `cargo test` 时不会默认构建仅供 `wasm32` 使用的浏览器 crate。

## 目录结构

```text
.
├── Cargo.toml / Cargo.lock       # Rust workspace、根 crate、依赖与 feature 配置
├── README.md                    # 英文项目说明
├── README.zh-CN.md              # 中文项目说明
├── src/                         # Rust 核心库与 CLI 实现
│   ├── lib.rs                   # 库入口、模块导出与公共 API
│   ├── main.rs                  # CLI 二进制入口
│   ├── model.rs                 # YOLOModel、模型会话及预测流程
│   ├── source.rs                # 图片、目录、视频、摄像头及流输入
│   ├── preprocessing.rs         # 图像预处理与输入张量准备
│   ├── postprocessing.rs        # 模型输出解码与任务后处理
│   ├── results.rs               # 统一的推理结果类型
│   ├── metadata.rs / task.rs    # 模型元数据与任务类型
│   ├── inference.rs / device.rs # 推理配置、精度与设备选择
│   ├── batch.rs                 # 批处理
│   ├── tracker/                 # 多目标跟踪器及其匹配、滤波和 GMC 实现
│   ├── cli/                     # CLI 参数解析、预测和跟踪命令
│   ├── annotate.rs              # 结果绘制与图像标注（annotate feature）
│   ├── visualizer/              # 调色板、关键点骨架与窗口查看器
│   └── ...                      # 下载、错误、日志、OCR、运行时与辅助模块
├── crates/
│   └── web/                     # wasm32 WebGPU/WASM crate 与 JS 绑定
├── web/
│   └── src/index.ts             # npm 包的 TypeScript API 和后端选择
├── tests/                       # 集成测试
├── examples/                    # 库 API 示例
├── docs/                        # CUDA、DGX、OpenVINO 等专题说明
├── assets/                      # 示例图片等仓库资源
└── .github/workflows/           # CI、格式检查与发布工作流
```

### Rust 核心模块

| 路径 | 职责 |
| --- | --- |
| `src/lib.rs` | 定义 crate 模块边界并导出 `YOLOModel`、`InferenceConfig`、`Results` 等主要 API。原生专用模块通过 target cfg 隔离，使 wasm crate 可以重用与平台无关的代码。 |
| `src/model.rs` | 实现原生 `YOLOModel`：加载模型和元数据、创建推理会话、预热模型，并编排预处理、推理与后处理。 |
| `src/source.rs` | 将路径、目录、glob、内存图像、视频、摄像头或网络流抽象成 `Source` / `SourceIterator`。视频能力由 `video` feature 控制。 |
| `src/preprocessing.rs`、`src/postprocessing.rs` | 准备模型输入，并按任务类型把输出转换为面向使用者的结果。 |
| `src/results.rs`、`src/metadata.rs`、`src/task.rs` | 描述检测框、掩码、关键点、分类概率、深度图等结果，以及模型任务和元数据。 |
| `src/inference.rs`、`src/device.rs`、`src/batch.rs` | 管理推理选项、执行设备和批量处理。 |
| `src/tracker/` | 提供跟踪器、运动估计、卡尔曼滤波和匹配等实现；模块受 `track` feature 控制。 |
| `src/cli/`、`src/main.rs` | 将命令行输入转换为库调用，并处理预测/跟踪运行时的输入读取、批处理和输出。 |
| `src/annotate.rs`、`src/visualizer/` | 绘制推理结果；窗口显示依赖 `visualize`，图像标注依赖 `annotate`。 |
| `src/download.rs`、`src/ocr.rs`、`src/openvino.rs`、`src/cuda_inference.rs` | 分别支持资源下载、OCR、原生 OpenVINO IR，以及可选 CUDA 预处理路径。 |

## crate 与浏览器边界

- **根 crate** 提供 Rust 库和 CLI。原生构建通过 ONNX Runtime 执行模型，可按 Cargo feature 选择加速后端。模型、输入源和文件 I/O 等原生能力不会编入 `wasm32-unknown-unknown` 构建。
- **`crates/web`** 是 wasm32 专用 crate，依赖核心 crate 的平台无关部分，并提供 JavaScript/WASM 绑定。ONNX 模型通过 `ort-web` 在浏览器中运行；TFLite 路径则由 Rust 提供预处理/后处理管线，推理由 JavaScript 侧 LiteRT.js 完成。
- **`web/`** 是发布为 `@ultralytics/yolo` 的 TypeScript 包。`YOLO.load()` 根据模型格式选择 ONNX 或 TFLite 引擎，并将 WASM 实现包装成 JavaScript API。
- **`tests/` 与 `examples/`** 分别承载集成测试和可运行的库用法示例；`.github/workflows/` 维护 CI、格式化和发布自动化。

## 原生推理流程

CLI 与库 API 最终复用核心模型和处理逻辑。CLI 先将输入源转为图像/帧并按批处理；`YOLOModel` 准备输入张量、调用模型运行时，再按任务生成 `Results`。跟踪、OCR、可视化和保存属于结果消费阶段的可选能力。

```mermaid
flowchart LR
    input["调用方 / CLI"]
    source["Source<br/>SourceIterator"]
    batch["BatchProcessor<br/>批次与帧"]
    model["YOLOModel"]
    prep["preprocessing<br/>图像 → 张量"]
    runtime["推理后端<br/>ONNX Runtime / 可选原生 OpenVINO"]
    post["postprocessing<br/>按任务解码"]
    results["Results"]
    tracking["tracker<br/>可选"]
    outputs["OCR / 标注 / 窗口显示 / 保存<br/>按需启用"]

    input --> source --> batch --> model
    model --> prep --> runtime --> post --> results
    results --> tracking --> outputs
    results --> outputs
```

单张图像也可以直接通过库 API 传入；此时不必经过 CLI 的 `SourceIterator` 和 `BatchProcessor`，但仍由 `YOLOModel` 使用同一核心推理链路。

## 浏览器推理流程

浏览器包按模型格式分派后端。ONNX 分支在 WASM 中完成预处理、推理与后处理；TFLite 分支将预处理和后处理留在 Rust/WASM，把模型执行交给 LiteRT.js。

```mermaid
flowchart TD
    caller["网页 / JavaScript 调用方"]
    api["web/src/index.ts<br/>YOLO.load()"]
    format{"模型格式"}
    wasmapi["crates/web<br/>WASM 绑定"]
    core["共享核心逻辑<br/>metadata / preprocessing / postprocessing / results"]
    ort["ort-web<br/>WebGPU 或 WASM CPU"]
    pipeline["YoloPipeline<br/>Rust/WASM 预处理"]
    litert["LiteRT.js<br/>WebGPU 或 WASM 推理"]
    finish["后处理并返回 Results"]

    caller --> api --> format
    format -- "ONNX" --> wasmapi --> core --> ort --> finish
    format -- "TFLite" --> pipeline --> litert --> pipeline
    pipeline --> finish
    finish --> caller
```

## 测试、示例与构建入口

- Rust 单元测试与其对应模块并置；跨模块行为测试位于 `tests/integration_test.rs`。
- `examples/` 展示基础预测、配置、任务、标注和跟踪等库用法；个别示例需要对应 feature。
- `docs/` 存放 CUDA、DGX、OpenVINO 等部署/加速主题文档。
- `.github/workflows/ci.yml` 覆盖 Rust、平台和 WebAssembly 检查；`format.yml` 负责格式检查，发布工作流分别处理 Rust crate 与 npm 包。
- 原生构建和测试从根 workspace 执行。浏览器 crate 需要 `wasm32-unknown-unknown` 目标；npm 包的构建还需要 wasm-pack 与 TypeScript 编译。

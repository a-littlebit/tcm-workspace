# TCM 资产盘点与上传清单（2026-11-30）

范围：`tcm_backend/{inference,client,tongue}`、`tcm_experiments`、`tcm_frontend`、`tongue-train`。
**不含** `tcm_data`、`tcm_proto`。

约定：

- 不校验 sha256，只按**文件大小 + 文件数**人工核对。
- GitHub 只放已追踪的代码/配置/测试；网盘**每个项目最多一个压缩包**。
- 网盘包解压到 `D:/workspace/src/tcm/` 根目录，以维持现有相对路径。
- `.venv`、`node_modules`、`dist`（前端构建产物）不上传，靠安装/重建。

---

## 一、GitHub 侧现状

| 项目 | 本地仓库 | 已追踪文件 | 体积 | GitHub 状态 |
|---|---|---:|---:|---|
| 推理后端 | `tcm_backend/inference` | 243 | 1.2 MB | 已上传至 `tcm_backend`，待改名 `tcm_inference_backend` |
| 客户端 | `tcm_backend/client` | 19 | ~0 MB | 待上传 |
| 舌象后端 | `tcm_backend/tongue` | 20 | ~0 MB | 待上传 |
| 实验原型 | `tcm_experiments` | 235 | 29.4 MB | 待上传 |
| 前端 | `tcm_frontend` | 97 | 0.5 MB | 已上传至 `tcm_frontend` |
| 舌象训练 | `tongue-train` | 39 | 0.2 MB | 待上传 |

GitHub 侧总量约 **31 MB**，不需要往网盘搬任何已追踪文件。

---

## 二、网盘资产包

### 1. `tcm_inference_backend_assets_2026-11-30.zip`

| 项目 | 内容 |
|---|---|
| 源路径 | `tcm_backend/inference/artifacts/` |
| 大小 / 文件数 | 141 MB / 9 |
| 恢复到 | `tcm_backend/inference/artifacts/` |

包含：

- `bge-small-zh-v1.5/`（ONNX 嵌入模型）
- `vectors.npy`（41 MB，古籍向量）
- `vectors.manifest.json`
- `formulas.jsonl`（8.9 MB）

**不要上传**：`.venv/`（211 MB）、`var/`（18 MB，本地 SQLite）。

---

### 2. `tcm_tongue_backend_assets_2026-11-30.zip`

| 项目 | 内容 |
|---|---|
| 源路径 | `tcm_backend/tongue/models/` |
| 大小 / 文件数 | 181 MB / 4 |
| 恢复到 | `tcm_backend/tongue/models/` |

包含：

- `v17_tdx/model.pt` — 四轴（舌色/苔色/厚薄/腻否）
- `v24_shape_only/model.pt` — 舌形 8 个头
- `dual_caps.json` — 原子可用性 cap
- `README.md` — 来源与用途说明

这是线上实际加载的三个文件，必须进网盘包。

---

### 3. `tcm_experiments_assets_2026-11-30.zip`

**已按用户更正重做**：原始数据 `data/` 才是必须上传的；`.cache/` 可重建，`model/tongue/emb/` 未使用。

| 项目 | 内容 |
|---|---|
| 源路径 | `tcm_experiments/` 下多个忽略目录 |
| 恢复到 | `tcm_experiments/` 对应子目录 |
| 最终包 | 源 4.01 GB / 压缩 3.91 GB / 8822 文件 |

| 路径 | 大小 | 文件数 | 说明 |
|---|---:|---:|---|
| `data/` | 191 MB | 5 | **原始数据**：症状/方剂/药性/禁忌 + `舌象.zip` |
| `model/tongue/origin/` | 3.67 GB | 6344 | 舌象原始图像（搬过来是为了用它的数据） |
| `model/tongue/Tongue2/` | 147 MB | 2461 | 第二类舌象图像 |
| `model/tongue/probe/` | 16 KB | — | 探针代码/结果 |
| `dist/bundle-2026.11.30.2/` | 10 MB | — | 当前发布包 |

**明确不进包**：`.cache/`（0.28 GB，可重建）、`model/tongue/emb/`（0.11 GB，未使用）、旧版 `dist/bundle-*`。

---

### 4. `tongue_train_assets_2026-11-30.zip`

| 项目 | 内容 |
|---|---|
| 源路径 | `tongue-train/` 下 `data/`、`out/` |
| 恢复到 | `tongue-train/` 对应子目录 |

**建议包含（约 7.0 GB）**：

| 路径 | 大小 | 文件数 | 说明 |
|---|---:|---:|---|
| `data/tonguedx/` | 5.89 GB | 12699 | TongueDx 原始数据集，不可重建 |
| `data/tmc/` | 0.86 GB | 13445 | TMC-Tongue 原始数据集 |
| `out/v8_384/`、`out/v16_phone/`、`out/v31_axes_pale/` | 约 273 MB | — | 标定/评估脚本默认引用 |
| `out/dual_caps.json`、日志与 metrics | 小 | — | 结果留档 |

**待你决定**：

| 路径 | 大小 | 说明 |
|---|---:|---|
| `out/` 其余 27 个实验版本 | 约 2.2 GB | 含全部则整包约 **9.3 GB**；线上和默认脚本都不用 |

---

### 5. `tcm_frontend` / `tcm_backend/client`

**不需要网盘包**。

- `tcm_frontend/dist/` 2.4 MB：构建产物，可 `npm run build` 重建。
- `tcm_frontend/node_modules/` 230 MB：`npm install` 重装。
- `tcm_backend/client/`：无大资产。

---

## 三、需要你拍板的两项

1. `tcm_experiments` 包是否包含 `model/tongue/origin/`（+3.67 GB）？→ **包含**（便于以后删本地项目）。
2. `tongue-train` 包是否包含 `out/` 全部 30 个权重版本（+2.2 GB）？→ **不包含**，只留生产 + 基线。

## 四、已生成压缩包

存放目录：`_netdisk_packages/`。均为 ZIP64，**解压到 `D:/workspace/src/tcm/` 根目录**即可还原相对路径。不做 sha256 校验，只核对文件大小与条目数。

| 包名 | 源大小 | 压缩包大小 | 文件数 | 状态 |
|---|---:|---:|---:|---|
| `tcm_inference_backend_assets_2026-11-30.zip` | 0.14 GB | 0.10 GB | 9 | 已生成，待上传 |
| `tcm_tongue_backend_assets_2026-11-30.zip` | 0.18 GB | 0.16 GB | 4 | 已生成，待上传 |
| `tcm_experiments_assets_2026-11-30.zip` | 4.01 GB | 3.91 GB | 8,822 | 已重做（含 data/），待上传 |
| `tongue_train_assets_2026-11-30.zip` | 7.19 GB | 6.93 GB | 26,170 | 已生成，待上传 |

四个包的条目数已逐一核对，与预期一致。源文件**一个都没删**。

`_netdisk_packages/packages.json` 记录了每个包的源字节数、压缩后字节数、文件数和耗时。

## 五、链接回填

上传完成后把链接发我，我写入 `ASSET_LINKS.md` 与各仓库 README 的「资产获取」段落。当前占位见 `ASSET_LINKS.md`。

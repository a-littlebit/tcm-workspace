# TCM 工作区

中医脾胃辅助诊疗平台的工作区总入口。系统面向医生端，把「问诊 → 辨证 → 出方 → 病历」做成一条可审计的 Agent 流程，目标部署环境是 **CPU / 2C2G 单进程**，推理期不依赖 GPU、不装 torch、不引入 Redis 或消息队列。

本仓库只放跨项目文档、资产清单和仓库索引；代码与运行资产在六个独立仓库中。

## 文档入口

- [文档导航](DOCS_INDEX.md)
- [资产盘点与上传清单](ASSET_INVENTORY_2026-11-30.md)
- [网盘资产链接](ASSET_LINKS.md)：百度网盘 `tcm_netdisk` 目录，提取码 `sd2q`
- [压缩包元数据](_netdisk_packages/packages.json)

## 系统一览

| 层 | 组件 | 职责 |
|---|---|---|
| 交互 | `tcm_frontend` | 医生端 Web：患者、会话、辨证/方剂/病历面板、回溯 |
| 接入 | `tcm_client` | 医生工位本地进程：本地舌象推理 + 其余 API 流式反代 |
| 业务 | `tcm_inference_backend` | Agent 会话、辨证、出方、安全校验、病历、HTTP/SSE |
| 感知 | `tcm_tongue_backend` | 舌象图片 → `tongue_atoms.v1` 契约 payload |
| 知识 | `tcm_experiments` | 旧原型与离线知识资产：bundle、corpus、评测 |
| 训练 | `tcm_tongue_train` | 舌象模型训练：权重、cap 表、阈值 |

## 仓库关系

![仓库关系与资产流向](docs/pictures/tcm_repo_relation.png)

七个仓库的分工与依赖：

| 仓库 | 角色 | 关键产物 | 消费方 |
|---|---|---|---|
| [`tcm-workspace`](https://github.com/a-littlebit/tcm-workspace) | 工作区总入口 | 文档索引、资产清单、网盘链接 | 人 |
| [`tcm_inference_backend`](https://github.com/a-littlebit/tcm_inference_backend) | 正式业务后端 | Agent 会话、辨证/出方/病历 API、SSE | 前端、客户端 |
| [`tcm_frontend`](https://github.com/a-littlebit/tcm_frontend) | 医生端前端 | `dist/` 静态产物 | 后端或客户端托管 |
| [`tcm_client`](https://github.com/a-littlebit/tcm_client) | 本地接入层 | 本地舌象 API + `/api/v1/**` 反代 | 浏览器 |
| [`tcm_tongue_backend`](https://github.com/a-littlebit/tcm_tongue_backend) | 舌象推理 | 契约 payload（22 个原子三态） | 客户端 |
| [`tcm_experiments`](https://github.com/a-littlebit/tcm_experiments) | 旧原型 / 知识资产 | `dist/bundle-*`、`corpus.jsonl` | 推理后端 |
| [`tcm_tongue_train`](https://github.com/a-littlebit/tcm_tongue_train) | 舌象训练 | `model.pt`、`dual_caps.json`、阈值 | 舌象后端 |

拆分不是为了「微服务好看」，而是三条硬边界：

- **运行环境不同**：舌象要 torch + GPU/CPU 推理，业务后端用 Python 3.12 且不装 torch；两者不能同进程。
- **发布节奏不同**：前端、后端、客户端可以独立发版；训练仓只在换模型时更新。
- **知识与代码分离**：`tcm_experiments` 只产离线 bundle，正式后端只读 bundle，不在运行期依赖原型代码。

## 服务拓扑

![服务拓扑与请求链路](docs/pictures/tcm_service_topology.png)

### 开发态

```
浏览器 5173
  │  /api、/healthz
  ▼
tcm_client 8765
  ├─ 本地 /api/v1/tongue/analyze  → tcm_tongue（torch）
  └─ 其余 /api/v1/** 流式反代 ───► tcm_inference_backend 8000
```

前端 Vite 把 `/api` 和 `/healthz` 都代理到 **8765**，不是 8000；否则舌象请求永远到不了本机模型。

### 演示 / 生产态

- **方案 A**：`tcm_inference_backend` 监听 8000，用 `TCM_API_WEB_DIR` 托管 `tcm_frontend/dist`，浏览器只访问 8000。
- **方案 B**：`tcm_client` 监听 8765，托管同一份 `dist`，同时把业务请求反代到 8000；舌象仍在本机推理。

两种方案都保持同源，前端不需要改任何地址。舌象后端与推理后端**没有 HTTP 调用**，只通过契约文件与客户端衔接。

## 一次问诊的数据流

1. 医生在 `tcm_frontend` 输入主诉，前端 `POST /api/v1/sessions/{id}/messages`。
2. 请求经 `tcm_client` 反代到 `tcm_inference_backend`；`RunHub` 启动一轮，返回 SSE。
3. 后端按当前 `Stage` 只绑定该阶段允许的工具，Agent 通过 `recall_atoms` 找候选原子，再用 `add_symptoms` / `exclude_symptom` 写入证据。
4. 证据变化清空下游结论；Agent 调 `diagnose` 得到证型、档位、判据命中与待补项。
5. 证据充分时调 `recommend_formulas`，指南方按安全规则分成 `primary` / `backup` / `blocked`；古籍方只做佐证，不影响主方。
6. 医生可在面板改证据、选方、改病历；所有写操作都过阶段门控和忙标志。
7. 前端收到 `state_changed` 后防抖拉一次 `GET /sessions/{id}` 快照；快照是面板的唯一持久数据源。SSE 丢帧不会让界面停在错误中间态。
8. 一轮结束发 `done`；`finish` 后会话进入 `completed` 并冻结。

## 资产与知识流

| 流向 | 内容 | 说明 |
|---|---|---|
| 训练 → 舌象后端 | `v17_tdx` 四轴、`v24_shape_only` 舌形、`dual_caps.json` | 线上只加载这三个文件 |
| 实验 → 推理后端 | `dist/bundle-2026.11.30.2` | 通过 `TCM_BUNDLE_DIR` 挂载，运行期不读原型代码 |
| 实验 → 推理后端 | `corpus.jsonl` → `vectors.npy` | `etl/build_vectors.py` 离线构建古籍向量 |
| 前端 → 托管方 | `tcm_frontend/dist` | 后端或客户端单端口托管 |
| 网盘 → 各仓库 | 四个资产包 | 链接与解压路径见 [`ASSET_LINKS.md`](ASSET_LINKS.md) |

## 工程亮点

- **Agent 编排**：7 个会话阶段、13 个工具，按阶段动态绑定工具；工具层再做一次冻结/阶段/参数校验，模型越权调用会被结构化拒绝。
- **流式交互**：SSE 推送文本增量、工具调用/结果、状态变更；`RunHub` 缓冲已发生事件，刷新页面可用 `from=begin` 重新挂上进行中的轮次。
- **状态一致性**：LangGraph + SQLite checkpointer 持久化完整会话；前端以快照为准，流式事件只做增量展示。
- **安全闸门**：红旗命中直接 `halted` 并冻结；方剂再做配伍、妊娠、毒性、症状/证型禁忌四类校验，分为 `block` / `downgrade` / `warn`。
- **部署约束**：单 worker、SQLite、2C2G CPU；推理进程不装 torch，舌象模型留在医生工位。
- **质量基线**：501 个后端测试通过；55 例 gold 回放 Top-1 51/51、档位 51/52。

每个项目仓库内还有自己的 `README.md` 与 `docs/INDEX.md`。辨证算法、Agent 状态机、召回融合和安全检测的细节，见 [`tcm_inference_backend` 的架构文档](https://github.com/a-littlebit/tcm_inference_backend/blob/main/docs/architecture.md)。

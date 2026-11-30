# TCM 工作区文档导航

统一入口。六个项目各自有 README 与 `docs/INDEX.md`；实施过程记录已归入各仓库 `docs/archive/`，不作为当前行为依据。

| 项目 | 定位 | 入口 |
|---|---|---|
| 推理后端 | 正式比赛项目，Agent 驱动的辨证/出方/病历后端 | [README](tcm_backend/inference/README.md) · [文档索引](tcm_backend/inference/docs/INDEX.md) |
| 医生端前端 | 与推理后端配套的 Web 界面 | [README](tcm_frontend/README.md) · [文档索引](tcm_frontend/docs/INDEX.md) |
| 客户端 | 本地舌象/脉象采集与代理 | [README](tcm_backend/client/README.md) · [文档索引](tcm_backend/client/docs/INDEX.md) |
| 舌象后端 | 线上舌象推理（两份 veto 权重） | [README](tcm_backend/tongue/README.md) · [文档索引](tcm_backend/tongue/docs/INDEX.md) |
| 实验原型 | 方法论与历史数据来源；初赛不使用 | [README](tcm_experiments/README.md) · [文档索引](tcm_experiments/docs/INDEX.md) |
| 舌象训练 | 训练仓，产出舌象权重与数据集 | [README](tongue-train/README.md) · [文档索引](tongue-train/docs/INDEX.md) |

## 工作区级文档

- [资产盘点与上传清单](ASSET_INVENTORY_2026-11-30.md)
- [网盘链接回填表](ASSET_LINKS.md) —— 上传完成后回填
- [压缩包元数据](_netdisk_packages/packages.json)

`tcm_data` 和 `tcm_proto` 不在本次上传/整理范围内。

## 归档约定

各仓库 `docs/archive/` 存放已完成的 spec、plan 与旧版 README。需要了解「为什么这么做」时查归档；需要了解「现在怎么做」时看 README 与当前文档。

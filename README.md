# TokenHub · 大模型 Token 价格对比平台

面向央国企 AI 决策者的大模型 Token 价格对比与选型可视化工具。统一解析多家上游供应商不同格式、不同单位的报价文件，归一化到同一计量单位（元/百万 tokens），支持跨厂商横向对比、渠道竞争力排名与官网刊例价实时抓取。

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.168-009688?logo=fastapi&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white">
  <img alt="Ant Design" src="https://img.shields.io/badge/Ant_Design-5-0170FE?logo=antdesign&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-24-2496ED?logo=docker&logoColor=white">
  <img alt="License" src="https://img.shields.io/badge/License-Proprietary-lightgrey">
</p>

---

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [快速开始](#快速开始)
  - [本地开发](#本地开发)
  - [Docker 部署](#docker-部署)
- [项目结构](#项目结构)
- [数据来源](#数据来源)
- [数据模型](#数据模型)
- [报价导入模板](#报价导入模板)
- [API 文档](#api-文档)
- [已知限制](#已知限制)

---

## 功能特性

- **统一归一化**：将多份格式、单位各异的报价文件（CSV / Excel）统一归一化到「元/百万 tokens」人民币口径，支持跨厂商横向对比。
- **时段与分辨率维度**：
  - 语言模型区分**时段**（全时段 / 空闲时段 / 高峰时段，如 DeepSeek 空闲/高峰价、LT 高峰期行）；
  - 视频模型区分**分辨率**（480P / 720P / 768P / 1080P / 2K / 4K）。
  - 矩阵、明细、上传对比均按「同时段 / 同分辨率」对齐，不会把不同时段或不同分辨率的价格混在一起取最低价。
- **多维筛选**：按厂商、能力类别（语言 / 视频 / 图像 / 语音 / 向量 / 3D / OCR / 视觉理解等）、计费模式（输入 / 输出 / 缓存命中 / 缓存写入 / 按秒 / 按张 / 按字符）、报价来源筛选。
- **渠道竞争力排名**：基于「价格竞争力 + 最低价命中率 + 折扣力度 + 覆盖度」加权评分，输出各报价渠道（及厂商维度）的综合竞争力排名，支持按模型系列细分。
- **Ant Design Pro 界面**：ProLayout 侧边导航（数据总览 / 分系列对比 / 全量明细 / 上传 Excel 对比 / 官网抓取）、ProTable 检索与分页、StatisticCard 指标卡，支持深色 / 浅色主题一键切换并记忆。
- **可视化图表**：基于 Ant Design Charts（AntV G2 5）——各厂商最低输入价对数散点、输出/输入价格倍率、各来源折扣力度、厂商覆盖模型数 Top 10、报价记录类别分布。
- **官网实时抓取**：手动触发抓取阿里百炼、火山方舟、百度千帆、智谱、DeepSeek、Kimi、MiniMax 等平台官网刊例价，支持历史抓取快照查看。
- **上传 Excel 对比**：提供标准导入模板，上传后与系统内同模型最低价逐条对比；每份上传按批次持久化保留（原件 + 解析记录 + 元信息），可下载原件、删除批次。
- **汇率折算**：美元报价按可配置汇率（默认 7.2）折算为人民币后参与对比。
- **离线可用**：前端所有依赖打包进本地静态资源，不依赖任何外部 CDN，内网环境可正常运行。
- **数据导出**：明细与矩阵一键导出 CSV / Excel。

---

## 技术栈

| 层次 | 选型 |
|---|---|
| 后端框架 | FastAPI + Uvicorn |
| 数据解析 | openpyxl（Excel）/ csv |
| 前端框架 | React 18 + TypeScript + Vite 6 |
| UI 组件 | Ant Design 5 + Ant Design Pro（ProLayout / ProTable / ProCard / StatisticCard / PageContainer） |
| 图表 | Ant Design Charts 2.x（基于 AntV G2 5） |
| 主题 | 深色（默认）/ 浅色，可一键切换并记忆；支持 URL 参数 `?theme=light` / `?theme=dark` |
| 部署 | Docker（自包含镜像，x86_64） |

---

## 快速开始

### 本地开发

**环境要求**：Python 3.12+、Node.js 18+、npm。

```bash
# 1. 克隆仓库
git clone <repo-url>
cd tokenhub

# 2. 创建虚拟环境并安装后端依赖
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. 解析上游报价数据（生成 data/pricing.json）
python -m app.parser

# 4. 构建前端（首次或改动前端代码后）
cd frontend
npm install
npm run build
cd ..

# 5. 启动服务
uvicorn app.main:app --host 127.0.0.1 --port 8765
```

浏览器访问 <http://127.0.0.1:8765>。

> **前端开发调试**（可选）：`cd frontend && npm run dev`（Vite 5173 端口，已配置 `/api` 代理到 8765）。修改前端后需重新执行 `npm run build` 才会更新正式页面。

也可以使用一键启动脚本：

```bash
./start.sh
```

### Docker 部署

项目提供**自包含镜像**：数据作为种子内置，容器首次启动时自动初始化到 `/app/data`，无需额外准备数据文件。

```bash
# 1. 构建镜像（x86_64 / linux/amd64）
docker build --platform linux/amd64 -t tokenhub:latest .

# 2. 运行容器（端口 9401）
docker run -d \
  --name tokenhub \
  --restart unless-stopped \
  -p 9401:9401 \
  -v /opt/tokenhub-data:/app/data \
  tokenhub:latest
```

浏览器访问 <http://localhost:9401>。

**数据持久化说明**：

- 挂载卷 `/opt/tokenhub-data:/app/data` 用于持久化上传批次、抓取快照与抓取链接配置。
- 镜像内置 `entrypoint.sh` 采用 **copy-on-first-run** 策略：容器启动时若 `/app/data/pricing.json` 不存在，则从内置种子（`/app/data-init`）自动填充，因此无论是全新部署、挂载空卷还是已有数据的卷，数据都能正确加载。

**跨服务器分发**：

```bash
# 导出镜像
docker save tokenhub:latest | gzip > tokenhub_latest.tar.gz

# 目标服务器加载并运行
docker load < tokenhub_latest.tar.gz
docker run -d --name tokenhub --restart unless-stopped -p 9401:9401 \
  -v /opt/tokenhub-data:/app/data tokenhub:latest
```

---

## 项目结构

```
tokenhub/
├── app/                    # FastAPI 后端
│   ├── main.py             # 应用入口、路由、静态资源托管
│   ├── parser.py           # 上游报价文件解析与归一化
│   ├── fetcher.py          # 官网刊例价抓取器
│   ├── uploader.py         # 上传 Excel/CSV 解析
│   ├── matrix.py           # 分系列 · 分能力对比矩阵
│   ├── ranking.py          # 渠道/厂商竞争力排名
│   ├── official.py         # 官方原价共识推断
│   ├── dimensions.py       # 时段 / 分辨率维度
│   ├── taxonomy.py         # 能力分类与系列划分
│   ├── store.py            # 上传批次持久化仓库
│   ├── template.py         # 报价导入模板生成
│   ├── exporter.py         # 数据导出（Excel/CSV）
│   └── compare_export.py   # 比价汇总导出
├── frontend/               # 新版 Ant Design Pro 前端（React + TS + Vite）
│   ├── src/
│   │   ├── App.tsx         # ProLayout 框架、主题、路由与数据加载
│   │   ├── components/     # KpiCards / OverviewCharts / MatrixTable / DetailTable
│   │   └── pages/          # 数据总览 / 同模型对比 / 全量明细 / 上传对比 / 官网抓取
│   └── dist/               # npm run build 产物，由 FastAPI 托管
├── static/                 # 旧版单页（ECharts），保留于 /static 作回退
├── data/
│   ├── pricing.json        # 解析后的标准价格数据（系统报价）
│   ├── snapshots/          # 官网抓取快照
│   └── uploads/batches/    # 上传批次（原件 + 解析记录 + 元信息）
├── templates/              # 报价导入模板（xlsx）
├── Dockerfile              # 自包含镜像构建文件
├── entrypoint.sh           # 容器启动脚本（数据 copy-on-first-run）
├── requirements.txt        # Python 依赖
└── start.sh                # 本地一键启动脚本
```

---

## 数据来源

解析以下上游报价文件（目录路径按项目实际配置）：

| 来源 | 覆盖 | 单位 |
|---|---|---|
| 火山方舟 CSV ×2 | 豆包全系 / Seedance / Seedream / embedding | 元/千tokens、元/张、元/万字符 |
| 数智公司价格表 | 智谱 / MiniMax / DeepSeek / Kimi / 字节方舟 / 阿里百炼 | 元/百万tokens |
| Token 汇总（云南联通） | Claude / GPT / Gemini / 国内全系 | 美元 & 元/百万tokens |
| 【报价】Token 汇总 | 国内全系 + Seedance + Wan | 元/百万tokens、元/秒 |
| 大模型 API 报价-LT | 深度求索 / Kimi / GLM / Qwen / 豆包 | 元/百万tokens |
| 联通云价格表 | Qwen3.5 / MiniMax / Wan2.6 | 元/千tokens、元/秒 |
| 百度云报价清单 | DeepSeek / GLM / Kimi / Qwen 等 | 折扣 |
| 昆分报价 | 万相 3.0 / Seedance / Vidu | 元/秒、元/百万token |

---

## 数据模型

每条价格记录统一归一化到「元/百万 tokens」人民币口径，携带以下字段：

| 字段 | 含义 |
|---|---|
| `vendor` | 厂商（如阿里云、字节跳动、DeepSeek） |
| `provider` | 报价来源 / 渠道（如数智公司、火山方舟、上传: 来源名） |
| `model` | 模型名称 |
| `category` | 能力类别（语言 / 视频 / 图像 / 语音 / 向量等） |
| `mode` | 计费模式（input / output / cache 等） |
| `unit` / `price` / `currency` | 原始单位、原始报价数值与币种 |
| `list_price` | 原价（刊例价 / 目录价 / 官方原价） |
| `discount` / `discount_label` | 折扣比例（0.88）与展示文本（8.8 折） |
| `final_price` / `normalized_price` | 折扣价（实际成交价，图表与对比均采用） |
| `time_slot` / `time_slot_label` | 时段（全时段 / 空闲时段 / 高峰时段） |
| `resolution` / `resolution_label` | 视频分辨率（480P / 720P / 768P / 1080P / 2K / 4K） |
| `comparable` | 是否可与 token 类记录直接对比 |

**原价 / 折扣 / 折扣价填法**：各来源按「原价列 + 折扣列 + 折后价列」解析；火山方舟优惠价用刊例价回填原价并按「优惠/刊例」推导折扣；数智公司为官网刊例价（无折扣）；百度云仅报折扣（不臆造单价）；美元报价保留原币种，归一字段按可配置汇率折算人民币。

---

## 报价导入模板

模板文件由 `app/template.py` 生成（含 `报价明细` / `填写说明` / `可选值` 三个 sheet），可通过上传页「下载标准导入模板」按钮或 `GET /api/template` 获取。

| 列 | 必填 | 规则 |
|---|---|---|
| 报价来源 | 选填 | 供应商/渠道名，展示为「上传: 报价来源」 |
| 厂商 | 选填 | 阿里云 / 字节跳动 / DeepSeek 等，留空按模型名推断 |
| 模型名称 | 必填 | 与官方一致；系统按归一化键跨来源对齐 |
| 能力 | 必填 | 深度思考 / 文本生成 / 视频生成 / 图像生成 / 语音模型 / 向量模型 |
| 计费项 | 必填 | 输入 / 输出 / 缓存命中 / 缓存写入 / 按秒 / 按张 / 按字符 / 按 Token |
| 单位 | 必填 | token 类：元/百万tokens、元/千tokens、美元/百万tokens；视频：元/秒；图像：元/张；语音：元/万字符 |
| 原价 / 折扣 / 折扣价 | 至少填一项 | 三者填任意两项自动推算第三项；折扣支持 8.8 折 / 0.88 / 8.8 / 88% |
| 币种 | 选填 | CNY / USD，美元按配置汇率折算 |
| 规格/上下文、备注 | 选填 | 上下文档位、分辨率说明等 |
| 时段 | 选填 | 全时段 / 空闲时段 / 高峰时段（留空默认全时段） |
| 分辨率 | 选填 | 480P / 720P / 768P / 1080P / 2K / 4K / 全部分辨率 |

---

## API 文档

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/api/health` | 健康检查 |
| GET | `/api/meta` | 筛选维度元数据（含折扣统计、上传批次统计） |
| GET | `/api/pricing` | 价格查询，支持 `vendor` / `provider` / `category` / `mode` / `model` / `comparable` 过滤 |
| GET | `/api/compare` | 按模型名聚合跨厂商报价对比 |
| GET | `/api/summary` | 厂商汇总统计（最低价 / 均价 / 模型数） |
| GET | `/api/matrix` | 分系列 · 分能力对比矩阵 |
| GET | `/api/compare-matrix` | 旧版语言模型对比矩阵（兼容保留） |
| GET | `/api/ranking` | 渠道 / 厂商综合竞争力排名（含各模型系列细分） |
| GET | `/api/fetch-sources` | 查询各平台抓取链接 |
| PUT | `/api/fetch-sources` | 修改抓取链接 |
| POST | `/api/fetch-sources/reset` | 恢复默认抓取链接 |
| POST | `/api/fetch` | 触发官网抓取（`platform` 为空抓全部） |
| GET | `/api/template` | 下载报价导入模板（xlsx） |
| POST | `/api/upload` | 上传报价文件，返回解析结果 + 与系统最低价对比 |
| GET | `/api/uploads` | 已保存的上传批次列表 |
| GET | `/api/uploads/{batch_id}` | 查看单个批次详情 |
| GET | `/api/uploads/{batch_id}/file` | 下载批次原件 |
| DELETE | `/api/uploads/{batch_id}` | 删除批次 |
| GET | `/api/snapshots` | 历史抓取快照列表 |

---

## 已知限制

1. **官网实时抓取**：阿里百炼、火山方舟、百度千帆等官网定价页多为 JS 动态渲染或需登录，静态抓取往往只能拿到空结果。如需稳定实时抓取，需针对各平台接入其开放 API 或使用浏览器自动化。
2. **美元价格**：海外模型（Claude / GPT / Gemini）原始报价为美元，归一字段按可配置汇率折算人民币参与对比（保留 `currency=USD` 与原始美元价）。
3. **单位不可比项**：视频（元/秒）、图像（元/张）、语音（元/万字符）等与 token 类不可直接对比，已在 `comparable` 字段标记区分。

---

## License

本项目为内部专有软件（Proprietary），未开源。仅供授权范围内使用。
# Token-price-comparison-tool

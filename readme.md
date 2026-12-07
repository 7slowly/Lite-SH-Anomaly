<div align="center">
  <img src="docs/images/hero.png" alt="SafeHome — 面向智能家居的轻量化异常检测" width="100%">

  <p>
    <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
    <a href="#界面">界面</a> &nbsp;·&nbsp;
    <a href="#性能">性能</a> &nbsp;·&nbsp;
    <a href="#文档">文档</a>
  </p>
</div>

## 概览

SafeHome 把异常检测放进智能家居的日常里。它面向摄像头、门锁与家庭网关这类低算力设备，在流量到达时完成判断，再把结果安静地呈现在一个界面上。

从数据、算法到服务与界面，这里是一套能完整跑起来的系统，而不只是一次实验。

| **实时可见** | **为边缘而生** | **有据可查** |
| :--- | :--- | :--- |
| WebSocket 推送检测结果，异常预警附带攻击类型与置信度，不必刷新页面。 | 规则前置过滤，再交给轻量化孤立森林与简化自编码器。100ms 推理、30MB 内存是设计上限。 | 历史记录、审计日志与性能指标同处一屏，每一次判断都能回溯。 |

## 界面

深色界面把信息留在需要的地方：安全概览、实时检测、设备管理、历史记录、性能监控与操作日志。

<img src="docs/images/interface-detection.png" alt="实时检测与检测结果" width="100%">

<p align="center">实时检测：设备流量、检测状态与逐条结果，按时间排开。</p>

<img src="docs/images/interface-devices.png" alt="设备管理" width="100%">

<p align="center">设备管理：在线状态、位置、分组与安全评分，一眼就能看清。</p>

## 工作方式

```mermaid
flowchart LR
  A[设备流量与公开数据集] --> B[预处理与特征工程]
  B --> C[规则前置过滤]
  C --> D[轻量化模型]
  D --> E[Django 服务]
  E --> F[Vue 界面与预警]
```

检测链路刻意做短：先让简单规则过滤掉大部分正常流量，再把可疑样本交给模型。这是「轻量化」真正发生的地方。

## 性能

以下数字取自 [algorithm/evaluation/evaluation_report.json](algorithm/evaluation/evaluation_report.json) 的同一次评测，未做二次修饰。KNN 与 SVM 仅作为精度对照基线，不承担边缘部署目标。

| 模型 | F1 | 召回率 | 平均推理延迟 | 备注 |
| :--- | ---: | ---: | ---: | :--- |
| 轻量化自编码器 | 0.889 | 0.980 | 0.048 ms | 152 个参数 |
| 轻量化孤立森林 | 0.666 | 0.900 | 2.018 ms | 50 棵树，采样 256 |
| KNN（基线） | 0.982 | 0.968 | 0.311 ms | 精度对照 |
| SVM（基线） | 0.987 | 0.975 | 0.069 ms | 精度对照 |

## 技术栈

| 层 | 技术 |
| :--- | :--- |
| 算法 | Python · Pandas · scikit-learn · PyTorch |
| 服务 | Django 4.2 · Django REST Framework · Channels · MySQL |
| 界面 | Vue 3 · TypeScript · Element Plus · ECharts · Vite |
| 采集 | ESP32 · Wireshark · IoT-23 |

## 快速开始

需要 Python 3.10+、Node.js 18+，以及本机 MySQL。数据库与密钥通过环境变量配置（`DB_NAME`、`DB_USER`、`DB_PASSWORD`、`DB_HOST`、`DB_PORT`、`DJANGO_SECRET_KEY`，见 [backend/config/settings.py](backend/config/settings.py)），仓库中不保存凭据。

```bash
# 后端 · http://localhost:8000
cd backend
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

# 前端 · 另开一个终端
cd frontend
npm install
npm run dev
```

打开 `http://localhost:3000`，API 文档在 `http://localhost:8000/api/docs/`。想重跑数据与模型：

```bash
python data/scripts/run_pipeline.py     # 生成、预处理、特征分析
python algorithm/run_training.py       # 训练、评估、生成对比报告
```

<details>
<summary>项目结构</summary>

```text
algorithm/    轻量化模型、特征工程、评估与部署监控
backend/      Django 服务：用户、设备、检测、日志、算法接口
data/         原始 / 处理后数据与处理脚本
docs/         论文、架构图、API 文档、开发总结与界面截图
frontend/     Vue 3 可视化界面
```

</details>

## 文档

- [完整架构图](docs/tech-docs/面向智能家居的轻量化异常检测系统%20完整架构图.md) · [毕业论文完整稿](docs/thesis/毕业论文完整稿.md) · [设计总说明](docs/thesis/设计总说明-可CV版.md)
- [用户认证 API](docs/tech-docs/API文档-用户认证模块.md) · [告警 API](docs/tech-docs/Alert-API.md) · [算法优化总结](algorithm/OPTIMIZATION_SUMMARY.md)
- [界面截图](docs/screenshots) · [架构与流程图](docs/images) · [阶段开发总结](docs/dev-summaries)

## 关于

本项目为物联网工程专业毕业设计，题目《面向智能家居的轻量化异常检测算法设计与实现》。数据来自 IoT-23、CSE-CIC-IDS2019 公开数据集与 ESP32 模拟采集。部分文档由 AI 辅助生成。

<p align="center">让安全，安静地发生。</p>

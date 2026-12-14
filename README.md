# HVAC 空调负荷预测工作台（课程开源项目）

> [!CAUTION]
> **重要免责声明（请务必阅读）**
> 本仓库为**学生专业课程作业项目**，仅用于学习与演示「数据清洗 → 机器学习建模 → 软门控集成 → 前后端全栈交互 → AI 对话与本地语音接入」的完整工程流水线。
>
> - 项目内置的教学演示数据集**来源与物理一致性均不可靠**（仅含约 64 天独特信息，存在人工均值填充痕迹、气压高缺失率及跨季节气温错乱）。
> - **系统输出的所有负荷预测数值、误差指标与调度建议均无法用于任何实际工程、建筑运维或商业决策参考**，作者不对因使用本项目数据或预测结果造成的任何后果承担责任。

---

## 项目简介

基于室外气象参数预测建筑 HVAC（暖通空调）总电负荷的全栈 Web 工作台，集成了：

- **四视图工作台**：`模型训练（支持上传 Excel 在线重训与版本管理）`、`负荷预测主界面`、`预测分析（残差特调与门控权重解析）`、`模型说明与指标词典`。
- **开箱即用 + 首次 API 向导弹窗**：仓库已包含轻量基准模型（Random Forest + 4 维气象残差特调模型），首次进入网页会自动弹出 **「配置外部 API」窗口**，填入你自己的 3 项 API 凭据后自动写入本地 `.env` 并立即热重载生效；不填也可点击「暂不配置，先以模拟数据体验」。
- **多厂商 AI 对话助手**：兼容任意 OpenAI Chat Completions 协议提供商（DeepSeek / OpenAI / 通义千问 / 智谱 GLM / Kimi / 硅基流动 / OpenRouter / 本地 Ollama / 自定义），支持 Function Calling 自动调用预测引擎并同步刷新主界面图表。
- **本地离线语音输入**：集成 `faster-whisper`，支持浏览器麦克风录音转写并直接向 AI 助手提问。
- **浅色 / 深色自适应与多语言界面**：内置中文 / English / 日本語 / 한국어 四语切换、查询历史归档与 URL 参数分享。

---

## 快速开始

### 环境要求

- **Python** 3.11 / 3.12（推荐 3.12）
- **Node.js** 18+（使用 `npm`）

### 方式一：Windows 一键安装与启动（推荐）

```powershell
# 1. 首次安装依赖（创建 .venv、安装 Python 与前端依赖）
.\setup.ps1

# 2. 启动系统（自动构建前端并打开 http://localhost:8000）
.\start.bat
```

> 也可以在资源管理器中直接双击 `start.bat`。如需前后端热重载开发模式，运行 `.\start_dev.ps1`（前端 `http://localhost:5173`，后端 `http://localhost:8000`；使用语音麦克风请通过 `http://localhost:5173` 或 `http://localhost:8000` 访问）。

### 方式二：macOS / Linux / 手动启动

```bash
# 1. 准备本地环境变量文件（也可直接启动后在网页弹窗中填写）
cp .env.example .env

# 2. 创建并激活虚拟环境、安装后端依赖
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. 安装并构建前端
cd frontend
npm install
npm run build
cd ..

# 4. 启动后端服务（内置静态页面托管）
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000
```

浏览器打开 **http://localhost:8000**。

---

## 配置你自己的 3 项外部 API

本项目**不包含作者任何个人密钥**，`.env.example` 中已全部留出占位格。你可以直接启动网页，在首次弹出的 **「配置外部 API」** 窗口中填写（随时可点击右上角 **「API 配置」** 重新修改），保存后会自动填入本地 `.env` 占位格并立即生效：

|     序号     | 服务                        | 认证方式                                                                    | 用途                              | 获取方式                                                                                                                               |
| :----------: | :-------------------------- | :-------------------------------------------------------------------------- | :-------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------- |
| **01** | **AI 对话模型**       | API Key + Base URL + Model（兼容任意 OpenAI 协议厂商）                      | 右侧 AI 助手与工具调用联调        | DeepSeek / OpenAI / 通义千问 / 智谱 / Kimi / 硅基流动 / OpenRouter / 本地 Ollama 等                                                    |
| **02** | **和风天气 QWeather** | **JWT / Ed25519**（API Host + KID + Issuer + Subject + Ed25519 私钥） | 城市搜索与逐小时实时气象          | 前往 [console.qweather.com](https://console.qweather.com)，弹窗支持**一键本地生成 Ed25519 密钥对**并复制公钥去控制台创建 JWT 凭据 |
| **03** | **Open-Meteo**        | 免费免 Key（仅需 Base URL）                                                 | 逐小时太阳辐射（GHI / DNI / DHI） | 默认已预填官方免费地址 `https://api.open-meteo.com`，支持自定义代理                                                                  |

> **安全说明**：`.env` 与 `secrets/*.pem` 均已加入 `.gitignore`，你的密钥仅保存在本地硬盘，不会被 Git 追踪或上传。未配置 API 时，系统会自动降级为内置模拟气象与规则式回答，所有页面均可正常体验。

---

## 精简目录结构

```text
.
├─ .env.example           # 环境变量占位模板（无任何真实密钥）
├─ .gitignore             # 已排除密钥、虚拟环境、node_modules、缓存与语音大模型
├─ LICENSE                # MIT 开源协议
├─ README.md              # 项目说明与免责声明
├─ requirements.txt       # Python 后端与建模依赖
├─ setup.ps1              # Windows 一键初始化脚本
├─ start.bat / start.ps1  # Windows 生产模式一键启动
├─ start_dev.ps1          # Windows 前后端分离开发启动
├─ backend/               # FastAPI 后端、预测引擎、配置热重载、多厂商 AI 助手、测试
├─ frontend/              # Vite + React 18 + TypeScript + ECharts + 纯 CSS 前端
├─ data/                  # 课程示例数据与清洗后的特征（不含真实商业数据）
├─ models/                # 轻量开箱即用核心模型（RF + 4 维特调 + v1 版本注册表）
├─ reports/               # 数据清洗与模型对比基础指标表
├─ scripts/               # 数据预处理、模型训练与接口冒烟脚本
└─ secrets/               # 本地存放和风天气 Ed25519 密钥对（.pem 已忽略）
```

---

## 数据与模型重训命令（可选）

如果你想基于 `data/raw/` 从头重跑清洗与训练流水线：

```powershell
.\.venv\Scripts\python.exe scripts\prepare_data.py
.\.venv\Scripts\python.exe scripts\train_base.py --algo all
.\.venv\Scripts\python.exe scripts\train_specialists.py --all
.\.venv\Scripts\python.exe -m pytest backend\tests -q
```

---

## 开源协议与第三方致谢

- 代码采用 [MIT License](LICENSE) 开源。
- 气象与辐射数据接口致谢：[和风天气 QWeather](https://www.qweather.com)、[Open-Meteo](https://open-meteo.com)（非商业用途免费）。

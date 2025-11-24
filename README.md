# 微信公众号管理

基于 Python/FastAPI 开发的微信公众号管理系统，集成消息接收存储、自动回复及主动推送等核心功能，支持容器化部署与云端托管。

## 目录
- [功能特点](#功能特点)
- [环境准备](#环境准备)
- [运行方式](#运行方式)
- [功能使用说明](#功能使用说明)
- [项目结构](#项目结构)
- [部署到腾讯云托管](#部署到腾讯云托管)
- [注意事项](#注意事项)
- [总结](#总结)

## 功能特点
- 消息接收与存储：自动接收微信公众号推送的 XML 消息，并持久化存储至 Excel 文件
- 自动回复：支持文本消息的自定义自动回复配置
- 主动推送：提供 API 接口与前端可视化界面，支持向指定用户主动推送消息
- 消息管理：可视化展示所有历史消息记录（含发送者、时间、内容等维度）
- 容器化部署：适配 Docker 容器化构建，支持腾讯云托管快速部署

## 环境准备

### 前置条件
- Python 3.9 及以上版本
- pip 包管理工具
- Docker（可选，用于容器化部署）
- 微信公众号账号（需提前获取 AppID 与 AppSecret）

### 本地开发环境搭建

#### 克隆项目代码
```bash
# 克隆代码仓库（假设使用 Git 管理）
git clone <repository-url>
cd fastapi_tzy
```

#### 创建并激活虚拟环境
```bash
# 使用 conda 创建虚拟环境
conda create -n venv python=3.9
# 激活虚拟环境
conda activate venv
```

#### 安装项目依赖
```bash
pip install -r requirements.txt
```

#### 配置环境变量
编辑项目根目录下的 `.env` 文件，填入微信公众号的密钥信息：
```ini
WECHAT_APP_ID=你的微信公众号AppID
WECHAT_APP_SECRET=你的微信公众号AppSecret
```

## 运行方式

### 本地开发运行
```bash
uvicorn main:app --reload
```
服务启动后，访问 http://127.0.0.1:8000 即可进入系统。

### 容器化运行
```bash
# 构建 Docker 镜像
docker build -t wechat-mp-system .

# 启动容器（后台运行）
docker run -d -p 8000:8000 --name wechat-mp wechat-mp-system
```

## 功能使用说明

### 消息接收
系统默认监听 `/wechat` 路径，接收微信公众号推送的消息后，自动存储至 `data/messages.xlsx` 文件。

### 自动回复
文本消息的自动回复内容可在 `main.py` 的 `handle_wechat_message` 函数中修改：
```python
content="感谢您的留言！我们会尽快回复您。"  # 可根据需求自定义回复文案
```

### 主动推送消息
1. 访问系统首页 http://localhost:8000
2. 在「主动推送消息」模块填写目标用户 OpenID 与消息内容
3. 点击「发送消息」按钮完成推送

### 查看消息记录
系统首页的「消息记录」模块会展示所有历史消息，包含发送者 OpenID、消息时间、内容类型及具体内容等信息。

## 项目结构
```plaintext
fastapi_tzy/
├── main.py              # 应用入口（FastAPI 主程序）
├── requirements.txt     # 项目依赖清单
├── Dockerfile           # Docker 构建配置
├── .env                 # 环境变量配置文件
├── services/
│   ├── message_service.py  # 消息接收、解析与存储服务
│   └── push_service.py     # 主动推送消息服务（调用微信 API）
├── templates/
│   └── index.html        # 前端管理界面（消息查看/推送）
└── data/
    └── messages.xlsx     # 消息持久化存储文件（Excel 格式）
```

## 部署到腾讯云托管

1. **准备工作**
   - 将代码推送至 GitHub/GitLab 等代码仓库
   - 在腾讯云容器服务控制台创建应用

2. **部署配置**
   - 代码源：选择已推送的代码仓库
   - 构建方式：使用项目内的 Dockerfile 自动构建
   - 端口映射：容器内端口 8000 映射到云服务端口

3. **环境变量配置**
   在腾讯云应用配置面板中添加以下环境变量：
   - WECHAT_APP_ID：微信公众号 AppID
   - WECHAT_APP_SECRET：微信公众号 AppSecret

4. **启动服务**
   完成配置后，腾讯云将自动执行镜像构建与服务启动，部署完成后即可通过公网域名访问。

## 注意事项
- 微信公众号开发需确保服务器具备公网可访问性（需配置域名与 HTTPS，或使用内网穿透工具）
- 主动推送功能需公众号具备「模板消息」或「客服消息」接口权限
- AppID、AppSecret 等敏感信息请勿提交至代码仓库（建议通过环境变量注入）
- Excel 文件存储适用于小规模场景，大规模应用建议替换为 MySQL/PostgreSQL 等数据库

## 总结
- 项目核心功能聚焦微信公众号消息的接收存储、自动回复与主动推送，兼顾本地开发与云端部署；
- 环境配置需重点关注微信密钥的安全管理（环境变量注入），部署时需确保公网可访问性；
- 小规模场景使用 Excel 存储消息，大规模场景建议迁移至数据库以提升性能与可靠性。
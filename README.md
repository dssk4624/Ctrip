# 莆田市文旅数据可视化大屏

## 项目概述

本项目以"莆田市文旅数据可视化"为核心，整合景区客流量、评分、天气及游客评论等多维度数据，通过 Django + ECharts + Pyecharts 构建交互式分析大屏。设计涵盖热力地图、南丁格尔玫瑰图、词云图、甘特图等可视化模块，直观呈现区域旅游资源分布、客流趋势及服务评价，为文旅管理优化与游客行程规划提供数据支撑。

## 可视化展示
<img width="1106" height="690" alt="image" src="https://github.com/user-attachments/assets/9314be7a-6f9c-405b-978e-cded40f28d58" />

- **科技感热力地图**：按季节和区县展示莆田各区域旅游热度分布，支持时间轴自动轮播
- **景点评分数据图**：展示景点评分排名榜单，支持自动轮播切换
- **实时天气数据图**：通过腾讯天气 API 获取莆田实时温度、湿度、风向等信息
- **南丁格尔玫瑰图**：直观展示各区县景点人数占比分布
- **动态评论词云图**：按区县筛选游客评论，提取高频关键词形成词云
- **景区开放时间甘特图**：以堆叠柱状图模拟甘特图效果，展示各景区开放时段
- **景区热度评分动态柱状图**：柱状图与折线图叠加，展示热度排名与评分的双指标变化
- **动态象形评分柱图**：以五角星堆叠数量映射评分高低，按年份和区县对比

## 技术栈

- **Python 3.x**
- **Django** — Web 框架，构建项目后端与页面渲染
- **ECharts** — 前端交互式图表渲染
- **Pyecharts** — Python 图表生成库，输出 HTML 嵌入模板
- **Pandas** — 数据处理与清洗
- **Requests** — 发送 HTTP 请求，获取 API 数据
- **MySQL** — 数据存储
- **HTML / CSS / JavaScript** — 前端界面与交互

## 数据来源

1. **携程旅游网**：爬取莆田地区景点基础信息（名称、地址、评分、热度、开放时间、评论等）
   - 景点列表页：`https://you.ctrip.com/sight/putian317.html`
   - 景点详情页及评论数据

2. **腾讯天气 API**：实时获取莆田天气数据
   - 接口：`https://wis.qq.com/weather/common`
   - 参数：`source=pc&city=莆田&province=福建`

## 数据表说明

| 表名 | 字段 | 说明 |
|------|------|------|
| Scenery（景点信息表） | sid、scenery_name、address、rank、score、views、open_time | 景点基础信息 |
| Evaluate（评论数据表） | e_id、scenery_name、content、send_time、username、score | 用户评论及评分 |
| Userinfo（用户信息表） | 用户账户基础信息 | 登录认证 |

## 可视化模块概览

| 模块 | 图表类型 | 展示内容 |
|------|---------|---------|
| 科技感热力地图 | 地图 + 时间轴 | 莆田各区县季节性旅游热度分布 |
| 景点评分数据图 | 表格 + 轮播 | 景点评分排名榜单 |
| 实时天气数据图 | 折线图 + 仪表盘 + 信息卡片 | 温度趋势、湿度、风向风力 |
| 南丁格尔玫瑰图 | 饼图（玫瑰图） | 各区县景点人数占比 |
| 动态评论词云图 | 词云 + 时间轴 | 各区县游客评论高频关键词 |
| 景区开放时间甘特图 | 堆叠柱状图 | 各景区开放时段及时长 |
| 景区热度评分动态柱状图 | 柱状图 + 折线图 + 时间轴 | 热度排名与评分双指标变化 |
| 动态象形评分柱图 | 象形柱状图 + 时间轴 | 按年份和区县的评分对比 |

## 项目结构

```
├── manage.py                      # Django 命令行入口
├── requirements.txt               # 项目依赖包列表
├── static/                        # 静态文件（CSS/JS/图片）
├── putian/                        # 项目配置目录
│   ├── settings.py                # 全局配置（数据库、中间件等）
│   ├── urls.py                    # 根路由配置
│   └── wsgi.py / asgi.py          # 部署接口
└── mainapp/                       # 核心应用目录
    ├── models.py                  # 数据模型定义
    ├── views.py                   # 视图控制器
    ├── middleware/auth.py         # 登录验证中间件
    ├── utils/
    │   ├── all_map.py             # 8个可视化图表的生成工具
    │   └── md5_util.py            # MD5 加密工具
    ├── migrations/                # 数据库迁移文件
    └── templates/                 # HTML 模板文件
```

## 运行方式

```bash
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

访问 `http://127.0.0.1:8000` 即可查看文旅数据可视化大屏。


# easter-egg-map

> 旅行彩蛋地图：把陌生人藏在景点的课本、杂志、手写信、盲盒等「彩蛋」标在地图上，聚合小红书/抖音的真实记录，形成全球范围的旅行寻宝网络。

> 🎬 **在线预览**：<https://06v9evh0zg.ai-app.pub>（钉钉 AI 应用平台，访问可能需钉钉登录）

## 核心功能

- **交互式世界地图**：基于 Mapbox/Leaflet 的全屏地图，标注彩蛋点位
- **彩蛋详情卡片**：点击标记弹出卡片，展示图片、标题、描述、来源
- **搜索与筛选**：按城市、分类（书籍/杂志/手写信/盲盒/其他）筛选
- **响应式设计**：适配移动端和桌面端
- **预置种子数据**：v3/v4 各 100 条、覆盖国内外 82 城；v5 系列为真实内容增强版
- **自动化数据采集**：按关键词采集小红书/抖音，经清洗、分类、地理编码后输出地图标准 JSON

前端源码暂未开源；本仓包含产品需求文档（`PRD.md`）、地图种子数据（`data/`）与自动化数据采集系统（`scraper/`）。

## 文档导航

| 文档 | 内容 |
|---|---|
| [PRD.md](PRD.md) | 产品需求文档 v1.7：定位、功能、技术方案、盈利模式（§7）、里程碑，附采集与数据源落地附录 |
| [scraper/README.md](scraper/README.md) | 采集系统：脚本一览、快速开始、输出格式与合规提醒 |

## 目录结构

```tree
easter-egg-map/
├── README.md
├── LICENSE                     # MIT
├── PRD.md                      # 产品需求文档（v1.7）
├── data/                       # 地图种子数据
│   ├── seed-eggs.json          # 初版（10 条）
│   ├── seed-eggs-v2.json
│   ├── seed-eggs-v3.json       # 100 条 / 82 城
│   ├── seed-eggs-v4.json       # 100 条 / 82 城
│   ├── seed-eggs-v5.json       # 20 条（彩蛋实录方向）
│   ├── seed-eggs-v5-real.json  # 真实增强版
│   └── fix_json.py             # 历史一次性脚本：修复 v3 JSON 拼接错误
└── scraper/                    # 自动化数据采集系统（脚本一览见 scraper/README.md）
    ├── README.md
    ├── setup_env.sh            # 一键搭环境：venv + Playwright + 克隆 MediaCrawler
    ├── login_helper.py         # 扫码登录助手，Cookie 存 cookies/
    ├── main.py                 # 采集调度入口（canonical，读 config.yaml）
    ├── post_processor.py       # 清洗 / 分类 / 地理编码 → processed_eggs_*.json
    ├── run_crawler.sh          # MediaCrawler 一键启动（自动拉起调试 Chrome）
    ├── config.yaml             # 关键词 / 频率 / 输出 / AI 分类 / 地理编码配置
    ├── xhs_scraper.py          # 早期独立小红书采集器（main.py 未调用）
    ├── douyin_scraper.py       # 早期独立抖音采集器（main.py 未调用）
    ├── config.py               # 早期采集器配置（配套上面两个脚本）
    ├── models.py               # 早期采集器数据模型
    ├── requirements.txt
    ├── mediactawler_src/       # MediaCrawler 源码（setup_env.sh 克隆）
    ├── output/                 # 采集输出（运行时生成）
    └── .venv/                  # 本地虚拟环境（setup_env.sh 生成）
```

## 进展与计划

- [x] 产品需求文档 PRD v1.7（产品方向从景点介绍修正为彩蛋实录）
- [x] 交互式地图 + 彩蛋展示 Web 应用（在线预览见顶部链接）
- [x] 种子数据 v3/v4（各 100 条、82 城）+ v5 真实增强版
- [x] 小红书/抖音自动化采集 + 清洗/分类/地理编码流水线
- [x] 一键环境搭建（setup_env.sh）与 MediaCrawler 启动脚本（run_crawler.sh）
- [ ] 用户发布彩蛋功能、微信登录接入
- [ ] 评论互动、成就徽章、小程序版（Taro/uni-app）
- [ ] 后端服务（Node.js + PostgreSQL + PostGIS，规划中）
- [ ] 商业化：B 端商家后台、彩蛋道具电商、文旅品牌合作

## 快速开始（数据采集）

`scraper/` 按关键词（`config.yaml`）采集小红书/抖音的旅行彩蛋内容（MediaCrawler 引擎，缺失时降级内置 Playwright 采集器），经清洗、分类、地理编码后输出地图标准格式的结构化 JSON。

```bash
cd scraper
bash setup_env.sh                                # 一键搭环境：venv + Playwright Chromium + 克隆 MediaCrawler 源码
source .venv/bin/activate
python login_helper.py --platform xhs            # 首次：扫码登录小红书，Cookie 自动保存
python main.py --platform xhs --max-notes 20     # 采集（--platform all/xhs/dy，关键词取自 config.yaml）
python post_processor.py                         # 清洗 / 分类 / 地理编码 → output/processed_eggs_*.json
```

也可用 MediaCrawler 一键采集（自动拉起带远程调试端口的 Chrome，扫码登录）：

```bash
bash run_crawler.sh xhs "课本接头计划,景点藏课本,人民币打卡"
```

详细用法、输出格式与合规提醒见 [scraper/README.md](scraper/README.md)。

## 技术栈

| 层级 | 技术 |
|------|------|
| 前端框架 | React + TypeScript |
| UI 样式 | Tailwind CSS + shadcn/ui 风格 |
| 地图服务 | Mapbox GL JS / Leaflet |
| 数据采集 | Python + Playwright + [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)（小红书/抖音） |
| 数据处理 | 规则分类 + 可选 AI 分类（DashScope/OpenAI，默认关闭）；高德地理编码（降级 Nominatim） |
| 后端（规划中） | Node.js + PostgreSQL + PostGIS |
| 部署 | 前端部署在钉钉 AI 应用平台（ai-app.pub）；后端 Railway 规划中 |

## 许可与致谢

MIT——见 [`LICENSE`](LICENSE)。数据采集基于 [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)；请遵守各平台条款，仅用于个人研究。
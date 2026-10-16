# 🗺️ 彩蛋地图 Easter Egg Map

> 发现旅途中陌生人留下的温暖与惊喜

基于地理位置的旅行彩蛋 UGC 聚合平台。用户在旅行途中发现或放置的"彩蛋"（如藏在景点的教科书、国家地理杂志、手写信件、盲盒等），通过本平台在地图上标记、记录和分享，形成一个全球范围的"旅行彩蛋寻宝网络"。

## ✨ 在线预览

🔗 [https://06v9evh0zg.ai-app.pub](https://06v9evh0zg.ai-app.pub)（钉钉 AI 应用平台，访问可能需钉钉登录）

## 🎯 核心功能

- **交互式世界地图**：基于 Mapbox/Leaflet 的全屏地图，标注彩蛋点位
- **彩蛋详情卡片**：点击标记弹出精美卡片，展示图片、标题、描述、来源
- **搜索与筛选**：按城市、分类（书籍/杂志/手写信/盲盒/其他）筛选
- **响应式设计**：适配移动端和桌面端
- **预置示例数据**：覆盖成都、大理、西安、厦门、杭州等热门旅游城市

## 🛠️ 技术栈

| 层级 | 技术 |
|------|------|
| 前端框架 | React + TypeScript |
| UI 样式 | Tailwind CSS + shadcn/ui 风格 |
| 地图服务 | Mapbox GL JS / Leaflet |
| 数据采集 | Python + Playwright + [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)（小红书/抖音） |
| 数据处理 | 规则分类 + 可选 AI 分类（DashScope/OpenAI，默认关闭）；高德地理编码（降级 Nominatim） |
| 后端（规划中） | Node.js + PostgreSQL + PostGIS |
| 部署 | 前端部署在钉钉 AI 应用平台（ai-app.pub）；后端 Railway 规划中 |

> 前端源码暂未开源；仓库当前包含产品需求文档（`PRD.md`）、地图种子数据（`data/`）与自动化数据采集系统（`scraper/`）。

## 📁 项目结构

```
easter-egg-map/
├── PRD.md                  # 产品需求文档（v1.7）
├── README.md               # 项目说明
├── data/                   # 地图种子示例数据
│   ├── seed-eggs*.json     # 各版本种子数据（覆盖国内外 80+ 城市）
│   └── fix_json.py         # JSON 修复脚本
└── scraper/                # 自动化数据采集系统（详见 scraper/README.md）
    ├── main.py             # 采集调度入口（--platform all/xhs/dy）
    ├── xhs_scraper.py      # 小红书采集器（Playwright）
    ├── douyin_scraper.py   # 抖音采集器（Playwright）
    ├── post_processor.py   # 数据清洗 / 分类 / 地理编码
    ├── login_helper.py     # Cookie 登录助手（扫码登录）
    ├── config.yaml         # 关键词与采集配置
    ├── setup_env.sh        # 一键环境搭建（venv + Playwright + 克隆 MediaCrawler）
    ├── run_crawler.sh      # 一键启动采集（自动拉起 Chrome 远程调试）
    └── requirements.txt
```

## 🕷️ 数据采集（本地运行）

`scraper/` 按关键词（`config.yaml`）采集小红书/抖音的旅行彩蛋内容（Playwright 自动化，另附 MediaCrawler 一键脚本），经清洗、分类、地理编码后输出地图标准格式的结构化 JSON。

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

## 🚀 开发计划

### Phase 1 — MVP（当前）
- [x] 产品需求文档（PRD）
- [x] 交互式地图 + 彩蛋展示 Web 应用
- [ ] 用户发布彩蛋功能
- [ ] 微信登录接入

### Phase 2 — 社区化
- [ ] 评论与互动系统
- [ ] 成就系统与徽章
- [ ] 小程序版本（Taro/uni-app）

### Phase 3 — 商业化
- [ ] B端商家后台
- [ ] 彩蛋道具电商
- [ ] 文旅品牌合作接口

## 💰 盈利模式

| 模式 | 说明 |
|------|------|
| 文旅品牌合作 | 景区/文旅局付费放置官方彩蛋活动 |
| 商家入驻 | 咖啡馆、书店、民宿作为彩蛋点付费标注 |
| 彩蛋道具电商 | 售卖定制彩蛋道具（迷你书、明信片、盲盒） |
| 会员订阅 | 隐藏彩蛋、独家路线推荐 |
| 数据服务 | 游客兴趣热力图、互动数据报告 |

## 📄 License

MIT

---

Made with ❤️ for travelers who believe in serendipity.

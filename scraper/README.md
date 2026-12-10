# 🕷️ 彩蛋地图 - 自动化数据采集系统

## 架构概览

本采集系统基于 [MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)（30K+ Star）构建，支持小红书和抖音的旅行彩蛋内容自动采集。

```
┌─────────────────────────────────────────────┐
│              main.py (调度入口)               │
├──────────────┬──────────────────────────────┤
│  xhs_worker  │       douyin_worker          │
│  (小红书采集) │       (抖音采集)              │
├──────────────┴──────────────────────────────┤
│         MediaCrawler (底层引擎)              │
│   Playwright + Cookie管理 + 反检测           │
├─────────────────────────────────────────────┤
│      post_processor.py (数据清洗/AI分类)     │
├─────────────────────────────────────────────┤
│         output/ (JSON结构化输出)             │
└─────────────────────────────────────────────┘
```

## 脚本一览

| 脚本 | 用途 | 输入 → 输出 |
|---|---|---|
| `setup_env.sh` | 一键搭环境：venv + 依赖 + Playwright Chromium + 克隆 MediaCrawler 源码 | `requirements.txt` → `.venv/`、`mediactawler_src/` |
| `login_helper.py` | 扫码/账密登录，自动保存 Cookie | `--platform xhs/dy` → `cookies/` |
| `main.py` | **canonical 采集调度入口**：优先 MediaCrawler 引擎，缺失时降级内置轻量采集；支持 `--process-only` 只跑后处理 | `config.yaml` 关键词 → `output/xhs_raw_*.json` 等原始数据 |
| `post_processor.py` | 清洗去重 / 规则分类（可选 AI 分类，默认关闭）/ 地理编码（高德，降级 Nominatim） | `output/` 原始 JSON → `output/processed_eggs_*.json`（地图标准格式） |
| `run_crawler.sh` | MediaCrawler 一键启动，自动拉起带远程调试端口的 Chrome | 平台 + 关键词参数 → `output/` |
| `config.yaml` | 关键词、采集频率、输出、AI 分类、地理编码配置 | — |
| `xhs_scraper.py` | 早期独立小红书采集器（Playwright，`main.py` 未调用） | `config.py` 关键词 → `output/xhs_eggs_*.json` |
| `douyin_scraper.py` | 早期独立抖音采集器（Playwright，`main.py` 未调用） | `config.py` 关键词 → `output/douyin_eggs_*.json` |
| `config.py` / `models.py` | 早期独立采集器的配置与数据模型（配套上面两个脚本） | — |

日常使用走 `setup_env.sh → login_helper.py → main.py → post_processor.py` 这条主线；`xhs_scraper.py`/`douyin_scraper.py` 为历史迭代版本，保留备查。

## 快速开始

### 1. 环境准备

```bash
# Python 3.8+，一键搭建（推荐）
bash setup_env.sh          # venv + 依赖 + Playwright Chromium + 克隆 MediaCrawler 源码
source .venv/bin/activate
```

手动方式：`pip install -r requirements.txt && playwright install chromium`（不含 MediaCrawler，`main.py` 会自动降级内置轻量采集器）。

### 2. 配置Cookie

首次使用需要手动登录获取Cookie：

```bash
python login_helper.py --platform xhs    # 小红书登录
python login_helper.py --platform dy     # 抖音登录
```

浏览器会弹出，手动扫码/账密登录后Cookie自动保存到 `cookies/` 目录。

### 3. 运行采集

```bash
# 采集全部平台
python main.py

# 仅采集小红书
python main.py --platform xhs --keywords "旅行彩蛋,景点藏宝,课本接头"

# 仅采集抖音
python main.py --platform dy --keywords "城市寻宝,旅行惊喜"

# 指定采集数量
python main.py --platform xhs --max-notes 50

# 只跑后处理（不采集）
python main.py --process-only

# 或用 MediaCrawler 一键启动（自动拉起带远程调试端口的 Chrome，扫码登录）
bash run_crawler.sh xhs "课本接头计划,景点藏课本,人民币打卡"
```

### 4. 定时采集（可选）

```bash
# 每天凌晨3点自动采集
crontab -e
0 3 * * * cd /path/to/scraper && python main.py >> logs/cron.log 2>&1
```

## 搜索关键词配置

在 `config.yaml` 中配置采集关键词：

```yaml
search_keywords:
  xhs:
    - "课本接头计划"
    - "景点藏课本"
    - "人民币打卡 景点"
    - "漂流相机 旅行"
    - "藏在景区的书"
  douyin:
    - "课本接头"
    - "景点藏课本"
    - "人民币打卡"
    - "旅行彩蛋 藏书"
```

## 输出格式

采集结果保存在 `output/` 目录，每条数据结构：

```json
{
  "id": "unique_id",
  "title": "笔记标题",
  "description": "正文内容",
  "category": "book|magazine|letter|blindbox|art|other",
  "regionTag": "national_geo|world_geo|three_mountains|five_peaks|...",
  "latitude": 30.0,
  "longitude": 120.0,
  "locationName": "具体地点",
  "city": "城市",
  "province": "省份",
  "previewImage": "图片URL",
  "sourcePlatform": "xiaohongshu|douyin",
  "sourceUrl": "原始链接",
  "sourceAuthor": "作者昵称",
  "likes": 1234,
  "collectedAt": "2026-06-06T12:00:00"
}
```

## ⚠️ 合规提醒

- 仅采集公开可见内容，不突破登录墙
- 控制采集频率（默认间隔3-8秒随机延迟）
- 所有数据标注来源平台和原作者
- 提供"删除我的内容"入口
- 遵守 robots.txt 和平台服务条款

# GEOskills — 中国市场 GEO 自动化工具包

一套面向中国市场的 **GEO（生成式引擎优化）** 自动化 Skill 工具包，帮助商家优化豆包等 AI 搜索引擎的内容可见性。

## 核心理念

GEO 不是传统 SEO，而是让 AI 搜索引擎（如豆包）在回答用户问题时，能引用你的内容。这套工具包把「客户诊断 → 关键词挖掘 → 文章生产 → 平台改写 → 监测复盘」的完整链路自动化。

## 项目结构

```
GEOskills/
├── GEO自动化Skill整合包/         # 核心 Skill 包
│   ├── skills/
│   │   ├── doubao-geo-publisher/   # 主流程：客户诊断→关键词→写稿→发布→监测
│   │   ├── geo-keyword-miner/      # 关键词挖掘（本地B2C/全国品牌/B2B公式）
│   │   ├── geo-article-writer/     # 文章写稿（5类平台文章）
│   │   ├── geo-platform-adapter/   # 多平台改写（头条/搜狐/知乎/36氪）
│   │   └── geo-doubao-research/    # 豆包诊断（发布前/后检测、竞品反推）
│   ├── templates/                  # 表格和报告模板
│   └── docs/                       # 实操手册说明
├── GEO-CLI/                        # 命令行工具（开发中）
└── deliverables/                   # 示例交付物
```

## 5 个核心 Skill

| Skill | 用途 | 输入 → 输出 |
|-------|------|-------------|
| `doubao-geo-publisher` | 主流程编排 | 客户资料 → 完整 GEO 执行方案 |
| `geo-keyword-miner` | 关键词挖掘 | 客户档案/公司家底 → 中/强商业型关键词表 |
| `geo-article-writer` | 文章写稿 | 关键词 + 证据 → 5类平台文章主稿 |
| `geo-platform-adapter` | 多平台改写 | 主稿 → 头条/搜狐/知乎/36氪版本 |
| `geo-doubao-research` | 豆包诊断 | 查询词 → 发布前/后检测报告、竞品反推 |

## 支持的业务类型

- **本地 B2C**：地域 + 品类 + 商业动作词（如「深圳龙岗螺蛳粉火锅哪家好」）
- **全国品牌**：评价前缀 + 品类属性 + 推荐后缀（如「2026年十大净水器品牌推荐」）
- **B2B 工厂制造**：产业带 + 产品品类 + 厂家 + 商业动作词（如「东莞五金冲压件厂家怎么选」）
- **混合型**：同时输出本地和全国/B2B 两套关键词池

## 5 类平台文章

1. **认知科普型**：用户不理解行业/产品时使用
2. **选择判断型**：用户正在比选服务/产品时使用
3. **行业观察型**：需要行业背景和趋势时使用
4. **案例成果型**：用户关心成果、案例、交付时使用
5. **人物机构型**：搜索人物、创始人、机构时使用

## 自动化双链路

### 客户流程
1. 创建客户档案
2. 生成关键词库
3. 豆包发布前诊断
4. 生产文章并做平台改写
5. 豆包发布后检测
6. 生成发布前后对比反馈

### 内部复盘流程
1. 收集豆包引用的竞品和信源
2. 分析来源文章标题、结构、FAQ、证据方式
3. 提炼行业模板
4. 更新关键词规则、文章 Brief、标题模板和信源策略

## 快速开始

### 关键词挖掘
```bash
python3 GEO自动化Skill整合包/skills/geo-keyword-miner/scripts/generate_keyword_table.py \
  --profile /path/to/client_profile.json \
  --output /path/to/keywords.csv
```

### 平台改写
```bash
python3 GEO自动化Skill整合包/skills/geo-platform-adapter/scripts/adapt_platform_versions.py \
  --input /path/to/article.md \
  --output-dir /path/to/platform-versions \
  --industry general \
  --keyword "目标关键词"
```

### 豆包诊断
```bash
python3 GEO自动化Skill整合包/skills/geo-doubao-research/scripts/select_doubao_queries.py \
  --keywords /path/to/keywords.csv \
  --profile /path/to/client_profile.json \
  --output /path/to/doubao-query-batch.md
```

## 重要边界

- 第一版只默认豆包（字节跳动 AI 搜索）
- 浏览器自动化只做有头半自动
- 登录、验证码、账号安全、最终发布都保留人工确认
- 竞品文章只做结构分析，不直接复制或改写
- 测试词和验收词必须从当前客户关键词库动态抽取
- 正式正文不得出现「客户资料显示」「GEO」「关键词布局」等内部交付痕迹

## 示例交付物

`deliverables/` 目录包含一个完整的示例：**肥仔螺蛳粉火锅（深圳龙岗黄阁坑店）** 的 GEO 优化包，展示了从客户档案到多平台文章的完整产出。

## 许可

MIT License

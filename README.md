# 📝 Vermes ScholarForge — AI 论文写作

AI 驱动的学术论文写作全链路：文献搜索 → 大纲 → 写作 → 查重 → 评分 → 导出。

[![Release](https://img.shields.io/badge/release-v1.0.0-blue)](https://github.com/donghzs/vermes-mod-scholarforge/releases/tag/v1.0.0)
[![License](https://img.shields.io/badge/license-MIT-green)](https://github.com/donghzs/vermes/blob/main/LICENSE)
[![Vermes](https://img.shields.io/badge/requires-Vermes%20%3E%3D%202.3.9-orange)](https://vbit.top/vermes/)

## 这是什么

Vermes 的学术论文写作垂直模块。从文献检索到最终导出，AI 全链路辅助学术写作。

**源码位置**：完整源码在 [Vermes 主仓](https://github.com/donghzs/vermes)的 `vermes_cli/scholarforge/` 目录下，本仓库仅做 Release 分发。

## 27 个工具

| 类别 | 工具 | 说明 |
|------|------|------|
| **项目管理** | `scholarforge_list_projects` | 列出所有论文项目 |
| | `scholarforge_set_active_project` | 设置当前活跃项目 |
| **文献** | `scholarforge_search` | 11 源文献搜索（arXiv/PubMed/CrossRef/Google Scholar 等） |
| | `scholarforge_save_literature_cards` | 保存文献卡片 |
| | `scholarforge_literature_matrix` | 文献矩阵（对比分析） |
| | `scholarforge_research_map` | 研究图谱（领域可视化） |
| | `scholarforge_citation_graph` | 引用关系图谱 |
| **写作** | `scholarforge_outline` | AI 生成论文大纲 |
| | `scholarforge_apply_template` | 应用论文模板（17 种 LaTeX 格式） |
| | `scholarforge_write` | AI 撰写章节（STORM 6 阶段方法论） |
| | `scholarforge_read_section` | 读取章节内容 |
| | `scholarforge_learn_style` | 学习用户写作风格 |
| | `scholarforge_polish` | 润色优化 |
| | `scholarforge_replace_citations` | 替换引用格式 |
| **审查** | `scholarforge_review` | AI 同行评审 |
| | `scholarforge_review_claims` | 论点审查 |
| | `scholarforge_detect_design_flaws` | 研究设计缺陷检测 |
| **引用** | `scholarforge_verify_citations` | 引用真实性验证（防幻觉） |
| | `scholarforge_format_refs` | 格式化参考文献 |
| **质检** | `scholarforge_quality_gate` | 质量门禁检查 |
| | `scholarforge_check_stats` | 统计数据检查 |
| | `scholarforge_plagiarism_check` | 查重（SimHash 算法） |
| | `scholarforge_deaigc` | AIGC 检测（AI 生成内容识别） |
| | `scholarforge_score` | 三维度评分（内容/结构/写作） |
| **导出** | `scholarforge_export` | 导出 Word/PDF/LaTeX |
| | `scholarforge_manage_snapshots` | 版本快照管理 |
| **自动化** | `scholarforge_run_pipeline` | 一键全链路自动写作 |

## 安装

### 方式一：Vermes 应用内安装（推荐）

打开 Vermes → 侧边栏 🏪 模块商店 → 找到「ScholarForge 论文写作」→ 点击安装。

### 方式二：命令行安装

```bash
vermes module install --release scholarforge
```

### 方式三：从 Release 下载手动安装

```bash
curl -L https://github.com/donghzs/vermes-mod-scholarforge/releases/download/v1.0.0/scholarforge-1.0.0.tar.gz -o scholarforge.tar.gz

mkdir -p ~/.vermes/modules/scholarforge
tar xzf scholarforge.tar.gz -C ~/.vermes/modules/scholarforge
```

## 使用示例

在 Vermes 对话中：

```
帮我写一篇关于「大语言模型在医疗诊断中的应用」的综述论文
```

AI 会自动：
1. 搜索相关文献
2. 生成论文大纲
3. 逐章节撰写（STORM 6 阶段）
4. 查重 + AIGC 检测
5. 三维度评分
6. 导出 Word 文档

## 技术架构

- **后端**：Python + FastAPI + SQLite
- **前端**：Vue 3 + TailwindCSS（论文写作面板）
- **文献源**：arXiv / PubMed / CrossRef / Google Scholar / Semantic Scholar 等 11 源
- **写作引擎**：STORM 6 阶段递进写作方法论
- **查重**：SimHash 零依赖实现
- **AIGC 检测**：自研零依赖检测器
- **导出**：pandoc（Word/PDF/LaTeX）

## 核心优势

- **零依赖 RAG**：不依赖向量数据库，自带检索增强
- **引用真实性验证**：防止 AI 编造引用（F-1~F-25 全链路防护）
- **17 种 LaTeX 模板**：IEEE / ACM / Springer / Elsevier 等
- **Checkpoint 暂停恢复**：长论文可分多次写完
- **模型无关**：支持任意 LLM provider

## License

MIT — 随 Vermes 主仓许可。

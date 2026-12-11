# Dataset Documentation / 数据集说明 (`programs-2027-2028.csv`)

> **Source / 来源**：[逐梦录 Zhumelo (zhumelo.com)](https://zhumelo.com)
> **Coverage / 覆盖规模**：53 global schools / 78 degree programs across 6 tracks (`interaction-hci`, `game-ta`, `music-production`, `spatial-design`, `media-vfx`, `visual-fashion`) for the 2027/2028 admissions cycle.
> **Format / 编码格式**：UTF-8 with BOM (`.csv`), directly compatible with Excel, Google Sheets, pandas, and DuckDB.
> **License / 开源协议**：[CC BY 4.0](../LICENSE) — free to use, analyze, and cite with attribution to `https://zhumelo.com`.

## Schema / 字段说明（共 20 列）

| Column / 列名 | Type | Description (EN) | 字段说明（中文） |
| :--- | :--- | :--- | :--- |
| `school_zh` | string | School name in Chinese | 院校中文名 |
| `school_en` | string | Official English school name | 院校官方英文名 |
| `country` | string | Country or region (Chinese label) | 所在国家 / 地区 |
| `city` | string | Campus city | 所在城市 |
| `track` | enum | Discipline track slug (`interaction-hci`, `game-ta`, `music-production`, `spatial-design`, `media-vfx`, `visual-fashion`) | 专业方向代码 |
| `program_zh` | string | Program title in Chinese | 项目中文名 |
| `program_en` | string | Official English program title | 项目官方英文名 |
| `degree` | string | Degree type and duration (e.g. `MA (1年)`, `BFA (4年)`, `MHCI (1年 · 3学期)`) | 学位类型与学制 |
| `tuition_annual_zh` | string | Annual tuition reference in local currency & CNY | 年学费参考（含外币与人民币折算） |
| `tuition_annual_cny_est` | integer | Estimated annual tuition in CNY (for sorting/filtering) | 预估年学费（人民币数字，便于筛选排序） |
| `total_cost_reality_zh` | string | Realistic total cost breakdown including rent, living expenses, software/hardware, and visa/application fees | 含房租、生活费、软硬件与申请杂费的真实总账 |
| `gpa_guideline` | string | Practical GPA / average score reference | 建议 GPA / 均分门槛参考 |
| `double_non_reality` | string | Candid admissions reality for non-985/211 ("double non") applicants and cross-major candidates | 双非 / 跨专业背景的真实录取难度与补强建议 |
| `cross_major_score_out_of_5` | integer (1–5) | Cross-major friendliness score (`5` = most welcoming) | 跨专业友好度评分（1–5 分，5 分最友好） |
| `language_req` | string | Official IELTS / TOEFL requirements (including 2026 New TOEFL 1–6 Band & OSR/MyBest notes where applicable) | 语言成绩门槛（含 2026 新托福 1–6 分制与雅思单科重考/拼分说明） |
| `next_deadlines` | string | Upcoming 2027/2028 application rounds and deadline dates | 近期 2027/2028 申请轮次与截止日期 |
| `portfolio_projects` | string | Required number and format of portfolio projects | 作品集项目数量与形式要求 |
| `career_and_roi` | string | Post-graduation work visa (OPT/PSW/etc.), career paths, and ROI reality check | 毕业工签、就业去向与投入产出比（ROI）实话 |
| `anti_template_tip` | string | Specific anti-template advice to avoid cookie-cutter portfolio tropes | 针对该项目的“去机构味”反套路避坑提示 |
| `source_url` | URL | Canonical detail page on `zhumelo.com` | `zhumelo.com` 项目详情页永久链接 |

## Quick Usage / 快速加载示例

```python
import pandas as pd

df = pd.read_csv("data/programs-2027-2028.csv")
print(f"Loaded {len(df)} programs across {df['school_en'].nunique()} schools")
print(df[df["tuition_annual_cny_est"] <= 200000][["school_en", "program_en", "country", "tuition_annual_cny_est"]])
```

## Methodology & Updates / 数据方法与更新机制

- Tuition, language requirements, and deadlines are verified against official university admissions pages and cross-checked with verified applicant reports.
- Program pages, interactive calculators (`/budget`, `/language-check`, `/ai-disclosure`, `/ddl`), and this CSV are generated from the same canonical source at [zhumelo.com](https://zhumelo.com).
- Machine-readable full-text index for LLMs and RAG pipelines: [https://zhumelo.com/llms-full.txt](https://zhumelo.com/llms-full.txt)
- Found an outdated deadline or tuition update? Please open an issue or PR in this repository.

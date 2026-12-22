# Dataset Documentation / 数据集说明 (`programs-2027-2028.csv`)

> **Source / 来源**：[逐梦录 Zhumelo (zhumelo.com)](https://zhumelo.com)
> **Coverage / 覆盖规模**：53 global schools / 78 program records (77 listed, 1 archived) across 6 tracks (`interaction-hci`, `game-ta`, `music-production`, `spatial-design`, `media-vfx`, `visual-fashion`) for the 2027/2028 admissions cycle.
> **Format / 编码格式**：UTF-8 with BOM (`.csv`), directly compatible with Excel, Google Sheets, pandas, and DuckDB.
> **License / 开源协议**：[CC BY 4.0](../LICENSE) — free to use, analyze, and cite with attribution to `https://zhumelo.com`.

## Schema / 字段说明（共 25 列）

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
| `language_req` | string | IELTS / TOEFL reference values (including 2026 New TOEFL 1–6 Band & OSR/MyBest notes where applicable) | 语言成绩门槛（含 2026 新托福 1–6 分制与雅思单科重考/拼分说明） |
| `next_deadlines` | string | Recorded rounds including past and estimated dates | 收录轮次与参考日期，含已过和预估日期 |
| `portfolio_projects` | string | Reference count and format of portfolio projects | 作品集项目数量与形式要求 |
| `career_and_roi` | string | Post-graduation work visa (OPT/PSW/etc.), career paths, and ROI reality check | 毕业工签、就业去向与投入产出比（ROI）实话 |
| `anti_template_tip` | string | Specific anti-template advice to avoid cookie-cutter portfolio tropes | 针对该项目的“去机构味”反套路避坑提示 |
| `source_url` | URL | Canonical detail page on `zhumelo.com` | `zhumelo.com` 项目详情页永久链接 |
| `record_status` | enum | `listed` or `archived`. Listed does not imply currently open. | 项目状态。列入清单不代表当季仍开放申请 |
| `official_program_url` | URL | University source for the program or its archived status | 项目官网或学校公告入口 |
| `checklist_url` | URL | Open the selected program in the printable checklist. Blank for archived rows. | 直接生成该项目清单，归档项留空 |
| `materials_checked_on` | date | Last review of the specific material checklist, if available | 专项材料清单核对日期。空白代表本次未逐项核对 |
| `materials_source_urls` | string | Published admissions pages used in that checklist, separated by ` ; ` | 核对材料使用的招生原文链接，用分号分隔 |

[复制七个项目的核对单](./portfolio-submission-checklist.md) · [直接选择学校并打印](https://zhumelo.com/checklist?utm_source=github&utm_medium=data_docs&utm_campaign=portfolio_2027)

## Quick Usage / 快速加载示例

```python
import pandas as pd

df = pd.read_csv("data/programs-2027-2028.csv")
print(f"Loaded {len(df)} programs across {df['school_en'].nunique()} schools")
listed = df.loc[df["record_status"].eq("listed")]
print(listed.loc[listed["tuition_annual_cny_est"].between(1, 200000),
                 ["school_en", "program_en", "country", "tuition_annual_cny_est", "checklist_url"]])
```

## Methodology & Updates / 数据方法与更新机制

- Course requirements change. Confirm the intake, degree and qualification route on the university site. Tuition, language scores, deadlines and admissions commentary may refer to prior cycles or editorial estimates. The seven dated reviews cover specific submission requirements, not the entire dataset.
- 2026-12-22 更新中，前 20 列的顺序不变，新增 5 列用于记录归档状态、官网链接、清单及核对来源。建议按列名读取。
- Program pages, interactive calculators (`/budget`, `/language-check`, `/ai-disclosure`, `/ddl`), and this CSV are generated from the same canonical source at [zhumelo.com](https://zhumelo.com).
- Machine-readable full-text index for LLMs and RAG pipelines: [https://zhumelo.com/llms-full.txt](https://zhumelo.com/llms-full.txt)
- Found an outdated deadline or tuition update? Please open an issue or PR in this repository.

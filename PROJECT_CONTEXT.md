# Gaokao Coach 2027 — 项目上下文交接

> **目的**：任何新会话/新窗口打开此文件即可接续开发，无需重新探索代码库。
> **更新日期**：2026-12-01
> **当前版本**：MVP 已交付 + Week 01 训练包 v4 + 学情报告 V4（含高三三模更正数据）

---

## 1. 项目一句话

面向**广东 2027 届新高考考生**（物化生、最新三模赋分总分 363.5 / 原始总分 312.5、目标 480 / 挑战 550）的 AI 辅导 Web 应用。
核心闭环：考试/检测录入 → 失分诊断 → D1/D3/D7 复测 → 掌握度更新 → 进步评分 → 成绩预测校准。

---

## 2. 学生画像（数据基线）

### 已记录的正式考试（按时间顺序；缺失日期不推测）
| 考试 | 总分 | 性质 | 用途 |
|---|---:|---|---|
| 高二下期中 | 403.81 | 赋分总分 / 749.96；具体日期未知 | 历史档案；此前曾误标为三模，现已更正；暂不参与预测 |
| 高二下期末 | 358.77 | 基线总分 | **进步评分唯一基线锚点**（2026-06-30） |
| 高三一模 | 363 | 总分口径待复核 | 保留原记录；需核对各科原始分/赋分后再确认可比性 |
| 高三二模 | 353.76 | 赋分总分 | 历史考试；2026-11-03 |
| 高三三模 | 363.5（赋分）/ 312.5（原始） | 成绩单双口径；具体日期未知 | 当前最新考试；暂不自动纳入预测，待评分口径核验 |

另有约 324 分早期成绩，仅存档，不参与进步评分或预测。正式考试记录当前为 5 次，不包含该 324 分历史存档。

### 三模六科成绩（最新成绩单）
| 学科 | 原始分 | 赋分 | 班级排名 | 学校排名 |
|---|---:|---:|---:|---:|
| 语文 | 91 / 150 | 未显示 | 18 | 564 |
| 数学 | 48 / 150 | 未显示 | 23 | 588 |
| 英语 | 76.5 / 120（笔试卷面） | 听说另计，成绩单未单列 | 24 | 533 |
| 物理 | 27 / 100 | 未显示 | 27 | 616 |
| 化学 | 31 / 100 | 60 | 19 | 564 |
| 生物 | 39 / 100 | 截图未显示 | 未显示 | 未显示 |

三模总分排名：班级 28/45，学校 638。生物赋分 61 仅可由总赋分余额反算，**不是截图确认的官方分项**，不得作为已验证成绩录入。

### 更早的高二下期中（此前误标为三模的 403.81）
| 学科 | 成绩 | 班排 | 校排 |
|---|---:|---:|---:|
| 语文 | 94 | 26 | 773 |
| 数学 | 70 | 15 | 544 |
| 英语 | 73.81 | 36 | 795 |
| 物理 | 42 | 19 | 429 |
| 化学（赋分） | 65 | 10 | 471 |
| 生物（赋分） | 59 | 17 | 412 |

总分赋分 403.81/749.96，班级 18/45，学校 778。考试日期未提供；跨阶段评分口径尚未复核，因此仅作历史档案。

### 旧模型考试输入与可比性约束
- 原进步基线仍为高二下期末 358.77。
- 旧预测快照曾使用 358.77、 一模 363、二模 353.76 三条记录；**V4 暂不将新增三模及高二下期中纳入模型重算**。
- 一模总分和个别学科存在原始分/赋分口径需复核的问题；二模为赋分总分；三模同时提供原始总分与赋分总分。不得为凑样本数强行判定可比。
- 英语三模 76.5 为 120 分制笔试卷面分；听说口语部分另计。英语原卷 8 页已收到，红笔为批改正确答案、黑笔为学生原始作答；两篇作文答题纸待补。
- 403.81 是高二下期中，不是三模。此前报告 V2/V3 的相关标签已由 V4 更正。

### 学习条件
- 深圳 / 寄宿 / 工作日无自主电子设备时间 / 周末 4–6h 课外辅导 / 寒假预计 2–3h/天（以学校实际为准）
- 工作日**不设计任何依赖手机/电脑**的任务
- 周末才是 ChatGPT/MVP 使用窗口

## 3. 8 条不可违反的边界

1. **历史 4 份原型文件不找回、不导入**（已废弃）
2. **考试录入强制标注「原始分/等级赋分/是否可比」**，禁止混加
3. **仅 358.77 作进步评分基线**，324 仅存档
4. **古诗文默认预置教育部 60 篇**，待学生回校取学校实际清单后覆盖
5. **单一学生**，schema 不加 `studentId`
6. **直接用 Web MVP**，"明天第一个动作"作为应用内待办
7. **每次可比考试录入即触发预测重算**，不可比考试仅存档
8. **评分权重锁死 20/30/50 与子权重**，结构可调、权重不可调

---

## 4. 技术栈与项目结构

### 技术栈
- **Next.js 14.2.18**（App Router）+ TypeScript 5.6 + Tailwind CSS 3.4
- **Dexie.js 4.0.10**（IndexedDB 封装）—— 浏览器本地存储，无云依赖
- **dexie-react-hooks 1.1.7** —— `useLiveQuery` 响应式查询
- **Vercel CLI 54.x** 部署（仓库 `viyaisfresh/Gaokao`）

### 项目结构
```
gaokao-coach-2027/
├── app/                          # 页面（App Router）
│   ├── layout.tsx · page.tsx     # Dashboard
│   ├── exams/ · wrong-items/ · review/
│   ├── vocab/ · classical/ · forecast/
│   ├── rewards/ · settings/
│   └── globals.css
├── components/
│   ├── ExamForm.tsx · WrongItemForm.tsx · VocabTestForm.tsx
│   ├── ClassicalTestForm.tsx · ReviewQueueList.tsx · DailyActionCard.tsx
│   ├── DbProvider.tsx            # 客户端 Dexie 初始化
│   └── ui/Card.tsx
├── lib/
│   ├── db.ts                     # Dexie schema + genId
│   ├── scoring.ts                # 评分纯函数（20/30/50）
│   ├── review-scheduler.ts       # D1/D3/D7 真实日期计算
│   ├── forecast.ts               # 先验 + 经验贝叶斯更新
│   └── constants.ts              # BASELINE_SCORE=358.77 / GAOKAO_DATE=2027-06-07
├── config/scoring.json           # 权重锁定（前端只读）
├── data/
│   ├── exam-results.json         # 仓库源 · 学生大考成绩（最新：二模 353.76）
│   └── classical-list.json       # 教育部 60 篇
├── types/schema.ts               # 全部 TypeScript 类型
├── docs/
│   ├── study-plan.md             # 学习计划表（秋季后半程）
│   ├── week-01/                  # 训练包 v4（data.json + day-01..05-student.html + answers.html）
│   ├── gaokao-coach-2027-report-v3.html  # 历史报告 v3（归档）
│   └── gaokao-coach-2027-report-v4.html  # 当前学情报告 v4（最新考试更正）
├── prototypes/                   # 废弃原型存档
├── reports/                      # 旧报告存档
└── AGENT_HANDOFF_PROMPT.md       # 原始 handoff（项目起点）
```

---

## 5. 数据模型（Dexie tables）

完整定义见 `types/schema.ts`。核心表：

| 表 | 主键 | 用途 |
|---|---|---|
| `exams` | id | 考试记录（含 isBaseline / isArchived / comparability） |
| `wrongItems` | id | 错题（含 reviewResults 多次复测、transferredToNewQuestion） |
| `reviewTasks` | id | D1/D3/D7 复测任务（按 scheduledDate 排序） |
| `vocabTests` | id | 词汇检测（results[] 含 N/F/S/M/C 分类） |
| `classicalRecords` | id | 古诗文默写/翻译记录（含 schoolListVerified） |
| `forecasts` | id | 预测快照（每次重算追加一条，可回看历史） |
| `rewards` | id | 激励台账（执行/学习效果/进步三段分数） |
| `dailyActions` | id | "明天第一个动作"待办 |

### Exam schema 关键字段
```ts
interface Exam {
  id: string;
  date: string;                  // YYYY-MM-DD
  examType: string;              // "二模" / "阶段性模考" 等
  isBaseline: boolean;           // 仅 358.77 那次为 true
  isArchived: boolean;           // 324 那次为 true
  totalScore: number;
  totalScoreType: 'raw' | 'ranked';
  subjectScores: {
    subject: Subject;
    rawScore: number;
    rankedScore?: number;        // 物化生赋分才填
    scoreType: 'raw' | 'ranked';
    comparability: 'comparable' | 'incomparable';
  }[];
  notes?: string;
}
```

---

## 6. 核心算法

### 评分引擎（`lib/scoring.ts` + `config/scoring.json`）
```
总分 = 执行(20) + 学习效果(30) + 进步(50)

学习效果 = 复测(40%) + 费曼(20%) + 迁移(40%)
  · 首次通过 = 100%
  · 提示后通过 = 60%
  · 关键步骤后通过 = 30%
  · 两次失败 = 0%
  · 延迟复测通过补回 50%

进步 = 考试进步(60%) + 知识掌握度(40%)
  · 考试进步 = (latest - 358.77) / 358.77，不封顶不设底
  · 知识掌握度 = 已掌握知识点 / 总知识点
```
权重锁死在 `config/scoring.json`，UI 只读不可改。

### 复测调度（`lib/review-scheduler.ts`）
```ts
scheduleReview(firstErrorDate) → { d1, d3, d7 }  // 真实日期，不是"连续答对 N 次"
```
每次 WrongItem 创建即生成 3 个 ReviewTask。复测失败则重新排期（如 D1 失败 → D1+1）。

### 预测校准（`lib/forecast.ts`）
```ts
recomputeForecast(comparableExams, prior) → ScoreForecast
```
- `sampleSize === 0` → 返回先验，V0.1
- `sampleSize === 1` → 维持先验，标注 sampleSize=1
- `sampleSize >= 2`：
  - `priorWeight = max(0.2, 1 - sampleSize * 0.15)`（2 次=0.7，3 次=0.55，4 次=0.4，5+ 次=0.2）
  - `changePct = (latest.totalScore - 358.77) / 358.77`
  - `projectedMean = 358.77 * (1 + changePct)`
  - `projectedStd = 30 + max(0, 10 - sampleSize * 2)`
  - 各区间按正态密度计算 evidence，与先验加权融合
- `version = V0.${1 + floor(sampleSize / 2)}`（2 次=V0.2，3-4 次=V0.3，5-6 次=V0.4）
- `confidenceLevel`: <3=low, 3-4=medium, ≥5=high
- `shouldTriggerRecompute(exam)` = `!isArchived && any subjectScore.comparability === 'comparable'`

### 当前预测状态（V0.2，2 次可比考试）
| 区间 | V0.1 先验 | V0.2 校准 |
|---|---|---|
| 400 以下 | 12% | 13% |
| 400–449 | 30% | 31% |
| 450–479 | 28% | 27% |
| 480–499 | 16% | 15% |
| 500–519 | 8% | 8% |
| 520–549 | 4% | 4% |
| 550+ | 2% | 2% |

---

## 7. 关键文件清单（高频访问）

| 文件 | 作用 | 修改时注意 |
|---|---|---|
| `app/settings/page.tsx` | 含「从仓库导入最新大考」按钮 | 导入后必须显式调用 `recomputeForecast` + `db.forecasts.add` |
| `components/ExamForm.tsx` | 手动录入考试的标准模式 | 导入按钮的模式参考此文件 lines 98-118 |
| `lib/forecast.ts` | 预测算法 | 改算法后历史快照不重算，仅新录入触发 |
| `lib/db.ts` | Dexie schema | 升级 schema 必须加 version + upgrade 函数 |
| `data/exam-results.json` | 仓库源数据 | 学生更新大考成绩后通过 git push 同步 |
| `types/schema.ts` | 类型单一来源 | 任何表结构变更先改这里 |
| `docs/week-01/data.json` | 训练包源数据 | v4 schema：vocab[day1-5].words[20] + cloze + classical[5]（无 rewrite/feynman 字段） |
| `docs/gaokao-coach-2027-report-v2.html` | 学情报告 | 学生侧可打印 PDF |

---

## 8. Week 01 训练包（v4 当前形态）

**位置**：`docs/week-01/`
- `data.json` — 单一数据源（_meta + vocab[day1-5] + classical[5]）
- `day-0[1-5]-student.html` — 学生作答版（5 份）
- `day-0[1-5]-answers.html` — 答案版（5 份）

**v4 结构（每份 student.html）**：
1. **完形填空**（20 空 × 4 选项，改编自 2025 全国一卷真题）
2. **四阶梯单测**（每词 4 栏）：
   - ① 英→中（识别）
   - ② 中→英（拼写）
   - ③ 造句（产出）
   - ④ **费曼讲解**（v4 关键变化：从「迁移改写」改为费曼提问，回答用法边界）
3. **古诗文两件套**（v4 砍掉改写和费曼提问）：
   - 默写（`answer-box.tall` min-height 360px，已为打印放大）
   - 翻译（`answer-box.tall-md` min-height 280px，含易错字提示）
4. **自评反思**（5 行表格）

**五级分类**：N 未接触 / F 见过遗忘 / S 拼写错 / M 词义用法错（含造不出句、费曼讲不清）/ C 完全正确。仅 C 不入 MVP。

**5 天主题**：
- Day 1：阅读理解核心名词（环保与科技类）
- Day 2：阅读理解核心动词与形容词（教育与表达类）
- Day 3：完形填空核心动词（情感与生活类）
- Day 4：语法填空核心词（围棋展览文本）
- Day 5：高考写作高频功能词（应用文 + 续写）

**古诗文 5 篇**：《劝学》《鹊桥仙·纤云弄巧》《苏幕遮·燎沉香》《念奴娇·赤壁怀古》等（具体见 data.json）

---

## 9. 学情报告 V4（`docs/gaokao-coach-2027-report-v4.html`）

V4 是当前正式学情报告。主要更新：
- 更正此前误标：403.81 为高二下期中，不是高三三模。
- 正式考试档案按 5 次记录：高二下期中 403.81、高二下期末基线 358.77、一模 363、二模 353.76、三模赋分 363.5 / 原始 312.5。
- 三模六科原始分、已显示赋分、班级与学校排名分开记录。
- 英语三模笔试卷面 76.5/120；听说口语分数另计；作文答题纸待补。
- 缺失考试日期、生物赋分及排名均显式标注，不推测成官方数据。
- 高二下期中和三模默认标为不可比，不触发预测重算。
- V3 及更早报告保留为历史版本，不作为当前最新报告。

打印方式：浏览器打开 → 打印 → 保存为 PDF。

## 10. 当前任务状态（2026-12-01）

### 已完成
- ✅ MVP 核心闭环与 Week 01 v4 训练包
- ✅ 考试数据底表更新：高二下期中 403.81 更正归类；新增三模 363.5 赋分 / 312.5 原始
- ✅ 数据导入逻辑：不再用导入当天伪造缺失考试日期；保留原始分、赋分、排名与不可比状态
- ✅ Dexie Exam 类型扩展：支持原始总分、满分、班级排名、学校排名及科目元信息
- ✅ 考试记录页面显示未知日期、原始总分与排名
- ✅ 学情报告 V4：5 次正式考试记录、三模学科档案、英语笔试专项信息、评分口径审计
- ✅ 新增记录均默认不可比，不自动改变旧预测快照

### 待办
- [ ] 补充高二下期中与高三三模的准确考试日期（如可获得）
- [ ] 核实三模生物赋分及班级/学校排名
- [ ] 核实英语听说口语分数是否已纳入总分、与 120 分制笔试分的折算关系
- [ ] 复核一模总分及各科原始分/赋分口径，确定是否与基线和二模可比
- [ ] 收到三模英语两篇作文答题纸后，补充英语写作诊断
- [ ] 三模数学、物理试卷题目级诊断
- [ ] 只有在评分口径和可比性确认后，才把三模加入预测重算
- [ ] Vercel 部署状态需要在本地 CLI 或部署后台另行核实；GitHub 更新不等于线上部署完成

## 11. 开发命令速查

```bash
# 本地开发
cd /Users/admin/gaokao-coach-2027
npm run dev          # http://localhost:3000
npm run build        # 生产构建
npm run typecheck    # tsc --noEmit

# 部署
vercel --prod

# 数据备份（学生侧操作）
# 浏览器打开 app → Settings → 导出 JSON → 保存到本地

# 数据恢复（学生侧操作）
# Settings → 导入 JSON → 选备份文件

# 从仓库同步最新大考（学生侧操作）
# Settings → 「从仓库导入最新大考」按钮
# 会自动写入 db.exams 并触发 recomputeForecast
```

---

## 12. 关键代码片段（导入按钮模式）

`app/settings/page.tsx` 中的 `handleImportFromRepo`：
```ts
import examResultsData from "@/data/exam-results.json";  // resolveJsonModule 已开

// 1. 读取 data.exam-results.json（构建时打包）
// 2. 按 examType+date 去重
// 3. 映射 subjects：chinese/math/english → raw；physics/chemistry/biology → ranked
// 4. totalScoreType: "总分赋分成绩" → ranked
// 5. bulkAdd to db.exams
// 6. 显式调用 recomputeForecast(comparableExams) + db.forecasts.add
//    （与 ExamForm.tsx lines 112-118 模式一致）
```

**注意**：`data/exam-results.json` 是构建时打包的 JSON 模块，**不是**运行时 fetch。学生更新仓库后必须重新部署 Vercel 才能在前端看到新数据。

---

## 13. Git 仓库

- **仓库**：`viyaisfresh/Gaokao`（private）
- **分支**：main
- **最近 commit**：
  - `98fc3a9` feat(settings): 从仓库导入最新大考按钮
  - `e363828` data: add second mock exam results
  - `8db8273` chore: remove superseded v0/v1 week-01 HTML files
  - `e3f928b` docs: enlarge 默写 blanks in 5 student HTML files for printing
  - `f3bc805` docs: week-01 pack v4 — 古诗文回到默写+翻译，词汇 ④ 改为费曼讲解
  - `4b4432b` docs: week-01 pack v3 — cloze + 4-stage vocab, aligned to 2025 全国一卷真题

---

## 14. 用户协作偏好（来自 CLAUDE.md / 既往反馈）

- 讨论技术方案用大白话，避免行话缩写（用户是产品/运营视角）
- 报告每个数字必须标注口径（底表全量 / 实读样本 / 早期判定），不混用
- 时序图用底表全量，不能用实读样本
- SVG 画板不画饼图/反向条，优先水平条/堆叠条/双轴柱+折线/漏斗
- 报告「看起来累」立即 overwrite，不要 patch-on-patch
- 创作者 ID 必须替换为用户名+主页 URL（如适用）
- 优先级定义：S > P0 > P1（S 是最高，不是次要）

---

## 15. 下次新会话接续指引

如果你是新的 Claude 会话，看到这份文件：

1. **先读这份文件**了解全局
2. **运行 `git status` + `git log --oneline -5`** 确认本地状态
3. **如果学生提供了新的大考成绩**：
   - 更新 `data/exam-results.json`（按现有 schema）
   - commit + push
   - `vercel --prod` 重新部署
   - 学生在 settings 点「从仓库导入最新大考」即可触发预测升级
4. **如果要继续生成 Week 02 训练包**：
   - 复用 `docs/week-01/data.json` 的 v4 schema
   - 用 5 个并行 subagent 分别生成 5 天（每天 20 词 + 1 篇古诗文 + 完形）
   - 词源优先用 2025 全国一卷真题对应题型的高频词
   - 古诗文按必背 60 篇清单推进
5. **如果要调整预测算法**：
   - 改 `lib/forecast.ts` 的 `recomputeForecast`
   - 历史快照不重算，仅新录入触发新版本
   - 在 `config/scoring.json` 注释里记录算法版本
6. **如果学生反馈某个训练包题目不好**：
   - 优先排查 data.json 的 cloze passage 是否有重复词、空格数与词数是否匹配
   - 用 Python 脚本验证（`python3 -c "..."`）
   - 修改后重新生成对应 student.html + answers.html

---

## 16. 不做的事（明确边界）

- ❌ OCR 试卷识别（手动录入先行）
- ❌ 移动端原生 App
- ❌ 云同步、多用户、账号系统
- ❌ 自动生成练习 PDF（历史 PDF 已有乱码问题，暂停）
- ❌ 把 324 那次成绩纳入计算
- ❌ 工作日设计需要手机/电脑的任务
- ❌ 擅自假设学校背诵清单与教育部 60 篇完全一致
- ❌ 在数据不足时输出精确预测
- ❌ 增加打卡负担（学习效率只做每周抽样）
- ❌ 重新发明 handoff 已确认的机制（评分权重、D1/D3/D7、N/F/S/M/C 等）

---

**文件位置**：`/Users/admin/gaokao-coach-2027/PROJECT_CONTEXT.md`
**同步到 Downloads**：`cp /Users/admin/gaokao-coach-2027/PROJECT_CONTEXT.md /Users/admin/Downloads/`

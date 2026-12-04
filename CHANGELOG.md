# CHANGELOG · ima 知识库整理（zys-ima-categorize）

> 版本语义：**major** = 工作流模式或产物契约不兼容变更；**minor** = 新增使用模式／脚本；**patch** = 平台适配与文档校准。
> **补建说明**：本文件于 **2026-12-04** 按 git 提交（`05-Projects/GitHub/zys-ima-categorize`，公开仓库）与工作日志回溯补建。

---

## v1.3.0 · 2026-10-12

**性质**：minor——入口判定机制。

- 新增「入口判定」（五种使用模式：整理 / 盘点规划 / 增量归档 / 迁移映射 / 只读诊断），按需进入对应流程，不再单一路径直冲执行。
- 步骤模块化，`references/workflow-modes.md` 承载模式细则。
- 交付定稿文档：`03-想法与记录/zys-ima-categorize v1.3.0 迭代定稿.md`。
- 重构建四处（开发态 / GitHub / 开放平台 / SkillHub）12 文件哈希一致；`zys-ima-categorize_v1.3.0.zip` 34.2 KB，旧 v1.2.0 包归档 `_trash`。
- 另出 ima copilot 专属版（`05-Projects/ima/zys-ima-categorize/`，9 文件）：一条龙串起存量探查 → 方案 → 执行 → 用户报告，去掉跨系统交接的「操作地图 + CSV/JSON」。

### 同版本内修复（不升版）

- **examples 超限**：开放平台 `examples_zh` / `examples_en` 硬上限各 3 条，包内为 5 条导致提审解析失败 → 精简为 3 条（覆盖整理 / 盘点规划 / 增量归档三场景），重构建四处 + 重打包 34.9 KB + SkillHub dry-run 通过。
- 教训沉淀：`zys-skills-publish`（今 `zys-skill-studio`）的 `platform-specs.md` 记入上限规则；`build_versions.py` 增「旧包自动备份」（覆盖前先移入同级 `_trash/`）。

---

## v1.2.0 · 2026-10-11

**性质**：minor——开源 / 上架全链改造（四处同步）。

- **脱敏**：OPC智库 / AI学习 / 城市主理人 / 深圳专区 / 内部知识库 ID（具体值已泛化，不外留）→ 泛化或假示例。
- 修正 frontmatter 与实际不符的版本号（1.0.0 → 1.2.0）；补 `slug` / `displayName` / `summary` / `license` / `tags`。
- 修复 `description_en` 半角冒号致 pyyaml 解析失败（v1.0.0 遗留隐患，加单引号）。
- 修正 `capability-notes` 一处「JSON 交底」表述（应为 CSV）。
- 产出：GitHub 版 15 文件（含 README / LICENSE / .gitignore / .gitattributes）、开放平台包 29.2 KB、SkillHub 包；三处哈希一致。

---

## v1.1.0 · 2026-10-11

**性质**：minor——产出归置约定。

- 第 4 步补充**产出归置**约定：交付物与镜像骨架同目录、以「库名」为前缀命名、中间产物入临时目录。
- 依据：首轮真实整理中交付物散落，导致「骨架已建但交付件找不到」。

> 该版本此前未进台账，2026-12-04 补齐 `## 变更记录` 章节时由 `SKILL.md` 原文回溯补录。

---

## v1.0.0 · 2026-10-11

**性质**：首版。

- 11 文件：`SKILL.md` + `references`×3 + `scripts`×4 + `templates`×3；author 周永三。
- 能力：知识库盘点 → 分类方案 → 迁移映射 → 执行归档 → 迁移报告；产物含 README 看板与迁移报告模板。
- 安全审计：P2（96 分，零 P0/P1），报告 `03-想法与记录/zys-ima-categorize-安全审计报告-20261011.md`。

---

## 文档与其他变更（不升版）

- **2026-10-11 深夜**：三个技能（ima-categorize / reskin / skills-publish）统一补齐 `examples_zh` / `examples_en` 各 4 条，以满足开放平台「介绍」「试试这样问我」两处来源要求。
- **2026-10-13**：README 升至 v1.3.0，新增「使用模式」章节（五种模式按需进入 + 触发词扩展）。
- **2026-11-25**：README 顶部增「开源版」声明，划清开源版与付费版边界（`f137de0`）。
- **2026-12-04**：frontmatter 增 `visibility: open`（`license: MIT` 不变）——开源许可 + 公开仓库，改为**显式声明**（此前依赖 `build_versions.py` 的「无字段→按 open」隐式推断）。不升版本号。
- **2026-12-04**：**GitHub 仓库版 `SKILL.md` 与安装态对齐**（长期漂移，补 `visibility` 时发现）——① 补 `agent_created: true`（**T1 必填**，此前缺失，`check_skill.py` 会阻断）；② `description_zh` 补「ima 知识库整理：」前缀（2026-10-15 硬规则）；③ H1 改为 `# ima 知识库整理（ZYS ima Categorize）`（旧版沿用 ID 式标题）。不升版本号（仓库侧同步，产物逻辑未变）。
- **2026-12-04**：补建本 CHANGELOG。
- **2026-12-04**：`SKILL.md` 新增 **`## 变更记录`** 章节（原为文末一段斜体「版本记录」，无标准章节标题，预检告警）；同时**补录 v1.1.0**（产出归置约定）并修正 v1.3.0 定稿日期为 10-12（10-13 为平台提审修复 + 同步入库）。

---

## 记录缺口

- ~~v1.0.0 → v1.2.0 之间无 v1.1.0 记录~~ **已补齐（2026-12-04）**：v1.1.0 确实存在（第 4 步产出归置约定），依据为 `SKILL.md` 原「版本记录」段落；先前按日志推断「直接跳版」的判断作废。
- 无其他缺口。

# 中二节奏曲库站维护说明

> 截至 2026-11-14。记录曲库站的数据结构、判定规则、翻译与梗的处理流程、检索逻辑、部署方式与历史踩坑。
> 用途：换会话 / 换人接手 / 上下文丢失时，照这份就能把站点跑起来并接着改。

## 0. 快速恢复（先看这个）

1. 工作目录 `D:\Deepseek work\blog`，Hexo 8 + Argon 主题，Node 24。
2. 线上 <https://baobao-owo.github.io/chuni/>，推送 `main` → GitHub Actions → `gh-pages`。
3. 改模板/脚本后必须 `npm run clean && npm run build`，否则会出现「0 files generated」的假成功。
4. 提交前固定动作：`git stash push -m tmp` → `git pull --rebase origin main` → `git push origin main` → `git stash pop`。
5. 禁止本地 `hexo deploy`；另一个会话也会同时改这个仓库。
6. 验证线上要加 `?cb=随机数`，Pages 有 3–5 分钟 CDN 缓存。
7. 要重扫曲库数据：先读 `docs/chuni-data-sources.md`（Mate 本体 + A300 删曲、XVX 对照、字段来源、扫描约定与已知坑）。

## 1. 数据文件

### 1.1 曲库

| 文件 | 说明 |
|---|---|
| `source/_data/chuni.json` | 曲库主数据：曲名、艺术家、BPM、版本、分类、`sheets[]`、封面、视频 |
| `source/_data/chuni_removed_songs.json` | 已删除曲（142 首），`id` 形如 `REMOVED:<曲名>` |
| `source/_data/chuni_ids.json` | 曲名 → musicId |
| `source/_data/chuni_cn.json` / `chuni_cn_removed.json` | 国服曲库 / 国服下架 |
| `source/_data/chuni_we.json` / `chuni_we_deleted.json` | WORLD'S END 谱面（属性、星级） |
| `source/_data/chuni_youtube.json` | 曲目外链视频 |

`sheets[]` 关键字段：

- `difficulty`：`basic / advanced / expert / master / ultima`；WE 谱是 `【狂】` 这类带方括号的字符串
- `level`：显示等级，如 `13+`
- `internal`：显示定数文本，如 `13.5`（表格里那一列）
- `internalValue`：定数数值，用于排序比较
- `designer`：**游戏内原文署名**，不做别名合并
- `notes`：物量（tap / hold / slide / air / flick / total）
- `regions`：日服/国际服可用性

> 坑：只有 `internalValue` 没有 `internal` 时表格显示 `—`，用 `tools/data/fix_internal_consts.mjs` 补。

### 1.2 谱师

| 文件 | 说明 |
|---|---|
| `source/assets/data/designers.json` | 谱师索引：`designers[]`、`songs{}`（曲名→难度→`{who, raw}`）、`loose[]`（团队/恶搞名义） |
| `source/_data/chuni_designer_alias.json` | 署名原文 → 谱师（约 950 条）；值里带 `×` 的是组合 |
| `source/_data/chuni_designer_fix.json` | 按「曲名::难度」覆盖显示署名 |
| `source/_data/chuni_designer_fill.json` | 自动补的填充数据 |
| `source/_data/chuni_designers.json` | 旧版按曲名映射的表，部分脚本仍在用 |

规则：

- 详情页「谱面作者」显示**游戏内原文**，不归一别名
- 只有组合名「看不出成员」时，才在下面用灰字补 `（成员 × 成员）`；原文已写 `A vs B` 的不重复
- `who` 为空（署名归不到任何谱师）= 作者不明，既不算合作也不算单人
- 改名/合并只认明确来源（wiki 别名表、用户确认），不做模糊猜测

### 1.3 合作谱

| 文件 | 说明 |
|---|---|
| `source/assets/data/collab.json` | 合作谱：曲名 → 难度 → 参与者列表 |
| `source/assets/data/collab-parts.json` | wiki「担当箇所 / 担当ND」分工表 |
| `source/_data/collab_parts.json` | 上面那份的 Hexo 副本（构建时读，必须同步） |
| `source/_data/collab_docx_titles.json` | 谱师学 ep0.5 docx 白名单（166 首） |
| `tools/collab-exclude.json` | 用户确认「不是合作」的排除名单 |
| `tools/designer-manual.json` | 手填别名 / 合作参与者 / 新谱师 |
| `tools/designer-alias-extra.json` | 手工补的别名与团队成员关系 |

**合作判定（任一命中即合作）**：

1. 同一难度参与者 ≥ 2（`collab.json`）
2. 某难度署名带双人写法：`&`、`＆`、`vs`、`×`、`＋`、`+`、`supported by`、`resurrected by`、`fumbled by`、`meets`、`cooperated`、`affected by`、`fused with`、`feat.`
3. 署名属于团队名义（`loose`，或别名表里带 `×` 的组合名）
4. docx 白名单命中（但先过排除名单）

判定前会先剥掉修饰再匹配：`【…】`、`[…]`、`（…）` 里的内容，以及英文单词内部的 `&`（`U&iVERSE` 不算合作）。例：`[O.N.×STAGE!]ミニミライト`、`Redarrow -U&iVERSE-` 都按单人。

**2026-11-14 用户逐条确认后的补充规则**：

- 署名整串在别名表里能归到**某一位谱师**的，一律算单人（`wonder* vs Techno Kitchen`、`黒き翼Moon Strix vs 白き翼六次元モーター` 这类自己 VS 自己）
- docx 白名单只当线索：每个难度都能落到具体谱师的，算单人；只剩团队/不明署名的才算合作
- 确认合作但成员不全时仍标合作，参与者只写已知的（如 `ゴー・トゥ・大都会` 只知 ミニミライト）
- 已确认单人的进 `tools/collab-exclude.json`；确认合作成员写进 `tools/designer-manual.json` 的 `collab` 段，跑 `node tools/apply_manual_collab.mjs`

**展示**：列表里合作谱常显绿底标签 `M 合作 A × B`；「仅显示合作 / 仅显示单独」互斥；合作模式只点亮合作难度，单独模式把合作与作者不明的难度灰掉。

## 2. 列表页检索与筛选逻辑

页面 `chuni/index.html` 是纯前端渲染，数据来自 `chuni-songs.json`（约 2150 行）+ `designers.json` + `collab.json` + `collab-parts.json`。

**过滤顺序**（`filtered()` 内）：

1. 版本：日服 = 全部；国服 = `cn=1` 或 `cnrm=1`（国服下架的也算国服曲库，否则「不显示删除曲」在国服只差 1 条）
2. 删除曲：`hideRemoved` 隐藏 `rm||cnrm`；`removed` 只看删除曲；WE 谱默认隐藏（`!we && isWE` 排除）
3. 难度 chip：默认五档全选，取消勾选的难度**不隐藏曲目**，只把对应定数灰掉
4. 定数档 chip / WE 星级 chip
5. 谱师：`matcher(r)` 只看 **EXPERT / MASTER / ULTIMA** 三档（BASIC / ADVANCED 不参与匹配）
6. 搜索：曲名框 + 艺术家框，匹配前做 NFKC 归一、去空格、大小写不敏感

**其它**：

- 排序：按版本稼动（wiki 配信日 + 当日顺序）/ 按标题首字母 / 按定数；「倒序」独立控制方向
- 分页：每页 50 首；「显示 1–50 / 总数」
- 状态持久化：`sessionStorage['chuni-list-state-v1']`，2 小时内从曲目页返回会恢复筛选与滚动位置
- 谱师面板收起时清空面板内筛选（谱师、合作模式、搜索词）
- 手机端（≤640px）：版本按钮只显示「日服 / 国服」，排序行、难度行、等级行都是**单行横向滑动**

## 3. 翻译与文本规整

**数据落点**：`source/_data/chuni_extra.json`，按曲名索引。

| 字段 | 内容 |
|---|---|
| `wiki_info` | 分类 / 标题 / 艺术家 / BPM / 解禁方法 |
| `origins` / `origins_zh` | ND 名义与称号由来（日文 / 中文） |
| `titles` / `titles_zh` | 可获得称号表（日文 / 中文），逐行逐格对应 |
| `wiki_comment_zh` | wiki 曲目介绍的译文 |
| `wiki_title` | 对应的 wiki 页面名（全角/半角差异时很有用） |

**流程脚本**：

- `tools/data/import_song_wiki.mjs "曲名"`：按 wiki 索引找页面（自动处理 `U＆iVERSE ‐銀河鸞翔‐` 这类全角差异），补 `wiki_info`、`origins`、物量
- `tools/data/build_glossary.mjs` → `_tmp/chuni-glossary.json`：汇总专有名词与既有译法，`glossary-fill*.json` 是人工补充
- `tools/data/apply_translations.mjs` / `apply_rule_translations.mjs`：把确认过的译文写回数据
- `tools/reports/export_zh_pending.mjs` / `export_zh_lines.mjs`：导待译清单；`merge_extra_translations.mjs` 合并
- `tools/data/fix_title_translations.mjs`：修称号条件的机翻硬错误
- `tools/data/trim_title_notes.mjs`：砍掉串进称号列的「※…」备注

**规整约定**：

- 曲名、谱师名、ND 名义保留原文，不音译
- 称号、版本名、分类名按中文惯例译（参考已有 `titles_zh`）
- 术语统一：定数、物量、谱面作者、WORLD'S END、ULTIMA
- 机翻常见错误（已批量修，262 处）：`プレイ` 被译成「播放」→ 应为**游玩**；`MASTER以下全て/プレイ` 被译成「全部位于主控/播放下方」→ **MASTER 及以下全部/游玩**；`FULL CHAIN` 被译成「全链条」→ **全连**
- 称号列的 `※…` 备注属于「条件」列，翻译时容易串到称号格，串了就截断

## 4. 梗 / 由来（neta）

- `tools/fetch_*.mjs` 抓 wiki / bilibili / copel 等原始资料，落 `_tmp/wiki/`
- `tools/data/build_wiki_page_index.mjs` 建曲名 → wiki 页面名索引（`_tmp/wiki/page-index.json`）
- `tools/data/neta_research.mjs`：逐曲整理「由来」，输出 `_tmp/neta/<slug>.json` 与 `_summary.json`，字段含原文、出处、译文
- `tools/data/build_neta_evidence_strict.mjs` / `build_neta_review_docx.py`：生成证据与评审 docx，交人工确认
- 确认后的内容进 `chuni_extra.json` 的 `origins(_zh)` / `wiki_comment_zh`，页面按「ND 名义与称号的由来」区块展示
- WE 谱名的梗另有 `tools/data/apply_we_names.mjs`、`_assign_we_jokes.mjs`

## 5. 谱面预览

- 生成端：Marisa 前端 + puppeteer 渲染，产物上传 GitHub Release `chuni-previews-extra`
- manifest：`source/_data/chuni_previews.json`，键 `<musicId>_<diffIdx>`
- 更新脚本：`render_new_previews.mjs` / `build_preview_manifest.mjs` / `reconcile_previews.mjs`
- 单曲页默认只看最高难度的一张，切难度时才请求对应的图（不再全量预加载）

## 6. 单曲页结构

`themes/argon/scripts/chuni-guide.js` 生成 `chuni/<slug>/index.html`（`layout: chuni-song`），模板 `themes/argon/layout/chuni-song.ejs`：

介绍 → 谱师留言 → 详细表（难度/等级/定数/物量/谱面作者）→ 合作分工 → 定数变更履历 → 可获得称号 → ND 名义与称号的由来 → 谱面确认 → 谱面预览。

- 每块都有「中文翻译」折叠（`<details>`），无译文时不显示
- 谱面确认行的等级数字要紧跟难度名（不要 `margin-left:auto` 推右）
- 表格列宽：详细表 30% / 12%×3 / auto；称号表 52% / 48%；定数履历 14%×难度数

## 7. 已知坑

1. **GitHub Pages CDN 缓存** 3–5 分钟，验证加 `?cb=随机数`
2. **另一个会话同时改仓库**，动手前先 pull，提交前 stash/pull/push
3. **PowerShell 内联复杂 JS / Python** 会被引号和 Unicode 弄坏，一律写成 `.mjs` / `.py` 文件再跑
4. **EJS 模板里别塞调试标记**，`<% %>` 里的 HTML 注释会渲染异常
5. **数据双份**：`source/_data/collab_parts.json` 与 `source/assets/data/collab-parts.json` 必须一致
6. **别名表重建**：改 `designer-alias-extra.json` 后跑 `build_designers_merged.mjs` + `build_designer_alias.mjs`
7. **`internal` 与 `internalValue` 分离**，只补一个会显示 `—` 或排序错乱
8. **WE 谱没有定数**，只有星级，不要补 `0.0`
9. **作者不明 ≠ 合作**，两种筛选模式下都应灰掉
10. **hexo server 偶发崩溃**：`ERR_CONNECTION_REFUSED` 时重开，`--no-daemon` 更稳；文件被锁（`ReplaceFileW EIO`）说明 server 还占着，先杀 node 进程
11. **wiki 页面名可能不同**：全角 `＆`、`‐`、空格差异，先查 `page-index.json`

## 8. 常用脚本速查

| 用途 | 脚本 |
|---|---|
| 从 wiki 补单曲资料 | `tools/data/import_song_wiki.mjs "曲名"` |
| 从 wiki 由来里抽分工表 | `tools/data/import_parts_from_origins.mjs "曲名"` |
| 重建谱师索引 | `tools/build_designers_merged.mjs` |
| 重建别名表 | `tools/build_designer_alias.mjs` |
| 单张改署名 | `tools/data/set_sheet_designer.mjs "曲名" m "署名"` |
| 补定数文本 | `tools/data/fix_internal_consts.mjs` |
| 合作数据清洗 | `tools/data/clean_collab.mjs` / `rebuild_collab.mjs` |
| 手填合作写回 | `tools/apply_manual_collab.mjs` |
| 自 VS 归一单人 | `tools/fix_same_person_credits.mjs` |
| 合作疑问清单 | `tools/reports/list_questionable_collab.mjs` → `make_collab_questions_docx.py` |
| 应用确认结论 | `tools/apply_collab_decisions.mjs` + `verify_collab_decisions.mjs` |
| 称号翻译修正 | `tools/data/fix_title_translations.mjs` / `trim_title_notes.mjs` |
| 梗/由来研究 | `tools/data/neta_research.mjs` |

## 9. 2026-11-14 本次改动与决策（对话压缩）

| 事项 | 结论 |
|---|---|
| 称号条件翻译 | `プレイ`→游玩、`FULL CHAIN`→全连、「全部位于主控/播放下方」→「MASTER 及以下全部/游玩」，共修 262 格 |
| 称号列串行 | 4 首的「※…」备注从称号格截掉 |
| 国服删除曲 | 国服下架曲（69 首）算进国服曲库，「不显示删除曲」不再只差 1 条 |
| 手机端 | ≤640px 版本按钮只留「日服/国服」，排序/难度/等级三行横滑，列表行标题换行，单曲表数字列收窄 |
| 谱面确认 | 等级数字紧跟难度名（去掉 `margin-left:auto`） |
| 博客 | 删掉两篇未发的杂谈；导入 B 站专栏「推球杯 Act.2 杂记（上）」（45 图本地化，封面作缩略图，标签只留「比赛」） |
| 落地页 | 标题改「中二节奏 Wiki」，重写介绍，去掉评论区和统计数字 |
| 合作判定 | 自 VS 归一单人；`U&iVERSE` 里的 `&`、`[O.N.×STAGE!]` 前缀不再误判；`夜のサーカス`、`オン×ステージ！`、`Crush the Dystopia` 移出合作 |
| 合作确认清单 | 6 首改单人（チュルリラ / トランスダンスアナーキー / Everlasting Today / Black Swan Lake / Lemegeton / Last Celebration）；11 首补齐合作参与者 |
| 谱师署名 | `eden` 紫谱归 Moon Strix、`X7124` 紫谱归 じゃこレモン；`ロシアンブラック = ぴちネコ` 确认 |
| 分工表 | `玩具狂奏曲 -終焉-` 补上 wiki 由来里的 8 行分工表（含合并单元格的「再編成(MAS)」） |

### 用户偏好（做站时遵守）

- 中文回复，语气活泼但不油腻，不用单字「哈」收尾
- 解释要细、分步骤、命令少（用户自评计算机能力弱）
- 需要人工确认的清单给 **Word（docx）**，留空白列填结论；md 只作工作格式
- 遇到方案有问题先停下问，不硬做
- 数据缺失要直说，不猜

## 10. 文档与备份

- 本文件是唯一权威版：`docs/chuni-site-notes.md`（仓库内，GitHub 可看）
- 每次大改动后：更新本文件 → `python tools/make_site_notes_docx.py` → 提交推送
- Word 版：`_tmp/中二节奏曲库站维护说明.docx`（不入库，按需生成）

## 9. 更新记录

- 2026-11-14：曲库站大整理——合作判定扩展（`supported by` 等 17 种写法）、作者不明不再误判合作、列表绿标常显、谱师成员括号规则、定数履历当前行按真实定数覆盖、定数文本补全 196 张、c2s 署名补全 396 张、难度 chip 默认五档全选并在取消时灰显。
- 2026-11-15：从 wiki 补搬时间段分工表（17 → 28 首），参与者写入 `collab.json`；修复正/倒序按钮未绑定、旧筛选状态恢复导致遮罩失效；新增 `collab-exclude.json` 排除名单与两份谱师清单 exporter。
- wiki 上确实没有分工表的 10 个曲名：`Grip & Break down !!`、`ここで一席！　Oshama Scramble!`、`Mass Destruction ("P3" + "P3F" ver.)`、`Athlete Killer "Meteor"`、`紅`（wiki 条目为 紅華刑）、`Re:Credits`、`Flap&Clap`（两首同名）、`RE:UNION -Duo Blade Against-`、`[IMPERIALDISORDER]`、`Little Busters!～TV animation ver.～`。

## 10. 筛选与遮罩的最终规则（2026-11-15 定稿）

所有限制按「交集」处理：先收敛曲目集合，再排序展示。

- **可见难度** = 谱师写的谱（选了谱师时）∩ 单独/合作模式的谱 ∩ 等级条件（选了等级时）
- 列表徽章只点亮可见难度，其余显示 `—`；绿底合作标签也只显示可见难度里的条目，避免「标签写 A、亮的却是 M」
- **全灰行不显示**：合作 / 单独模式下，一张谱都点不亮的曲目直接从列表剔除
- **等级索引互斥**：点一个等级只筛该等级，再点一次取消；不会与上一次的选择叠加
- **数量提示**：任何筛选生效时，数量后追加「（已筛选，全库 N 首）」；默认状态不显示
- **状态恢复**：从详情页返回时按字段白名单恢复筛选；`designerDiff` 缺失时回落为五档全选
- `仅显示合作` / `仅显示单独` 互斥；谱师面板收起时清空面板内筛选

## 10.6 等级与 chips 的两个坑（2026-11-15）

- **返回后筛选按钮变灰**：`renderLevelChips()` 重建按钮时必须把 `state.levels` 画回 `active`，否则从曲目页返回，列表还筛着、按钮却是灰的。
- **15+ 的判定**：业务上 15+ 是定数 ≥15.5，15 是 15.0~15.4。数据里若出现 `level: "15+"` 但定数 <15.5（如狂命 15.2），是脏数据，要改回 `15`；可以全库扫一遍这类异常。

## 10.7 谱师面板计数与「只有合作署名」的人（2026-11-15）

- 面板里的曲数 `countFor()` 现在把「在 collab.json 里作为该谱难度成员出现」也算进去；否则像 `原D(羽田の白い彗星)` 这种只在合作名单里的人永远显示 0（用户反馈过）。
- 别名要跟着数据走：`designers.json` 每条多一个 `aliasNames`，面板按别名匹配合作名单（`原D` / `羽田の白い彗星` 都是同一个人的写法）。
- 默认隐藏删除曲时，只在删除曲里出现的合作不会被计入；想看全量要打开「仅显示删除曲」。
- Verse X 的 MASTER 谱面作者：原署名是 `Thank you for 10 years of CHUNITHM`，按谱面汇报留言（夕凪アロエ 说去帮了 ぴちネコ）改为 `ぴちネコ × 夕凪アロエ`，并加入 collab.json（`m` 两位成员）。

## 10.8 B/A 谱面作者索引（2026-11-15）

- 现象：Mate 新曲在「仅显示单独」里 B/A 谱是灰的——`kn`（作者已知）标记来自 `designers.json` 的 songs 索引，而索引原先只从 c2s / 朋友数据取，Mate 新曲的黄绿谱只有站内 `chuni_designer_fill.json` 有署名，索引里查不到。
- 修法：`tools/build_designers_merged.mjs` 取 raw 时按顺序兜底 —— c2s → 朋友数据 → `chuni.json` 的 sheet.designer 原文 → `chuni_designer_fill.json`（键是大写 B/A/E/M/U）。
- 效果：狂命、SAN値直葬、雑魚、Fox Hunt 等 B/A 恢复彩色；谱师面板各人曲数同步上涨。
- 仍未收录的：`supported by …`、`A vs B`、`+ ?*10`、`/` 这类组合写法（solo 模式下本就该灰），以及 `ざぁこレモン`、`◆ミニミライト( ; >ω<)`、`逆風オールバック` 等不确定名义，等用户决策后再映射。

## 10.9 玩梗署名与「已知谱师」的判定（2026-11-15）

- 站内有 `chuni_designers_info.json`（62 位谱师的 ND 名义介绍与别名）和 `chuni_designer_alias.json`（953 条别名），能查的先在这里查，不要一上来就问用户。
- 本次从别名/介绍/留言里能确认的 11 条已补进 `tools/designer-alias-extra.json`：ざぁこレモン→じゃこレモン、◯ソ譜面三銃士を連れてきたよ→ロシェ＠ペンギン、しばらくお待ち下さい。→Revo＠LC、全國共通リズム感テスト→譜面-100号、巫女みcosmos→じゃこレモン、イロドリミドリ系列三条→ぴちネコ、わしがつるぺったんな話→ぴちネコ、チュウニ譜面ボーイズ→ロシェ＠ペンギン。
- 判定逻辑改了：`isKnownDesigner` 先看索引里归一后的 `who`，再看 raw/别名。原来只看 raw 与别名表，导致「别名表里没有、但索引已归一」的署名仍被判未知（全站未知谱面 306→248）。
- 剩余 140+ 条单体署名是玩梗/占位写法（`／／／／／／／／`、`©︎2024 CHUNITHM`、`！！！！`、绘文字、`…Who are you?`），不是人，保持「未知」是对的，别再追问。

### 10.9.1 用户裁定（2026-11-15）

- 组合写法（`supported by` / `vs` / `+ ?*10` / 斜杠）**算合作**，不拆主作者，保持未知是对的。
- WE 主题署名（`TraNsforM "NEW"`、`Trajectory of "Linked VERSE"`、`Memoir of "AdministratoR"` 等）是比较大的一个名义，游戏没有解禁具体谱师，**先不归人**；以后谱面留言提到了再加。
- 那 9 条（OLIVIER X、J1219、逆風オールバック、後光荒神、伸ばしてみた、TAPの脅威が君に襲い掛かる！、for C+、SUPERCOLORFUL、ゲキ！チュウマイ公式ちゃんねる）**都是 WE 谱面**；WE 谱面作者大多不公开，除非官方报道/谱面留言提及，否则一律不归人。待认表作废。
- `2175_4 シル・ヴ・プレジデント ULTIMA` 与 10 首缺 musicId：**暂无数据，不主动提醒**；日服之后更新了再补。

## 11. 维护纪律

- 每次动手改曲库站之前，按顺序读：`AGENTS.md` → `docs/chuni-site-notes.md` → `docs/chuni-data-sources.md` 的第 0、7、8、11 节；看完再动代码
- 说「本地没有 / 数据缺失」之前必须有搜索证据：先跑 `node tools/fetch/scan_c2s_recursive.mjs`（谱面）或列出搜过的根目录与匹配规则，不允许只看一层目录就下结论
- 踩过的坑当天写回 `docs/chuni-data-sources.md` 第 11 节「重犯清单」，并在这里补一条纪律；不要只靠对话记忆
- 改完数据或模板，跑 `npm run build` 本地确认，再按 stash → pull --rebase → push 流程推送
- 线上验证用带 `?cb=` 的 URL，等待 3–5 分钟让 Pages 缓存刷新

## 12. 博客后台（/admin）维护

线上后台是 Decap CMS，登录走 **DecapBridge**（配置见 `source/admin/config.yml`，站点 ID `8f0f951c-346f-401d-ad2b-c39dc10f739e`）。

常见故障与处理：

- 页面提示 `site administrator to reissue the Git Gateway token`：DecapBridge 里存的 GitHub 令牌失效。
  1. GitHub → Settings → Developer settings → Personal access tokens 生成新令牌（Fine-grained，选中本仓库，`Contents` 与 `Pull requests` 设为 Read and write，期限选 No expiration）
  2. <https://decapbridge.com> → My Sites → **Manage site** → **Settings** → 清空 `Github access token` → 粘贴新令牌 → Save
  3. 回 `/admin` 强刷后重新登录
- 页面能开但登录后空白/无限跳转：多半同样是令牌问题，或浏览器缓存了旧的 PKCE 状态，先强刷再试
- 站点在 DecapBridge 被删除：新建站点绑定仓库，拿到新 Site ID 后替换 `config.yml` 里 `auth_endpoint` / `auth_token_endpoint` 的 ID

## 13. 本地后台（不依赖 DecapBridge）

需要改文章又不想折腾线上登录时：

1. 双击仓库根目录 `启动本地后台.bat`
2. 它会开两个窗口：`npx decap-server`（8081）与 `npm run dev`（4000），并自动打开 `http://localhost:4000/admin/`
3. 点「登录」直接进入（配置里 `local_backend: true`）
4. 编辑保存写的是本地文件；改完关窗口，让 agent 按正常流程提交推送

注意：本地后台的两个窗口不能关，关了会断开。

- **c2s 素材位置**（2026-11-15）：谱面不在平铺的 `music` 目录（那里只有 MusicSort.xml），而在 `music\musicXXXX\` 子目录里，例如 `HDD\bin\option\A001\music\music0242\0242_00.c2s`；日服根目录多一层 `HDD`。找素材要递归搜。


### 10.10 WORLD'S END 按谱面拆行

- `chuni_we.json` 有 `songs`（按曲名，兼容旧页面）与 `byId`（按 musicId，一谱一条）两套索引。
- 列表数据生成时，同一曲名有多张 WE 谱会拆成多行，每行带 `wid`（musicId）、`we:[星数]`、`weAttr`，星数与属性都取自该谱面自己的 `Music.xml`（`starDifType` → ☆ = ceil(n/2)，`worldsEndTagName` → 属性）。
- 只有开启「WORLD'S END」开关时这些行才出现；默认列表不受影响。
- 同一曲名如果有「WE 专属条目」，WE 行只挂在它上面，避免和普通谱条目重复；拆行时按 `曲名|wid` 去重。
- 2026-11-15 状态：`byId` 292 条，列表挂上 284 条（8 条在站内没有对应条目），全库行数 2152 → 2278。


### 10.11 难度筛选会隐藏整首

- 只勾部分难度（例如只勾 ULTIMA）时，没有该难度的曲目会直接从列表里隐藏，而不是留一行灰色定数。
- 实现位置：`themes/argon/layout/chuni-list.ejs` 的 `filtered()`，判断 `state.designerDiff` 长度 1–4 时，要求 `r.sh` 里存在对应难度。
- 合作 / 单独模式不受这条影响（它们有自己的可见谱判定），默认五档全选时也不受影响。
- 2026-11-16 实测：默认 1689 首，只勾 MASTER 仍 1689（每首都有 M），只勾 ULTIMA 为 113 首。


### 10.12 首页入口与页面外壳

2026-11-16 调整后，站点入口的层级和外壳约定：

- 首页工具站横幅（`themes/argon/layout/home.ejs` 的 `.tool-banner`）只放一行标题「中二节奏工具站」+ 副标题「中二节奏wiki整理」，前面带一个白点；点击进入落地页。
- 导航链路：首页横幅 → `/categories/中二节奏/`（`chuni-landing.ejs`）→ 落地页「进入曲目导览」→ `/chuni/` 列表。落地页左上角有「← 返回首页」，列表页有「← 返回 中二节奏」。
- 页脚已整条移除（`themes/argon/layout/footer.ejs` 不再输出 `<footer>`），内容区由 `#primary { padding-bottom: 36px }` 留底部空隙。
- 文章列表卡片整块可点：`source/assets/js/card-click.js`（在 `source/_data/argon.yml` 的 `custom_html_foot` 里引入），点卡片任意位置进文章，点标签/按钮/选中文字时不拦截。
- 首页「全部分类 →」入口已删除；分类入口走各板块卡片。


### 10.13 改分类板块名，要连文章一起改

后台（DecapBridge / CMS）能改的是 `source/_data/categories.yml`，它只决定首页板块卡片显示什么名字、顺序、描述和子分类样式；文章自己的分类写在每篇 front matter 的 `categories` 里。

只改前者会出现：

- 首页多出一张「0 篇 / 还没有内容」的空板块（新名字，配不上任何文章）
- 同时原来的真分类又冒出一张卡片（旧名字，文章还挂在那儿）

2026-11-16 就这么踩了一次：把「谱面记录」改成「个人谱面存档记录」、把「杂谈」改成「杂谈，文章」后，首页同时出现四张卡。修法是把 80 篇文章的 `- 谱面记录` 改成 `- 个人谱面存档记录`、那篇杂谈的 `categories: 杂谈` 改成 `categories: 杂谈，文章`，重新构建后板块和计数才对齐。

改名的副作用：分类页 URL 跟着变（`/categories/个人谱面存档记录/`），旧链接会 404；`aliases` 字段目前没有代码在用，不要指望它做跳转。


### 10.14 封面图下半段的淡出

问题：封面图和下面内容板块重叠是主题原本的设计，但图片下沿直接怼在深色背景上，两侧露出来的图会像一条突兀的色带。

做法：在 `source/assets/css/baobao.css` 给 `#banner::after` 加一层从透明到页面底色的渐变。

- 亮色：白底 `#f4f5f7`，力度小一些（35% 处 0.16、74% 处 0.46）
- 暗色：`#303030`，力度大一些（30% 处 0.32、70% 处 0.78）
- AMOLED 暗色：`#151515` 单独一套

渐变高度取 banner 的 50%，正好从标题下方开始，不会糊到标题。

试过把 `#content` 的 `margin-top` 从 `-30vh` 改成 `-25px`（让内容从封面底边开始、完全不重叠），版式会变，用户觉得不如原来好看，已回退，保留「内容压在封面上 + 底部淡出」的方案。

### 10.15 WORLD'S END 的删除标记按服务器分开

两服存活的 WE 谱并不一致，所以 WE 行不能只看曲目本身是否下架。

- 数据：`source/_data/chuni_we.json` 的 `byId` 每条 WE 谱记录都带 `delJP` / `delCN`（1 = 该服已删）。
- 日服存活来源（2026-11-16 改）：以 wiki 的 WORLD'S END 页面为准，页面列出 = 日服当前可玩。**表格的灰色底纹只是配色，不代表删除**，要一起算存活。抓取用 `tools/data/sync_we_from_wiki.mjs`，再用 `tools/data/sync_we_alive_jp.mjs --write` 写回 `delJP`；同曲多张 WE 谱按「属性一致 > 星数一致」匹配。
- 国服存活来源：落雪（lxns）歌曲列表里 `difficulty=5` 的 musicId，用的是 2026-11-12 的本地快照 `_tmp/lxns-songs.json`。
- UI：`themes/argon/layout/chuni-list.ejs` 的 `weDeleted(r)` 按 `state.version` 取对应字段，`rowDeleted(r)` 统一给筛选用；WE-only 伪条目没有按谱拆出来的 id 时，退回曲目级的 `rm` / `cnrm`。
- 行为：勾上 WORLD'S END 后，「不显示删除曲」默认只列该服仍存活的 WE 谱；「仅显示删除曲」只列该服已删的 WE 谱，行内带「删除曲」标签。
- 伪条目（Love & Justice、九龍メタルゾネス、luminoid love PART2、Flap&Clap、ヤババイナ、黒塗り世界宛て書簡、熱異常、]-[|/34<#!）在 `chuni_we.json` 的 `pseudo` 里按服务器记存活：wiki 列出的 6 条日服算活，Love & Justice 与 ]-[|/34<#! 两服都删；国服只有九龍メタルゾネス 还活着。
- 实测（2026-11-16）：WE 行 292，日服存活 82（byId 76 + 伪条目 6），已删 210；国服视角存活 53。

### 10.16 占位符谱师按 c2s 补

详情表里谱面作者显示 `/` 或 `-`，说明站内这份只是占位符，不代表真的没有作者。先从本地谱面文件读 `CREATOR` 原文再回填，别照着别的难度猜。

例：Melodiniq（id 2999）的 EXPERT/MASTER 在 chuni.json 里是 `/`，c2s 的 `CREATOR` 是 `Memoir of "AdministratoR"`，和 ULTIMA 一致，已回填。


### 10.17 国服模式按「这张谱国服有没有」来筛

国服不是简单地把日服曲库整体搬过来：有的歌国服只有 WE 谱、没有常规谱（例如 Garakuta Doll Play (sasakure.UK clutter remix)），所以不能只按曲目级 `cn` 标记判断。

数据：`source/_data/chuni_cn_diffs.json`，用落雪快照按 musicId 对应曲名，记每首歌国服实际有哪些常规难度（b/a/e/m/u）。

- 生成器给列表行加 `cd` 字段
- 列表页 `visibleKeys` 在国服模式只保留 `cd` 里的难度，其余显示为空；没有任何国服常规难度的行直接隐藏
- WE 行不受这套限制，仍按 `weDelCN` 判定存活
- 实测：国服默认 1413 首、国服 + WORLD'S END 53 行



国服删除曲的两个补丁（2026-11-16）：

- `chuni_cn_removed.json` 的 matched 里 id 有些是曲名、有些是「(WE) 曲名」，只按 id 匹配会漏掉已经在日服删除、只存在于 `chuni_removed_songs.json` 里的曲；生成器改成 id 或曲名任一命中都算。国服「仅显示删除曲」从 14 行恢复到 67 行。
- 国服 `cd` 遮罩对「已删除」的行豁免：删除曲不在落雪当前快照里，如果照样按 `cd` 过滤会被当成国服没有，整行隐藏。

### 10.18 落地页手机端的排版

`/categories/中二节奏/` 的落地页原本是 flex 横排（文字 + 右侧 CHUNITHM 水印），手机上水印不换行，把文字挤成三四个字就折行，按钮也被压成圆形。

处理：`source/assets/css/baobao.css` 在 `max-width: 640px` 下把 `.chuni-landing-top` 改成纵向排列、水印缩小并靠右下、标题 21px、正文不限宽、按钮 `white-space: nowrap`。桌面端不变。


### 10.19 谱师匹配只覆盖 E/M/U 的坑

`chuni-list.ejs` 里 `matcher()` 原来硬编码遍历 `['e','m','u']`，所以选了谱师之后，黄谱（ADVANCED）和绿谱（BASIC）即使署名对得上也不会亮，标签也不显示。

处理：`matcher()` 和 `countFor()` 的默认难度列表都改成 `['b','a','e','m','u']`，再由 `state.designerDiff` 过滤。实测选 そらいろカリン：默认 515 首，狂命、風呂入るプロファイル 等显示「A そらいろカリン / E そらいろカリン」，单独 513、合作 6。


### 10.20 谱面作者列一律用游戏内原文

详情表「谱面作者」这一列显示 c2s 里的 `CREATOR` 原文，不再用合成/整理的写法。之前把 Verse X 的 MASTER 写成「ぴちネコ × 夕凪アロエ」，已按原文改回 `Thank you for 10 years of CHUNITHM`。

做法：`_tmp/game/c2s-designers-all.json`（键 `<musicId>_<难度序号>`）覆盖 `source/_data/chuni.json` 的 `sheet.designer`，本轮改动 3391 格、其中 3240 格是原本的 `-` 占位（主要是 BASIC/ADVANCED），重跑 `tools/build_designers_merged.mjs` 重建索引。

效果：B.B.K.K.B.K.K. 的 B/A 显示 ロシェ＠ペンギン / Jack；未知谱面从 248 降到 152。组合写法的成员解释仍以括号附在原文后面（如 `Ataraxia vs Ragnarok（Ataraxia × Ragnarok）`），不替换原文。


### 10.21 谱面预览默认最高难度、其余按需加载

歌曲页的谱面预览原本默认选第一个难度（BASIC），进页面时还会在空闲时把所有难度都预加载一遍。用户觉得应该反过来：默认显示最高难度，其他难度等切换再加载。

改法（`themes/argon/layout/chuni-song.ejs`）：

- 模板里算 `defaultIdx`：按 `diffRank = { basic:0, advanced:1, expert:2, master:3, ultima:4 }` 取最大的那个，作为 `active` 标签、初始 `img.src` 与放大链接
- 删掉页面底部那段 `requestIdleCallback` 全量预加载脚本
- 切难度时的点击逻辑保持原样：把 `img.src` / `link.href` 换成该难度的 URL，浏览器此时才请求

实测 Verse X：进页面只请求 `2949_03.webp`（MASTER），点 EXPERT 才请求 `2949_02.webp`；点 BASIC 同理。


### 10.22 谱面存档帖：隐藏与链接

谱面存档（`source/_posts/osu-*.md`）的 `map.set_id` 必须是 **beatmapset id**，不是 beatmap id。写错会同时错封面和「谱面链接」，表现为卡片封面 404、点开跳到不存在的谱面集。

排查方法：访问 `https://osu.ppy.sh/beatmaps/<beatmap_id>`，页面会 301 到 `/beatmapsets/<set_id>#mania/<beatmap_id>`，跳转后的数字才是 set_id。

隐藏某张谱：在 front matter 加 `published: false`，Hexo 不生成该文章（分类网格与详情页都消失）。要恢复改成 `true` 或删掉这一行。

不是本人制作的谱面直接删文件（`git rm source/_posts/osu-*.md`），别用发布开关留着。2026-11-16 的 OVER THE SKY（osu-2316400）就是这种情况：一度以为是 set_id 写错，用户指出不是他的谱，整篇删掉了。

### 10.23 列表里的 BPM 显示 ?

WE 拆出来的行会从「WE 专属条目」复制字段，而专属条目本身没有 BPM，所以副标题会显示「BPM ?」，但点进详情页其实有 BPM（详情页读的是 wiki 那套数据）。

补法（都在 `themes/argon/scripts/chuni-guide.js`）：

1. `bpmByTitle`：同一曲名如果有普通条目且有真实 BPM，WE 行直接借用；
2. `wikiBpmByTitle`：从 `chuni_extra` 每条 `wiki_info['BPM']` 建表，按 `normTitle` 兜底——这和详情页「曲目信息」同源；
3. `compactSplit` 末尾统一补一遍，先查 1 再查 2。

结果：列表缺 BPM 的行从 153 降到 8。剩下 8 行是 WE 专属、详情页也没有 BPM 的（九龍メタルゾネス、ふたりのスタートボタン、Amusing Flavor、三个「3D サウンド」系列、なるがちゃん…、ラストバトル），保持「?」。

### 10.24 标签功能已移除

用户觉得标签用不上，整套 UI 拆掉：

- `themes/argon/layout/sidebar.ejs`：删掉侧栏「标签」计数项和 `#blog_tags` 弹窗；
- `themes/argon/layout/_partial/content-article.ejs`、`content-preview.ejs`：删掉文章底部与卡片里的标签徽章；
- 卸载 `hexo-generator-tag`（`npm uninstall hexo-generator-tag`），`public/tags/` 不再生成，旧 `/tags/...` 链接变 404。

文章 front matter 里的 `tags` 字段保留不删，只是不再渲染；以后想恢复，重新装插件并把上面几段加回去即可。

### 10.25 内容纠错与评论区已移除

用户跟人讨论后确认不需要（2026-11-16）：

- 删掉 `themes/argon/layout/_partial/feedback.ejs` 与 `_comment/giscus.ejs`；
- `_partial/article-bottom.ejs` 去掉 giscus 的 feedback 引用，`chuni-song.ejs` 去掉整个 `chuni-comment-section` 区块；
- `header.ejs` 删掉「评论」悬浮按钮（`#fabtn_go_to_comment`），本来 `fab_show_gotocomment_button` 就是 false；
- `source/_data/argon.yml` 摘掉 custom_html_foot 里同步 giscus 主题的那段脚本，`giscus.enable` / `giscus.song_enable` 都设为 false。

giscus 仓库里的历史 discussion 没删，只是页面不再加载；以后要恢复，把文件与引用加回来、把 enable 打开即可。

### 10.26 缺 musicId 的 10 首暂时隐藏

日服新曲里有 10 首还没拿到 musicId / c2s 信息，谱师、版本、BPM 都不全，先不对外显示：

P-KATSU、天天天国地獄国 (feat. ななひら & P丸様。)、さっきゅんライト（2025）、物凄い狂っとるフランちゃんが物凄いうた、ふたりのスタートボタン、Amusing Flavor、ぴるぐライド!、Dark Falchion、Metaverse Do Be Like This、HYPER SAMPLER

做法：在 `source/_data/chuni.json` 对应条目加 `"hidden": true`，生成器 `themes/argon/scripts/chuni-guide.js` 里 `allSongs.filter(s => !s.hidden)`，列表行、单曲页、JSON 全部不出现。列表从 2278 行变 2268 行。

等 c2s / Music.xml 到手、补齐 `chuni_ids.json` 后，把 `hidden` 字段删掉（或设 false）再构建即可恢复。

### 10.27 定数以 Music.xml 的 level+levelDecimal 为准

用户核 SAN値直葬 紫谱时发现站内写 15.0。查本地 Mate 的 `Music.xml`，MASTER 是 `<level>15</level><levelDecimal>10</levelDecimal>`，即 15.1。

顺手把全库和有 XML 的曲目对了一遍，只有 4 首新曲的 6 格不符（都是之前缺 XML 时按等级猜的）：

- 雑魚 MASTER 13.0 → 13.1
- SAN値直葬 MASTER 15.0 → 15.1
- コンクエスト・チャレンジ EXPERT 11.0 → 11.3、MASTER 14.5 → 14.7
- ハイボルテージガール EXPERT 11.5 → 11.9、MASTER 14.0 → 14.1

等级（15 / 14+ / 11+ 等）没变。以后补新曲定数，优先从 `Music.xml` 的 `level` + `levelDecimal` 取，别再按等级上限猜。


### 10.28 补 wiki 介绍与清理抓取残留

2026-11-16 扫 `chuni_extra.json`，按 id / 曲名 / `(WE) 曲名` / `REMOVED:曲名` 四种键一起找，实际只缺 11 首：

- 现役 5 首（都是 WE-only）：Title、GEMINI -M-、Starlight Disco、コーチンズカップ・クラシック、九龍メタルゾネス
- 删除曲 6 首：なるがちゃん…、两个「3D サウンド」、「ゆっくり実況」、ラストバトル、WORLD'S END（セブンスシスターズ 那首）

抓取坑：`fetch` 直接请求 wikiwiki.jp 会拿到 Cloudflare 的 403，puppeteer 打开同一个 URL 可以正常过检，所以批量抓介绍统一走 puppeteer，不要在脚本里用 http 抓。

补法：现役 WE 曲的页面 key 是 `(WE) 曲名`，不是数字 id；删除曲用 `REMOVED:曲名` + 曲名双键。介绍写 `wiki_comment`（日文）与 `wiki_comment_zh`（中文）两个字段。WORLD'S END 那首 wiki 没有独立页面，用 RemyWiki 的 trivia 写了简短介绍，并在文中注明日本版限定。

另外清掉抓取残留：`情報 Font Awesome fontawesome.com -->` 这类前缀在 1788 个字段里都出现过（有的在正文中间、重复多次），统一用正则删除后再压缩多余空白，构建后单曲页已无残留（0 页命中）。


### 10.29 从 wiki 原文补的两块信息（2026-11-16）

按用户勾选，从 `chuni_extra.json` 的 wiki 原文里补了两类：

1. **制作名单**：`tools/data/build_wiki_meta.mjs` 从 `wiki_jp` 抽 `作詞/作曲/編曲/歌唱/使用VOCALOID/吉他…` 行，写进 `source/_data/chuni_credits.json`（830 首），曲目页在「介绍」上方渲染成 `制作名单` 列表。
2. **追加 / 配信日期**：只在「解锁方式」缺日期时补，写进 `source/_data/chuni_periods.json`（72 首），曲目信息表多一行「追加 / 配信」。

对照报告：`tools/reports/build_wiki_crosscheck.mjs` 对比 `wiki_jp` 的「譜面作者 / 譜面定数」与站内数据（游戏 c2s 原文 / 定数），产出 `_tmp/reports/wiki-author-diff.tsv`、`wiki-const-diff.tsv`；去掉 @/＠、空格、with 这类写法差异后，谱面作者剩 62 处差异、6 处可补空，定数 12 处差异（集中在 10 首缺游戏数据的新曲）。wiki 原文本身有截断（末尾带 …），报告里标了「疑似截断」。


去重：曲目页渲染时，日文介绍里与「制作名单」逐行相同的署名行会被过滤掉（`chuni-song.ejs` 里按 NFKC + 去空格 + 冒号统一后比对），中文翻译块保留原样。这样署名只出现一次，列表在有名单的曲目上方。实测千本桜介绍只剩正文，39 的 キーボード/シンセ 这类未进名单的行仍在。


定数差异复核（2026-11-16）：`地獄の端にて君を待つ` 查 Mate HDD 的 `HDD\data\A000\music\music0662\Music.xml`，MASTER 为 `<level>13</level><levelDecimal>30</levelDecimal>` = 13.30，与站内一致；wiki 的 13.20 是旧值，不采用。`Metaverse Do Be Like This` 在 Mate 全盘 Music.xml 里查无（属于缺 XML 的 10 首新曲，站内已隐藏），wiki 给 EXP 13.60 / MAS 14.90，站内现有 13.50 / 14.50 无游戏文件可核，暂不修改。


2026-11-16 补记：用户决定「隐藏的 10 首新曲先用 wiki 的定数」，已把 `chuni.json` 里这些隐藏条目的 `internalValue` 改成 wiki 值（9 首 11 格：P-KATSU、さっきゅんライト（2025）、物凄い狂っとるフランちゃん、Amusing Flavor、ぴるぐライド!、Dark Falchion、Metaverse Do Be Like This、HYPER SAMPLER、天天天国地獄国）。等级标签（如 14+ / 15）未动；这些曲仍隐藏，站内暂不显示。`地獄の端にて君を待つ` 不在隐藏组，仍以 Mate 的 13.30 为准。


### 10.30 手机端：定数 chip 行距与谱师面板不弹键盘

- 定数 chip 行在手机上 `margin-top: 18px; padding-top: 5px; padding-bottom: 6px`，给点亮态的 `outline` 留出空间，不再贴着上面的工具栏。
- 谱师面板打开时原来会 `focus()` 搜索框，手机上会直接弹键盘；改成只在 `(hover: hover) and (pointer: fine)` 的设备上聚焦，触屏不聚焦（桌面行为不变）。改在 `themes/argon/layout/chuni-list.ejs` 的 `openDesignerPanel`。


### 10.31 称号条件的译法约定

用户规则（2026-11-18）：难度名与评级名保留原文，不翻译。

- 难度：BASIC / ADVANCED / EXPERT / MASTER / ULTIMA
- 评级与状态：ALL JUSTICE / FULL CHAIN / FULL COMBO / RANK S / SS / SSS

中文只译动作和条件部分，例如：

- `MASTER以下全て/プレイ` → `MASTER 及以下全谱面/游玩`
- `MASTER以下全て/ ALL JUSTICE 達成` → `MASTER 及以下全谱面达成 ALL JUSTICE`
- `MASTER /RANK SSS達成` → `MASTER 达成 RANK SSS`
- `2人以上で店内マッチング/FULL CHAIN達成` → `2 人以上店内匹配/达成 FULL CHAIN`

实现：一次性脚本读 `source/_data/chuni_extra.json` 的 `titles`（日文）与 `titles_zh`，先按完整日文条件映射到规范译名，再对剩余条目做术语替换（大师→MASTER、正义→ALL JUSTICE 等）；本轮共改 893 条。后续用户再给的译法意见，直接改这张映射表并重跑即可。


### 10.32 译文里「」包的日文词，先查出处再决定译不译

用户规则（2026-11-19）：中文译文里引号内的日文词，去找出处；能确定含义的翻译，专有名词（曲名、活动名、角色全名等）按中文常用译名处理，查不到或本来就不该译的保留原文。

例子：`恋せよ乙女！` 的 ND 名义「ちゃろー☆ミニミライト」——

- `因幡めぐる` 是《サノバウィッチ》的角色，中文常用译名「因幡巡」
- `ちゃろー☆` 是该角色台词，由意大利语「チャオ（ciao）」和英语「ハロー（hello）」合成的问候语，译作「恰罗～☆」
- `チャオ` → `Ciao（你好）`，`ハロー` → `Hello（你好）`

落地方式：术语表 `source/_data/chuni_term_glossary.json`（jp/zh/all 三个字段），脚本只替换中文译文（origins_zh、wiki_comment_zh、titles_zh）里「」内与整段的匹配项；本轮 19 个词、命中 61 处。


第二批（2026-11-19，查资料确认后）：

- `maimai でらっくす` → 舞萌DX
- `第四回天下一音ゲ祭` / `第五回天下一音ゲ祭` → 第四届 / 第五届天下一音游祭
- `グルーヴコースター` → 音炫轨道（维基：又名炫音轨迹、音炫轨道）
- `#コンパス #2コラボイベント` → 战斗天赋解析系统 第2弹联动活动
- `#コンパス联动活动` → 战斗天赋解析系统联动活动
- `温泉むすめ联动活动` → 温泉娘联动活动
- `聖剣ミストルティン` → 圣剑米斯特汀
- `メトロポリスちほー3` / `メトロポリスちほー` → 大都会区域3 / 大都会区域
- `( ﾟ∀ﾟ)o彡゜えーりん！ えーりん！` → `( ﾟ∀ﾟ)o彡゜永琳！永琳！`
- `速いぜ快特` → 快特真快
- `音ゲー戦士シグナリオン` → 音游战士西格纳利昂

本轮再命中 67 处（累计 128 处）。谱师名义、活动自造词、曲名等专有名词仍保留原文。


第三批（2026-11-19，按「能确定才译」过滤）：

- `カゲロウプロジェクト` → 阳炎计划
- `太鼓の達人` → 太鼓达人
- `天界ちほー2` → 天界区域2（maimai 的 ちほー 即「区域」）
- `WORLD'S ENDへようこそ♪` → 欢迎来到 WORLD'S END♪
- `驚きの白さ` → 惊人的白（洗剂广告梗）
- `外出た瞬間 終わったわ` → 出门的瞬间就完蛋了
- `ミスした瞬間終わったわ` → 失误的瞬间就完蛋了
- `そこに無ければ無いですね` → 那儿没有就是没有呢
- `エゴイスト` → 利己主义者
- `我ら新たなる帝国華撃団` → 我们全新的帝国华击团
- `ナイスバディの大人のお姉さん` → 身材超棒的大姐姐
- `ゆったり系アンセムトランス` → 舒缓系圣歌 Trance

本轮命中 34 处（累计 162 处），术语表 44 条。

保留原文的判断依据：谱师/乐队名义（`譜面ボーイズからの挑戦状`、`おもしろ三国志`、`パカラー`）、曲名与活动专名（`BLACK ROSE～分解探偵アウル～`、`わくわくミミニャミ探検隊`）、依赖日语发音的梗（`うまだっち`、`ダァシェリエス`）。


第四批（2026-11-19，扫到没有可稳定翻译的为止）：

- `第三回天下一音ゲ祭` → 第三届天下一音游祭
- `天界ちほー` / `天界ちほー3` / `天界ちほー5` → 天界区域 / 天界区域3 / 天界区域5
- `メトロポリスちほー4` → 大都会区域4
- `maimai でらっくす Splash PLUS` / `UNiVERSE PLUS` / `maimaiでらっくす UNiVERSE` → 舞萌DX Splash PLUS / 舞萌DX UNiVERSE PLUS / 舞萌DX UNiVERSE
- `カゲロウプロジェクト联动活动` → 阳炎计划联动活动
- `PHANTASY STAR ONLINE 2コラボイベント` → 梦幻之星在线2联动活动
- `三倍アイスクリーム` → 三倍冰淇淋
- `禁断の果実` → 禁果
- `煉獄の覇者` → 炼狱的霸者
- `誰よ、こんな難しいの作った奴は！` → 谁啊，把这么难的东西做出来的人！
- `我は煉獄の覇者。……我が炎は、未来を焼き尽くす` → 我乃炼狱的霸者。……吾之火焰，将燃尽未来
- `俺達と出会えたってことは君も時を越えれるんだね…` → 既然能和我们相遇，说明你也能穿越时空呢…
- `蟹からの挑戦状` / `～からの挑戦状` → 来自螃蟹的挑战书 / ～的挑战书
- `インド人を右に` / `ハンドルを右に` → 印度人在右边 / 方向盘向右

本轮命中 41 处（含带空格的写法 8 处），术语表 66 条。扫描结论：剩余 2400 多个「」日文词基本都是曲名、活动专名、谱师/乐队名义、自造梗与歌词原文，没有能稳定翻译的了，停止。


第五批（2026-11-19，用户放宽：ND 名义解释里的曲名、活动名、名义、梗也尝试翻）：

- 名义类：谱面男孩们的挑战书、帕卡拉（PakaPaka Passion 玩家）、有趣三国志、有趣洛舍、洛舍回企鹅、中二谱面男孩、中二企鹅（上级）、蔷薇 Trance、纳尤坦星人、俄罗斯黑猫、自由猫列车222型（开往大鸟居）、Revo@呆呆老公
- 曲名/梗类：逆风/横风/痛风大背头、强风 ALL JUSTICE、出门瞬间洛舍企鹅、猫啪嗒、乌马达奇、已经看不见伊壁鸠鲁的分割了、刃长两亿几厘米、几厘米刃长的不信任感～、拼死阻止！有趣洛舍、咚跳、无仁义之战、太危险的伴舞们、我可是忍者、是不是有点不妙？、沙漠的月光、沙漠的甩指女孩♡、沙漠的狩猎女孩♡、马卡姆的猎人、目隐团、目隐完成、遮蔽完成、崩坏世界的尽头、带给常世的真奇波动、表里 Lovers、直达月亮的 S 氏之烟、直达月亮的不死之烟、将我破坏并侵蚀、蓬莱人的形态、散会、连打——！打出 AJ 向朋友炫耀吧！、白丸 AA 生成器、崇拜吧！、崇拜♡奉拜 EDIT、喜欢☆旋律 EDIT、惊人的蓝
- 只改 `origins_zh`（ND 名义解释），不动称号条件与介绍正文；本轮命中 171 处，术语表 132 条。
- 修了上一批误替换造成的半截句：`なんだろう……レベルが増えてる……って谁啊…` 之类恢复成完整意译。


第六批（2026-11-19，继续按松口径扫 ND 名义解释的低频词）：

- 健身/肌肉梗：肌肉会解决一切、对结果做出承诺！效果翻倍的肌肉提升术、好，侧胸展示——！、洛舍@托你的福腹肌裂了、多亏了你谱面裂了
- 动画与作品名：幸运☆星、偶像活动工程师、农业联合体的危机！、特雷森学园、中二学园 凤凰红
- 台词与空耳：恭喜、别管那个了，打棒球吧！、脑袋里有炸弹！、你们！竟敢做这种〇〇谱面！、可别死了啊，彼此都是、做好觉悟吧！！、真够蠢的、好不妙啊！、马儿跳 马儿跳
- 谐音与自造词：杂鱼柠檬怪、杂鱼潘多拉盒、潘多拉魔盒、空断超人中二兹马制作委员会、猩猩莱泽制作委员会、切开空间的新感觉音游、刃长两亿几厘米、音速刺猬、狗狗握寿司、暖呼呼握饭、握寿司
- 其他：坐各站停车去旅行、动物派对、最轻松的敌人、酱汁…、把歌词文件拖到这里、请我吃冰、会察言观色的程度的能力、一握然后轰、六次元马达 vs Moon Strix 等

本轮命中 228 处、新增 114 个词条（术语表 247 条）。注：部分条目所属曲目已删除或在列表外，数据已改但页面上看不到，属正常。


### 10.33 c2s 的 T_JUDGE 物量与称号行崩溃（2026-11-20）

- c2s 文件末尾有 `T_JUDGE_TAP/HLD/SLD/AIR/FLK/ALL` 段，就是机台统计的物量，比按行数点音符可靠（slide 链、air 链的计法不同）。扫描 `D:\XVX\HDD` 与 Mate 的 `data/A000`、`bin/option/*`，8336 张谱能读到该段。
- 与站内 6908 张已有物量比对：按 T_JUDGE 直接取字段后，43 张有差异（部分只是 slide/air ±1 的归类口径；大的如《投影》advanced 356→700、Inpaqq expert 1516→1491、sølips advanced 1201→1205；《偏愛》expert 的 tap/hold 原本写反）。用户拍板「以 c2s 为准」，已全部覆盖；注意 T_JUDGE_TAP 已含 CHR、T_JUDGE_AIR 已含 AHD，不要再相加。
- 补了 4 张真的空的：風呂入るプロファイル 的 B/A/E/M（469/975/1055/1777）。
- 修了一个更严重的问题：`chuni-song.ejs` 的称号表格假设 `titlesZh` 每行都是数组，遇到字符串行就 `r.forEach is not a function`，Hexo 仍写出 0 字节文件，导致 932 个曲目页是空的。模板改成 `(Array.isArray(r) ? r : [String(r)])`，并给 `titleKinds` 加空值保护；重建后 0 错误、0 空页。


### 10.34 Mate 新包导入流程（2026-12-23）

新曲包到位后按这个顺序走：

1. 重扫 `tools/fetch/scan_music_xml.mjs` → `_tmp/game/music-xml.json`；与站点 1855 首 + 删除曲 297 对账，找出「站内无此曲」和「旧的 10 首 hidden 现在有 XML 了」。
2. 扫这些 id 的 c2s：新写 `_tmp/scan_target_c2s.py` → `_tmp/target-c2s.json`（每条带 CREATOR、T_JUDGE、path）。物量公式：`tap=TAP+CHR, hold=HLD, slide=SLD, air=AIR+AHD, flick=FLK, total=ALL`；定数用 XML level+levelDecimal（levelDecimal≥50 加 `+`）；bpm 用 c2s 的 `BPM_DEF` 首值。
3. `_tmp/import_mate_new.py`：把 hidden 曲补齐（删 hidden、version=Mate、release、bpm、定数、c2s 谱师与物量），新增曲按同结构追加；封面 DDS→webp 存 `source/assets/img/chuni-new/`，`chuni_ids.json` 补 title→musicId。
4. `source/assets/data/designers.json` 的 `songs` 键按 NFKC 归一后的标题写；**已有记录也要整条覆盖**（只补缺失键的话，旧记录里缺的 b/a 会导致 kn=0）。新 c2s 署名查 `chuni_designer_alias.json` 得到 who；who 既不在 designers 也不在 loose 的，追加到 loose（页面「其他名义」与筛选）。
5. 预览：用 Marisa 前端 vite 5199 + puppeteer 截图（同 `tools/previews/render_new_previews.mjs` 的渲染段），不走 Release 时直接把 webp 写到 `source/assets/chuni/preview/<musicId>_<diffIdx>.webp`；生成器会优先用 `chuni_previews.json`，没有则回退本地文件。本次 19 首 77 张全在本地，`_tmp/render_local_previews.mjs`。
6. `npm run clean && npm run build`，核对 `public/chuni-songs.json` 行数（本次 2268→2287，hidden 0）、新曲页面的 preview img 路径、designers 的 kn 标志。本次新增 3018/3076/3077/3078/3080–3084 共 9 首，解除隐藏 3065/3066/3067/3068/3070/3071/3072/3073/3074/3075 共 10 首。

新曲没有 wiki 介绍（chuni_extra 只有 P-KATSU），介绍区为空。

### 10.35 Mate PLUS（v2 2.55，2026-12-10）版本更新（2026-12-27）

- 资源 `D:\matep\SDHD` 是部分包：data 1668 首 + `bin\option\A001` 120 首可读（1668+120=1788 id）。站内 1864 首里有 26 个 id 不在 dump，不能据此删曲；A002–A010 全空。
- 新版本 30 首 = 27 首普通新曲（3096,3097,3099,3100,3101,3102,3103,3104,3105,3106,3107,3108,3109,3110,3111,3112,3114,3115,3116,3119,3120,3121,3122,3131,3187,3188,3195）+ 3 首 WE（8336 ウニ / 8337 ハイファイ☆デイズ / 8338 玩具狂奏曲 -終焉-，进 `chuni_we.byId`，不进 chuni.json）。版本表追加 `{key:'Mate PLUS', abbr:'Mate+', release:'2026-12-10'}`；`updated` 改 2026-12-10。
- 定数：以 `_tmp/matep-const-real.txt` 为准（76 处数值变化、0 处丢谱面）；`internal`/`internalValue`/`level` 一起改。`level` 要用 XML 的 `level` + `dec≥50` 的 `+` 重算，不能拿 scanner 的裸数字直接比。
- c2s：`_tmp/matep-c2s.json` 共 112 张（27 首 std + 3115 的 ULTIMA + 3 张 WE）。物量公式同 10.34；BPM 用 `BPM_DEF` 首值取整。
- 新曲谱师：`Vs.じゃこレモン→じゃこレモン`、`救済のじゃこレモン→じゃこレモン`、`サファ太@maimaiは人生→サファ太`、`ミストルティン＠ツクヨミ→ミストルティン`、`9番 ライト ミニミ→ミニミライト`、`Jack ＋ イノシカ提灯→Jack × イノシカ提灯` 写进 alias；`Lemon Ave.`/`GOTHIC LEMON` 暂不归并，进 loose；WE 的 8336/8337 按原文进 loose，不写 songs（没有普通谱）。
- 数据文件：新 27 首 `id` 是曲名（同站内约定），`chuni_ids.json[title]=id`；designers.json `songs` 键用 NFKC 小写；`chuni_we.byId` 加 3 条（delJP 0，delCN 1 暂定——国服数据里没有，后续再核）；封面 DDS→`source/assets/img/chuni-new/<md5(title)[:10]>.webp`。
- 预览：`_tmp/render_matep_previews.mjs`（Marisa vite 5199 + puppeteer，写入 `source/assets/chuni/preview/<id>_<diff>.webp`）；本次 112 张全部生成（可 env `PORT/FROM/TO` 切片并行，别开 3 个以上 vite 否则可能挂）。本地 fallback 先生效，之后补 `chuni_previews.json` manifest 时再对齐。
- 构建：`npm run clean && npm run build` → 3285 files（labels/loose/预览 全部加完后的最终数），`public/chuni-songs.json` 2317 行（2287 → 2317，+30）。新曲 CN 侧 `chuni_cn_diffs` 无记录，`regions.intl=false`。
- 未做/待办：新 30 首 wiki 介绍还没补（等有空再抓）；WE 8336/8337/8338 的国服存活状态待落雪快照核。

# 上游术语库与词典：来源清单与更新流程

本文件记录 `mc-mod-translate` 内置术语库的全部上游来源、本地落位、以及**用户主动要求更新时**才执行的流程。

> **不要自动更新**。用户要求了才动，并且动手前先把「变更清单」交给他确认（见 SKILL.md「术语库改动：先确认再落盘」）。

---

## 1. 上游来源

### CFPAOrg/Glossary

- 仓库：<https://github.com/CFPAOrg/Glossary>
- 分支：`main`
- Raw 前缀：`https://raw.githubusercontent.com/CFPAOrg/Glossary/main/`
- 许可：见仓库 LICENSE；术语数据由 CFPA 社区维护

需要同步的文件（12 个，缺一不可）：

| 上游路径 | 本地落位 | 内容 | 规模（2026-11-15） |
|---|---|---|---|
| `Vanilla/terms/terms-v1.tsv` | `raw/cfpa/Vanilla/terms/terms-v1.tsv` | 原版术语表；字段 `en, zh, reason, comment`，`zh` 用 `\|` 分同所指变体 | 736 行 / 13,729 B |
| `Vanilla/terms/qa-rules.tsv` | 同结构 | 官方 QA 规则；字段 `id, key, except_key, en, require, forbid, mode, except_en, comment` | 11 行 / 948 B |
| `Vanilla/terms/terms-version.tsv` | 同结构 | 分版本术语差异 | 30 行 / 3,348 B |
| `Vanilla/terms/special/terms-banner.tsv` | 同结构 | 旗帜纹章术语（key 含 `banner` 才生效） | 45 行 / 2,877 B |
| `Vanilla/terms/special/terms-pottery.tsv` | 同结构 | 陶片术语（key 含 `pottery`） | 72 行 / 4,824 B |
| `Vanilla/terms/special/terms-subtitles.tsv` | 同结构 | 字幕术语（key 含 `subtitles`） | 129 行 / 5,593 B |
| `Vanilla/terms/special/terms-trim.tsv` | 同结构 | 锻造纹饰术语（key 含 `trim`） | 38 行 / 2,041 B |
| `Vanilla/terms/special/terms-tropical_fish.tsv` | 同结构 | 热带鱼变种（key 含 `tropical_fish`） | 36 行 / 2,455 B |
| `Vanilla/latest.tsv` | 同结构 | 原版语言文件 en/zh 对照；字段 `key, en_us, zh_cn, zh_tw, zh_hk, ja_jp` | 8560 行 / 831,793 B |
| `Vanilla/diffs/term-key-filters.json` | 同结构 | 名称域 key 的白/黑名单正则 | 29 行 / 708 B |
| `Mod/模组简体中文翻译指南.tsv` | `raw/cfpa/Mod/...` | 模组通用译名；字段 `Term, Translation, Remark, Source` | 964 行 / 24,570 B |
| `Mod/模组材料简体中文翻译指南.tsv` | 同结构 | 模组材料译名 | 745 行 / 26,505 B |

上游还有 4 个**未导入**的文件（版本间术语变更差异，索引构建器不读，不影响翻译）：

```
Vanilla/diffs/26.1.2-26.2.json
Vanilla/diffs/26.1.2-26.2.terms.json
Vanilla/diffs/26.2-26.3.json
Vanilla/diffs/26.2-26.3.terms.json
```

用户要求对照新旧版本术语变动时再导入。

### Vanilla/terms/STYLE.md（风格规范，仅归档）

上游自 2026-11-21 起把「全局体例」从各分表注释里抽出，成为独立文件 `Vanilla/terms/STYLE.md`（19,591 B / 351 行）。

- 本地落位：`raw/cfpa/Vanilla/terms/STYLE.md`
- **索引构建器不读它**（Markdown，不是术语数据），归档只为写译文时翻查
- 内容：全局体例（品牌专名、数字与计量单位、空格间距、标点符号、命令语法、界面表述）+ 14 个分类小节（基础方块物品、旗帜图案、陶片与盔甲纹饰、药水与药箭、地图、生物群系、实体属性、魔咒、音画作品、音效字幕、统计项、死亡消息、命令反馈、进度、游戏规则与设置、键盘按键）
- 每节带 `<!-- @scope {...} -->` 注释标明适用 key 范围，与术语分表的 scoped 机制同源

> ⚠ 该文件与 `mct.py check` 的 `cjk-space` 规则**存在冲突**：STYLE.md 全局体例写的是「常规中文与英文词、数字、占位符及标点之间**不加空格**」（例 `TNT爆炸已禁用`、`%1$s被%2$s射杀`），
> 只在署名单位（`%1$s 著`、`%s fps`）、带前缀按键名（`AC 后退`）、组合键 `+` 两侧（`Alt + F4`）、斜杠进度（`%s / %s`）保留半角空格。
>
> ~~**2026-11-23 决定：保持现状**——`cjk-space` 仍要求中文与英文字母之间加空格（数字除外）。~~
> **2026-12-01 决定反转**：用户拍板改用 CFPA 新体例——中文与英文词、数字、占位符之间**默认不加空格**，只有组合键 `+`、斜杠进度 `%s / %s`、原文分隔符 `-—•×`、署名 `%1$s 著`、数字后单位串保留半角空格。
> 工具已同步：`cjk_space_hits` 改为报「多打了空格」，新增 `mct.py tight WORK` 批量收紧。全库 47 个工作目录、1181 条已改造并重打包。
> 另注：正文功能键名 CFPA 用 `Shift` 首字母大写，模组里常见 `SHIFT` 全大写，沿用模组原文不强行改。

### VM-Chinese-translate-group/i18n-Dict-Extender

- 仓库：<https://github.com/VM-Chinese-translate-group/i18n-Dict-Extender>
- 数据不在仓库里，在 **GitHub Releases**，每周五自动发布一次
- 最新 release 接口：`https://api.github.com/repos/VM-Chinese-translate-group/i18n-Dict-Extender/releases/latest`
- 取资产 `Dict-Mini.json`：`{"英文": ["译名", ...]}`，列表按该译名在完整词典中的出现次数降序
- 本地落位：`raw/i18n-dict-extender/Dict-Mini.json`（20,170,676 B）
- 另有 `Dict.json`（447 MB）/ `Dict-Sqlite.db`（362 MB）/ `diff.json`，**不要下**，`Dict-Mini.json` 已够用

---

## 2. 本地布局

```
<Base directory>/glossary/
├─ raw/
│  ├─ cfpa/...                        CFPA 原始 TSV，保持上游目录结构
│  └─ i18n-dict-extender/Dict-Mini.json
└─ index/glossary.db                  只读 SQLite 索引（term / memory / qa 三张表）
```

索引由 `mct.py glossary build` 从 `raw/` 生成，**不联网**。表结构：

- `term(en, zh, reason, comment, scope, src)` —— 术语；`scope` 非空表示只在 key 含该 token 时生效
- `memory(en PRIMARY KEY, zh, src)` —— 整串对照；CFPA 原版优先，i18n-dict 补缺
- `qa(id, key, except_key, en, require, forbid, mode, except_en, comment)` —— QA 规则

---

## 3. 更新流程（仅当用户主动要求）

### 3.1 先查有没有更新（不写任何文件）

沙箱内的 python / PowerShell **没有出网能力**，抓取必须走 ego 浏览器的运行器：

```js
// ego_script
const fs = await import('node:fs');
const local = fs.readFileSync('<Base directory>/glossary/raw/cfpa/Vanilla/terms/terms-v1.tsv', 'utf8');
const remote = String(await fetch.server('https://raw.githubusercontent.com/CFPAOrg/Glossary/main/Vanilla/terms/terms-v1.tsv'));
// 比对长度 + 哈希，逐文件输出
```

- 逐个文件比对**长度 + 内容哈希**，不要只看 `Last-Modified`
- Dict-Mini 比对 `releases/latest` 的 `tag_name`（如 `dict-update-2026-11-13-1732`）与本地那份是否同源
- 再用 `https://api.github.com/repos/CFPAOrg/Glossary/git/trees/main?recursive=1` 对比**文件清单**，确认上游没有新增 `terms-<新token>.tsv`

### 3.2 有变化 → 先给变更清单

按 SKILL.md 的格式列出：哪些文件变了、字节数增减、行数增减、新增/删除的术语条数、对 `term`/`memory`/`qa` 表的影响，**等用户确认后再落盘**。

### 3.3 落盘

沙箱对 skill 目录是只读的，`glossary build` 写不进 `index/`，所以分两步：

1. 把新的 raw 文件下载到工作区的临时目录；
2. 在工作区的工具副本上 `mct.py --glossary-home <临时目录> glossary build`，重建索引；
3. 用 `ego_script` 的 `node:fs` 把 `raw/` 和 `index/glossary.db` 拷回 skill 目录；
4. 用 `mct.py glossary stats` 复核三张表的条数，并抽查一条 `glossary lookup`。

### 3.4 不要做的事

- 不要动上次同步记录（见下节），更新完要改
- 不要顺手改 `term` 表里的单条内容——那是另一件事，同样需要先确认
- 不要 `--force` 覆盖用户项目里的 `glossary.json`

---

## 4. 同步记录

| 日期 | CFPA HEAD | Dict-Mini release | term | memory | qa |
|---|---|---|---|---|---|
| 2026-11-15 | `e27df31f1d` | `dict-update-2026-11-13-1732` | 2755 | 405033 | 10 |
| 2026-11-15（复查，无变化） | `e27df31f1d` | `dict-update-2026-11-13-1732` | 2755 | 405033 | 10 |
| 2026-11-19 | `5e401f4da4` | `dict-update-2026-11-13-1732`（无更新） | 2989 | 405033 | 10 |
| 2026-11-22 | `941445dd65` | `dict-update-2026-11-20-1822` | 2989 | 405032 | 10 |
| 2026-11-29 | `941445dd65`（无更新） | `dict-update-2026-11-27-1922` | 2989 | 405024 | 10 |
| 2026-12-01 | `1ccfaea79d`（仅改 STYLE.md） | `dict-update-2026-11-27-1922`（无更新） | 2989 | 405024 | 10 |

下次更新时在表尾追加一行。

### 2026-12-01 那次：只有 STYLE.md 在改

上游提交 `1ccfaea79d`「docs(terms): 补全 STYLE 体例例外与来源键名」——**21 个术语 TSV 与词典全部未变**，唯一变化的是体例文档：

```
STYLE.md  19,591 B / 350 行  →  22,869 B / 328 行
```

行数减少而字节大涨，因为官方把原先分条罗列的规则重写成了带完整示例的长句，并重整了章节结构（新增「修饰与助词『的』」「铜制品」等小节，补了大量空格、省略号、比值、命令引用方面的例外）。标题也从「我的世界原版翻译风格规范」改为「**Minecraft 原版翻译风格指南**」。

这次**不需要重建索引**（STYLE.md 是 Markdown，索引构建器不读），`term`/`memory`/`qa` 三项复核与上次完全一致。

新版体例仍然主张「中文与英文词、数字、占位符及标点之间默认不加空格」，与我们既定的 `cjk-space` 现状冲突照旧（见上文 2026-11-23 的决定：保持现状，不采纳）。

### 2026-11-29 那次：只有词典在动

CFPA 自 11-21 起没有新提交（`941445dd65` 仍是 HEAD），21 个文件的字节数与本地逐一核对一致，未做任何改动。

词典 `dict-update-2026-11-20-1822` → `dict-update-2026-11-27-1922`：20,170,471 → 20,170,083 B（少 388 B），词条数 403,135 → 403,127，`memory` 因此从 405032 降到 **405024**（−8）。

下载仍走 `ego_download` 浏览器通道（20 MB 约 20 秒）；沙箱内节点直连大文件依旧不可靠。

### 2026-11-22 那次更新：只有注释在变

上游 commit 是「扁平化 STYLE 规则块并前置全局体例」，表现为 `special/*.tsv` 体积大跌：

```
terms-subtitles.tsv      8,524 -> 3,863 B
terms-tropical_fish.tsv  3,393 ->   953 B
terms-pottery.tsv        2,276 ->   726 B
terms-trim.tsv           1,510 ->   422 B
```

**但行数一条没少**（134 / 36 / 26 / 20），少掉的全是每行 `comment` 列里冗长的「来源：xxx；xxx」说明，体例说明被提取到别处。所以 `term` 表条数不变（仍 2989），受影响的是 `comment` 列内容。

实际变更：

- `terms-v1.tsv`：695 行不变，6 行注释改写（Armor / Infested / Decorated Pot / Thunderstorm / Shipwreck 等）。
- `terms-mob.tsv`、`terms-tech.tsv`：各 1 行注释改写（Slime、Armor 的属性/物品分工说明）。
- `special/` 四个文件：数据行数与译文完全一致，仅去掉了注释列。
- `Dict-Mini.json`：`dict-update-2026-11-13-1732` → `dict-update-2026-11-20-1822`，20,170,676 → 20,170,471 B（少 205 B），`memory` 因此从 405033 降到 405032。

拉取注意：直连 `objects.githubusercontent.com` 反复 `ETIMEDOUT`，改用 `ego_download` 走浏览器通道一次成功（21 秒）。以后同步大文件优先走这条。

### 2026-11-19 那次更新的特殊之处

上游重构了术语目录，这次不是单纯「文件变长」：

- 新增按类别拆分的 `Vanilla/terms/terms-<cat>.tsv`：`biome`(67) / `color`(16) / `effect`(40) / `enchantment`(43) / `mob`(105) / `tech`(107)，共 +378 条。
  这些文件在 `Vanilla/terms/` 下而非 `special/`，**当初的 `glossary build` 只读 `terms-v1.tsv`**，已改成同时读取该目录下所有 `terms-*.tsv`（排除 `terms-v1` 与 `terms-version`），**不加 scope**——这些术语在任意键里都成立。
- `terms-v1.tsv` 体积增大但条数减少（735 → 694），译文合并进了 reason/comment 列。
- `special/` 下的 pottery(71→25)、trim(37→19) 条数大跌，内容迁移到了类别文件或 terms-v1。
- **上游删除了 `qa-rules.tsv` 与 `special/terms-banner.tsv`**，本地处理不同：
  - `special/terms-banner.tsv`（44 条 scoped 纹样术语）**已跟随删除**，term 由此从 3033 降到 2989。
  - `qa-rules.tsv` **保留**：它是工具自己消费的 QA 规则，上游删掉不等于我们的 `qa` 表该变空。上游若另立 QA 载体，再迁过去。
- `terms-version.tsv`（33 行，带 `versions` 列）是「旧版本译名，勿按最新版术语校验」的**反向清单**，与「key 含某 token 才生效」的 scoped 机制语义不同，**未导入**。要用它得先给 `check` 加版本感知。
- `Vanilla/.latest` = `26.3`，已一并落盘备查。

---

## 5. 授权与署名

- 社区译文数据：**CC BY-NC-SA 4.0**
- 原版游戏文本：Mojang Studios，受 Minecraft EULA 约束
- 汉化产物应保留原作者与 CFPA 社区署名，**不得商用**

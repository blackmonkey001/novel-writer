# 关联记忆系统（商用版 · JSON 化）

`SKILL.md`/`serialization.md` 在连载时必读。这是强关联与商用的地基。

## 设计哲学（方案 A：零操作）
作者零安装、零命令行。**所有"数据库"和"索引"功能，由 Claude 读写 JSON 文件完成。** Claude 既是写手，又是数据库引擎，又是校验器——这是本 skill 商用价值的精髓：把本该需要软件工程的系统，压进 skill + 文件里。

## 为什么必须 JSON 化（markdown 不够）
- markdown + grep：200 章后单文件爆到几十万字，文本匹配慢、标签撞车、跨文件关联断。
- JSON 结构化：字段固定、ID 互链、Claude 可精确读写、可程序化校验、可重建索引。
- **正文给人读，数据给机器读。** 正文用 markdown，记忆用 JSON。

---

## 项目数据文件结构

```
小说项目/
├── bible.json         设定正典（人物/势力/规则，结构化）
├── outline.md         大纲（人读，L0/L1/L2）
├── state.json         当前世界快照（每章覆写）
├── events/            事件库（分卷归档，结构化）
│   ├── vol1.json
│   └── vol2.json
├── index.json         双向索引（人物↔事件↔伏笔↔时间）
├── timeline.json      时间线（事件排序+因果链）
├── tracker.md         伏笔/钩子/爽点监控（人读）
└── chapters/          正文
```

> 人读文件：outline.md / tracker.md / chapters/。机器读文件：bible.json / state.json / events/*.json / index.json / timeline.json。

---

## bible.json —— 设定正典
```json
{
  "world": { "rules": ["现代都市无超自然","实力=财富+势力+人脉+武力"] },
  "characters": {
    "C0001": {
      "name": "林渊", "aliases": ["尊主"],
      "identity": "苏家赘婿(明)/雷霆之主(暗)",
      "anchors": ["用袖口擦东西","手插围裙口袋","平冷短句"],
      "relations": { "C0003": "妻(冷→信任)", "C0005": "仇(顾长河)" },
      "secrets": ["入赘查母案","真实身份尊主"],
      "goal": "找到害死母亲的仇人"
    }
  },
  "factions": { "FA0001": { "name":"雷霆","boss":"C0001","power":5 } },
  "timeline_fixed": [ { "T-12y":"林母被害"}, {"T-3y":"林渊入赘"} ]
}
```
**anchors（锚点）**：人物的标志性动作/口头禅，防漂移的硬锚，校验器要比对。

---

## events/volN.json —— 事件库（分卷，核心）
每卷一个文件。事件只追加不改（正典）。
```json
{
  "vol": 1, "events": [
    {
      "id": "E0001", "chapter": 1, "title": "陈浩登门羞辱林渊",
      "characters": ["C0001","C0004","C0003","C0002"],
      "facts": "陈浩踩林渊脚、骂吃软饭、逼跪；苏晚晴/周玉兰未实质护",
      "consequences": "确立赘婿地位，陈浩立为敌",
      "foreshadows": ["F0001"],
      "tags": ["羞辱","陈浩","宴会"],
      "relations_changed": [],
      "time_order": 1
    }
  ]
}
```
**字段规则：**
- `id`：E+4位，全局唯一递增，永不复用
- `characters`/`foreshadows`：用 C/F 编号引用（**不是名字**），保证双向索引可建
- `relations_changed`：本事件改变了哪些关系（供关系演化校验）
- `time_order`：时间序号（同卷内递增，跨卷带卷前缀），供时间线校验
- `tags`：主题检索用

---

## index.json —— 双向索引（强关联命门）
Claude 在每章更新后**重建**此文件（不手写），自动维护双向链接。
```json
{
  "by_character": { "C0001": ["E0001","E0002",...], "C0003": [...] },
  "by_foreshadow": { "F0001": ["E0001","E0002",...], "F0002": [...] },
  "by_tag": { "羞辱": ["E0001","E0003"], "母案": ["E0001",...] },
  "by_chapter": { "1": ["E0001","E0002"], "2": [...] },
  "relations_current": { "C0001-C0003": "妻(冷→信任)" }
}
```
**检索示例**：查"林渊在哪几章出场"→ 读 index.json `by_character.C0001`，秒得事件列表，再按需读 events 详情。**不全量加载 events。**

---

## state.json —— 当前快照
```json
{
  "node": "第10章末",
  "characters": {
    "C0001": { "location":"江城","status":"三天后赴会所侦察","knows":["顾长河是仇","赵家是终极靠山"] }
  },
  "unresolved": ["F0010厉先生身份","F0012三天后会面"],
  "last_summary": "..."
}
```

---

## timeline.json —— 时间线 + 因果链
```json
{
  "events": [ {"id":"E0001","time_order":1,"caused_by":null,"leads_to":["E0003"]} ]
}
```
校验器用它查时间倒流、因果倒置。

---

## 检索机制（替代 grep，更准）
写章前，**Claude 读 index.json 拿 ID 列表，再按需读 events 详情**，不全量加载：
- 写感情线 → `index.by_character.C0003` → 拉苏晚晴所有事件 ID → 读详情
- 查伏笔轨迹 → `index.by_foreshadow.F0001` → 拉母案所有事件
- 查主题 → `index.by_tag.母案`

**比 grep 强**：ID 精确、跨卷、不撞标签名、结构化可校验。

---

## 规模平滑升级（中篇→长篇不返工）
| 体量 | events 结构 | index |
|------|------------|-------|
| 中篇 100-300章 | 单卷 vol1.json，超时拆 vol2 | 单 index.json |
| 长篇 400-1000章 | 每卷一文件 + 卷内分块 | index.json + 卷级索引 index/vol-index.json |
| 超长 1000+ | 分卷 + 分卷索引 + 全局目录 | 多级索引 |

**架构从第一天就是分卷的**，中篇用单卷文件，长篇加文件即可，零返工。

---

## 正典校验（防失忆/矛盾）
events 只追加不改 = 正典。矛盾时：**以旧 events 为准**（除非显式设定"角色撒谎/记忆错乱"剧情，需在 bible 标注）。
一致性校验由 `consistency-checker.md` 自动执行，见该文件。

---

## 维护成本控制（商用关键）
1. events 只记**关键事件**（推进剧情/改关系/埋伏笔/亮身份），一章 1-3 条，不流水账。
2. **index.json 自动重建，不手写**——作者/Claude 改了 events，跑一次重建即可。
3. 每章更新：state.json 覆写 + events 追加 1-3 条 + index 重建 + tracker 勾状态。
4. 长篇超 30 章才启用全套；短篇 4 文件够（见 serialization.md 规模门槛）。

---

## 一句话
**正文给人读，JSON 给机器读，index 让关联双向可查，分卷让规模平滑升级。** 这四件事做到，几百章的强关联才撑得住，商用才有地基。

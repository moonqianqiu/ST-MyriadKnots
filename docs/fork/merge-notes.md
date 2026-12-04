# 合并上游实录与教训（Moon 定制版）

> **产权**：本文件为 fork 本地文档（上游无此文件），存放于 `docs/fork/`。
> **用途**：本文＝**合并实录与教训的唯一存放处**（卷首版本索引表、早期实录、正交性论证、损坏与陷阱实例、上游自带红测试代修史、UI 迁移实录、逐版本要点）。当前契约见 [`fork-contracts.md`](./fork-contracts.md)；合并流程与判定法见 [`merge-playbook.md`](./merge-playbook.md)；门禁与当前状态见根 [`AGENTS.md`](../../AGENTS.md)。
> **何时读**：怀疑本地增强与上游机制相互干扰时（§2）；排查「合并后单侧绿、运行时 `ReferenceError`」类损坏时（§3）；遇到上游自动改写调用点或改名时（§4）；需要判断某条红测试是上游缺陷还是本地回归时（§5）。
> **日常合并流程本身不必读本文**——流程见 merge-playbook.md，门禁见根 AGENTS.md。
> **旧编号解析**：正文（尤其历史叙事）残留的 `AGENTS §N` / `§2.2` 式旧编号一律按 [`fork-contracts.md`](./fork-contracts.md) 卷首对照表解析——§1.3/§1.4→merge-playbook §1/§2，§2.1→merge-playbook §3，§2.2→fork-contracts 一，§2.3→fork-contracts 二，§3.x→fork-contracts §3.x，§4→merge-playbook §4，§5.1→本文卷首索引表。

## 0. 合并索引总表（原 AGENTS.md §5.1，全历史一览；每行 ≤120 字符）

> v0.5.0~v0.7.15 明细见 §1；v0.8.0~v1.1.6 细节见 §6；v1.1.7 起逐版本节在 §9 之后。

| 上游版本 | 日期 | 合并提交 | 冲突与裁决要点 | 当期全量 |
| :--- | :--- | :--- | :--- | :--- |
| v0.8.0 | 10-20 | `bd44158` | 14 冲突；编辑器迁移+三处 invalidate 保位；删 legacyIndexPuts；键 `.126-58d4b7dcebff9b7f` | 1882/1922 |
| v0.8.1+v0.9.0+v0.9.1+v0.9.2 | 10-24 | `c6ace7c` | 20 冲突：清洗器三向分歧保本地（fork-contracts §3.1）、SANITIZER_VERSION 保 v2、共享容器 M0 三件套、extractor schema 拒绝/弱参考降级取上游、地点 beforeIndex/disabled 快路径上游同向取上游、prompts-settings 管线嫁接、wrappers 去重两仓同步、记忆化等价 144/144；键 `.129-658429a52fe9524a` | 2072/2076（4 上游原生红） |
| v0.9.3 | 10-24 | `d8eac84` | 4 冲突全并集；人物/头像/时间上游直通；删 plugin-activity 本地 real define（上游自带 stub，双声明覆盖致人物→时间红）；键 `.130-9a9cb2f6e43e7773` | 2136/2144（8 上游原生红） |
| v0.9.4 | 10-25 | `7864d36` | 2 冲突（dist 重建、manifest 版本+键 `.131-c0fa8f87adb58dee`）；引号解析修复直通 | 2142/2150（8 上游原生红） |
| v0.9.5 | 10-25 | `91bdc07` | 5 冲突；settings.js 并集（M0+破限容器）、help-guide 收上游保本地、入口 mock 代修；键 `.132-e7b958b4d55fb18e` | 2166/2178（12 上游原生红） |
| v0.9.6~v0.9.9 | 10-27 | `9538f05` | 4 冲突；入口夹具 M0 覆盖（反事实 7 红/7 绿）、time-body 参数并集、删 processingPrompt 代修；身份读文件优先（键不变）、分支继承改指纹匹配；键 `20261027.1-61c780ebc41c3a3c` | 2279/2296（17 上游原生红） |
| v0.10.0+v0.10.1 | 10-30 | `4c455c6` | 6 冲突（细则 §6）；漂移合同 `76cabfa`；键 `20261030.134-9e539cc40fcb9c83` | 2635 全绿 |
| v1.0.3 | 11-03 | `ee55b28` | 9 冲突；settings/recall-runtime 并集、bootstrap 删诊断参数；键 `.208-b689a42fd1e8aeb9` | 3117 全绿 |
| v1.0.6 | 11-04 | `010e65a` | 2 冲突（dist、manifest）；上游原生红 1（panel-navigation 文案 18→21，纯上游同红）；键 `.219-7a2aa56eb8fa52e9` | 3146/3145 |
| v1.1.0 | 11-06 | `2f047bc` | 8 冲突；边界文案采上游短版（两层制退役）、前情机制退役、记忆化重植 144/144（n=192 18.25×）、htmlFormatting 适配面；键 `.229-5634f7367c631b03` | 3193/3192+1skip 全绿 |
| v1.1.1 | 11-07 | `c93a7df` | 5 冲突；见证签名 6 参合成（canonicalByRaw+触发楼边界）、用户输入捕获外移+extra-only 随迁、time-body 正交叠加；键 `.243-e1f93110c0ba2595` | 3260/3259+1skip 全绿 |
| v1.1.2+v1.1.3 | 11-08 | `d0d5612` | 3 冲突（预判全中）：harness 并集（sanitizerOptions×manualMemorySnapshot）、manifest 1.1.3、bundle 重建；辅助来源解耦/单楼重提取/回执 entityNames 直通；键 `.251-70d1f0ecd3e8029e` | 3379/3378+1skip 全绿 |
| v1.1.4~v1.1.6 | 11-09 | `3a06377` | 3 冲突（预判全中）：reset 按钮并集、manifest 1.1.6、bundle 重建；地点父级批量裁决/places 全链降级/placeMerges/视口面板直通；1 例环境适配（POSIX /tmp→os.tmpdir+junction，纯上游同红）；键 `.261-c328a623f21e5864` | 3485/3484+1skip 全绿 |
| v1.1.7~v1.1.16 | 11-13 | `e9055d1` | 冲突并集；稳定锚+extra-only；键 `.299-6c17d3371ed900c4` | 3695/3677/17+1skip；上游22红 |
| v1.2.0 | 11-14 | `29f6ac0` | 6 冲突：分包重建、manifest、inline 白名单并集、time-body 部分时间戳嫁接、qianchuang-view import、v3-cse harness；键 `.333-010f29e1abf45db6` | 4114/4113/0fail+1skip 全绿；等价 144/144 |
| v1.2.1 | 11-15 | `f73017f` | 3 冲突：分包重建（分块同 SHA）、manifest 键 `.344`、README 整取上游+清洗说明迁 troubleshooting；health stub 退役、4 例 location 夹具 extraTags 适配 | 4167/4166/0fail+1skip 全绿；等价 144/144 |
| v1.2.1+闸门（fork 修复） | 11-15 | `31dbeea`+`76c435a` | 非合并：地点标签证据闸门（M0 保留标签不冒充正文证据）+ parseTagTokenTree 全栈镜像精化；键 `.346-f08732aa6e8add6e` | 4173/4172/0fail+1skip；等价 144/144 |
| v1.3.0 | 11-17 | `22f713d` | 4 冲突；量化状态并入 CSE/公开上下文，AbortError 停正文、长故事钟签名；旧票时间断言改“计划时间” | 4202/4206 首轮；定向 582 全绿 |
| v1.3.1 | 11-21 | `98de638` | 2 冲突（预判全中）：manifest 键 `.362`、bundle 重建；帧清洗/空输入复票/纯 canonical 守卫直通，排除图块用例种子改 M0+extra（§2.1） | 4264/4263/0fail+1skip 全绿 |
| v1.3.2 | 11-22 | `5dbc86f` | 3 冲突（预判全中）：manifest 键 `.367`、bundle 重建、troubleshooting 双保留；正文未识别/双丝网/千事统计/千窗修订直通，9 夹具种子改 M1 extra（§2.1） | 4296/4295/0fail+1skip |
| v1.3.3 | 11-24 | `e921b9d` | 2 冲突（预判全中）：manifest 键 `.370`、bundle 重建；摘要人物群体原名/召回中断直通，15 新例按 M0 直通全绿（免 §2.1） | 4311/4310/0fail+1skip |
| v1.3.4+v1.3.5 | 11-29 | `f1ad877` | 3 冲突（预判全中）：manifest 键 `.376`、bundle 重建、entry-load 夹具 M0+temporaryPeople 并解；跨发布复票/临时人物直通，v1.3.0 旧适配被上游吸收 | 4360/4357/2偶发ENOTEMPTY+1skip |
| v1.3.6 | 12-01 | `44f2a59` | 2 冲突（预判全中）：manifest 键 `.384`、bundle 重建；召回上限/旧线背景/互动关系/用户上文直通（v34 选材重写，记忆化全保留），等价 144/144，2 新例 §2.1 | 4414/4412/1偶发ENOTEMPTY+1skip |
| v1.3.7 | 12-04 | `1b4f2b0` | 2 冲突（预判全中）：manifest 键 `.387`、bundle 重建；临时地点清理/摘要多钟点保存直通，§6 5/5，无 §2.1，工具无需改 | 4433/4431/1偶发ENOTEMPTY+1skip |

---

## 1. 早期合并实录（v0.5.0 ~ v0.7.15）

早期版本明细（不丢信息，仅改存放位置）。

| 上游版本 | 日期 | 合并提交 | 冲突与裁决要点 | 当期全量 |
| :--- | :--- | :--- | :--- | :--- |
| v0.5.0~v0.5.6 | 2026-09 | ed9fbfb..a3c17e8（docs 记录） | 基线记录期：清洗器资产域、守卫体系与本文档体例成型 | — |
| v0.6.0 | 2026-09-30 | 见 git log | people-workspace 整文件回归上游直通裁决（勿回植 extraOnly，§3.2） | — |
| v0.6.2+v0.6.3 | 10-01 | `7354fa3` | 3 冲突；`invalidate` 并集（千事 sessionReceipt + 本地 clearPersisted）；上游 2 红测试代修 | 1400 |
| v0.6.4~v0.6.6 | 10-03 | `6262acc` | 7 冲突；help-guide 包裹符段保本地、拒上游 `'content'` 默认、time-body `calendar` 并集（该 `calendar` 方案后由「剥壳投影」取代，见 AGENTS.md §2.2） | 1427 |
| v0.6.7+v0.6.8 | 10-05 | `60401dd` | 4 冲突；向量召回全采纳；**合并损坏一例**：本地 `sameRoot` 被吞致 118 红（见本文 §3） | 1506/1508 |
| v0.6.9~v0.6.11 | 10-06 | `c916304` | 3 冲突；union hunk（上游 `markVerificationFailure` + 本地密封点重对齐）；键 `20261006.15` | 1545 |
| v0.6.12 | 10-07 | `b422e28` | 2 冲突（dist 重建 + 键 `20261006.19-f5bc5d2239eb3a09`）；三增强与三处 UI 方言幸存 | 1564 |
| v0.7.0 | 10-08 | `118e68d` | 3 冲突；保本地四项记忆化，只采上游 `recordsByValue`（§2.2）；键 `20261008.39-e0cadf4e4a535afa` | 1588 |
| v0.7.1 | 10-09 | `746b48c` | 身份与千事重判并集；本地召回/清洗资产保留；键 `.47-ff373043728cf283` | 1606 |
| v0.7.2 | 10-10 | `a037fa4` | 3 冲突；完全重构跨聊天的失效门控（§2.2 UI）、空间事实与 IDB 缓存全采纳；键 `.386-e234f79fdc9e617a` | 1638 |
| v0.7.3+v0.7.4 | 10-10 | `9c8667b` | 5 冲突；bootstrap/time-body 并集；迁移模块上游直通（§2.3）；键 `.387-16163a91ab386e31` | 1681 |
| v0.7.5+v0.7.6 | 10-11 | `28a33b7` | 2 冲突；上游自带 2 认领挂/红测试代修；嵌套 record 修复；键 `.395` | 1702 |
| v0.7.7+v0.7.8 | 10-12 | `3b3ddc1` | 3 冲突；bootstrap 并入诊断且保人物失效联动；键 `.72` | 1717 |
| v0.7.9+v0.7.10 | 10-12 | `aa1691e` | 2 冲突（dist 重建、键 `.77-a5489a5c29fb0687`）；空间 UI 移除+prompt-31 全采纳 | 1721 |
| v0.7.11+v0.7.12 | 10-13 | `1ede0fb` | 2 冲突（dist 重建、键 `.84-c8fb4019a5778016`）；分支迁移+prompt-32 | 1725 |
| v0.7.13 | 10-14 | `c711ee8` | 2 冲突（dist 重建、键 `.89-e973510603efafb3`）；核记录缓存开关全采纳+上游版本断言代修 | 1727 |
| v0.7.14+v0.7.15 | 10-15 | `a61cfd5` | 3 冲突（dist 重建、manifest 版本+键 `.125-cd3219844744ee4f`、入口断言采上游）；batch 读协商代修 | 1739 |

---

## 2. 正交性备忘（本地召回三增强 vs 上游千事删除撤回）

上游千事删除撤回（`qianshiDeletionProvider` / `withoutDeletedQianshi`）在冻结回执时**临时撤回**删除，既不重跑模型也不重签，故与本地三增强正交：

- **witness 赋值在密封之前**——本地「密封点活版本重对齐」调用 `receiptMaterial` 时，witness 尚未定义，不存在读到过期 witness 的窗口。
- **冻结复用路径本就不校验指纹**——上游 `commitFrozenReceiptIfCurrent` 复用阶段有意不比对 Checkpoint/Revision（测试锁定复用零 I/O），本地重签逻辑不参与该路径。

结论：三者自洽。日常重新生成照走上游 `root: 0` 极速通道，本地修复零性能开销。

---

## 3. v0.6.8 合并损坏实录（定义与使用分居两个被重写区域）

**症状**：合并后 `tests/v3-recall.test.mjs` 大面积 error，运行时 `ReferenceError`（本地 `sameRoot` 被吞），共 118 条红。

**机制**：本地补丁的**定义块**与**使用块**分别落在两个都被上游重写的区域里。3-way 自动合并让**使用块幸存**（上游该处未改，本地侧被保留），而**定义块被上游新代码整体替换吞掉**——语法检查无异常、单侧测试可能仍绿，直到运行时才炸。

**归因方法（教训）**：不要据「某一侧测试绿」判断合并正确。用「**合并树 vs 纯上游 diff**」快速定位残余差异：把合并结果与纯上游树逐段对比，凡只属于本地侧却被删掉的段落，就是被吞的定义。

---

## 4. v0.7.0 合并陷阱（上游自动改写调用点）

上游把 6 处 `materiallySame(` 调用点自动改写为 `sameMaterial(`，而 `sameMaterial` 的**定义在被弃的那一侧**（本地缓存版本的弃用分支）——只取本地侧会 `ReferenceError`。

**解法（已落地，红线）**：保留本地缓存块 + 加薄别名，使上游调用点**字节不变**、行为路由本地缓存：

```js
const sameMaterial = (left, right) => materiallySame(left, right, prepareMaterial);
```

一般形态：上游对某个本地化过的私有助手改名或改签名后，若只采纳调用点一侧，定义就丢了——与 §3 同源。

---

## 5. 上游自带红测试代修实录

判据：**先在纯上游树上复现同一红**，再判定为上游缺陷并代修。代修只动「路径可移植性」与「版本断言对齐」，断言与夹具内容一字未动。

| 版本 | 现象（纯上游树同样红） | 本地处置 |
| :--- | :--- | :--- |
| v0.7.2 / v0.7.4 | `tests/v3-extractor-memory.test.mjs` 调试导出夹具名由 `271` 改名 `1000`，写死 POSIX `/tmp/...`（Windows 解析为 `D:\tmp` → ENOENT） | 路径改 `join(tmpdir(), …)`（当前 `<n>` = `1000`），夹具名随之同步 |
| v0.7.5 | 认领前坐标校验致 2 条挂起/红 | 补 name/avatar 适配（`7c87ea9`） |
| v0.7.13 | `tests/production-entry-load.test.mjs:240` 版本断言停留在 `'0.7.12'`，而 manifest 已 `0.7.13` | 代修断言对齐上游发布号 |
| v0.7.14+v0.7.15 | `tests/production-dist-branch.test.mjs` 的 `fetchImpl` 只认 `/v1/records/qianqianjie/` 单条路由；v0.7.14 起记录读取强制先协商 `/v1/health`，探针 404 → 「聊天身份准备失败」（HTTP 404）→ 副本 binding 10s 超时 | 夹具补 `/v1/health` 桩：`{ ok: true, api: { current: 1, supported: [1] }, capabilities: { records: true, optimisticRevision: true } }`（不声明 `recordBatchRead`/`recordIdList`）→ 客户端走单条 GET 回退；断言与夹具内容一字未动 |
## 6. 合并要点与冲突实录归档（v0.8.0 ~ v1.1.6）

> 由旧 AGENTS.md §5 / §2.1 外置；AGENTS 现仅保留当前状态块（原地更新，不留历史）。新增合并记录直接写本文新版本节 + 卷首索引表加行。

### 6.1 版本要点（v0.8.0 ~ v1.1.6）

- **v1.1.4+v1.1.5+v1.1.6 合并要点（2026-11-09，合并提交 `04a0f15`）**：3 冲突（merge-tree 预判全中）——dist 重建、manifest 版本+键、`src/ui/v3-foundation-view.js` 唯一实质冲突（完全重构 reset 按钮：上游把 `reset.disabled = (busy && !pausedRebuildTask)` 简化为 `busy ||`（暂停任务也禁用，与 v1.1.4 chat-memory-management fullRebuild continue 前新增 `QQJ_REBUILD_BUSY` busy 拒绝相配）× 本仓同行 after 回调（`rebuildChatId` 捕获 + `recallRuntime.invalidate('foundationFullRebuild',…,{clearPersisted:true})` 本仓失效资产）→ **并集**：上游 disabled + 本仓回调，两改动正交共存）。extractor（160 行：prompt 62→64/semantic-compiler 34→36/`compileSemanticPacket` wrapper 化）、place 系列（新模块 `place-parent.js`、place-foundation 214、place-workspace 98、place-parent-contract 测试 187 行）、memory-runtime（128）、chat-memory-management（44）、entity-identity（54）、`recall-selector`（3 hunks 记忆化区外）、recall-source、cse-runtime、index.js、appearance（v1.1.5）、layout/panel/help-guide（v1.1.6）、测试 9 文件全部自动合并。上游 v1.1.4 主题：**地点父级批量裁决**——新模块 `src/v3/place-parent.js` `resolvePlaceParentBatch`（authority body=0/path=1/foundation=2、`previous`/`manual` 图合并、环整链拒绝、最近父选取、`compatible` 兼容集），extractor 旧回执归一化（`selectedParentsByFloor`）与 `projectFloorMemoryIdentityReferences`（`selectedParentsBySource`、`includeSpatial` 选项、places 不可用短路）统一接入，取代散装 parentSets；**places 源不可用全链降级**（v1.1.3 辅助解耦的完成态）——index.js `identityProjectionProvider` 增 `allowUnavailablePlaces`、recall-source 把投影记忆的 places 缺失升格为 identityProjection `unavailableSources`、selector 地点候选 try/catch + `placesUnavailable` 时清空 locations/spatialFacts + `placeSourceUnavailable` skipReason、extractor `compileSemanticPacket` 变 wrapper（places 缺失或域编译失败 → `skipPlaces` 重跑 `compileSemanticPacketDomains`，正文/身份/范围校验照跑，isolated 记 `V3_EXTRACTOR_PLACE_SOURCE_UNAVAILABLE`/`V3_EXTRACTOR_PLACE_COMPILE_FAILED`；placePaths 每段增 `placeKey` 显式关联 spatialFacts）、memory-runtime `optionalPlaceProjection`/`unavailablePlaceIdentity`（千窗快照 error 态「地点资料暂时无法读取」）+ placeMerges 先应用再 mergePlaceFoundation + 地点正文引文按 `resolveIdentityEntityId` 归并、cse-runtime `includeSpatial:false`；**placeMerges 显式地点合并**——place-workspace 新增 `compilePlaceMerges`（sourceKey→targetKey 链解析、环/冲突 isolated）与 `applyPlaceMerges`（重定向压缩、字段/范围并集继承、父级归属迁移），`validatePlaceWorkspace` 归一化 `identityRedirectsByEntityId`（链压缩+环拒绝），entity-identity `normalizeIdentityProjection` 并入 placeWorkspace 重定向、`reuseIdentityProjection` 增 unavailableSources 比对；**重构任务状态机**——`refreshHistoricalRebuildState`（getState 即刷新）、`partial` 态可见收敛判定 `readCompletedVisibleRebuildState`、continue 前 `busy()` 拒绝、`mainGenerationActive` 布尔直读。上游 v1.1.5 主题：appearance.js 自适应对比度（WCAG 4.5:1 readableSurface/readableText、blur tint 回退、onPrimary 对照）。上游 v1.1.6 主题：视口面板布局——layout.js `visualViewport` 几何（`--qqj-panel-bounds-*` CSS 变量 + `positionInView`，拖拽/缩放/恢复全走可视视口坐标）、panel.js 背景点击关闭（pointer down/up 双端手势 + moved>5px 不关）、移动端上下边距 max(40px, safe-area)、host `pointer-events:auto`；与 SDC v4.1.6/v4.1.7（新模块 ui/panel-window.js）**同主题姊妹提交，shared-body-wrappers 两侧均未触碰**。**语义复核（10 项全过）**：①`recall-runtime.js` 对合并前**零字节差**——§3.4①②③ 三资产与 `RECALL_STRATEGY_VERSION 'continuity-v32'`（零迁移）原样；②四记忆化 15 处在位，上游 3 hunks（`historySelectionContext` facts 重构 ~875、返回值 +`placesUnavailable` ~940、`selectRecall` skipReasons ~1825）与本仓记忆化 hunk 无行级交叠；`entityDerivedCache` 键控 context 对象（WeakMap），上游降级路径的记忆克隆（`{...memory, locations:[], spatialFacts:null}`）发生在 context 内部 facts 构造、仅降级路径生效，与键控零交互；③extractor 本地故事钟兜底排序（canonicalTime 先于 referenceText）与上游 wrapper/domains 并存无交叠；④index.js 本地 `migrateSanitizerKeepTags` 与上游 `allowUnavailablePlaces` 并存；⑤sanitizer 面与金样对合并前零字节差；⑥v1.1.1 两处 `extraTags:'think'` 适配原样（v3-recall.test.mjs 2751/2763）；⑦harness 并集（`sanitizerOptions`×`manualMemorySnapshot`）延续；⑧help-guide 本地 M2 段与上游 5 段新文案共存；⑨v3-foundation-view 并集语义自洽；⑩`RECALL_BOUNDARY_LINES` 白名单不动（上游无边界文案改动）。**测试适配：1 处 §2.1③ 环境适配**——上游新增故障注入测试「共享父级算法整体故障时…」（v3-extractor-memory 15360+）硬编码 POSIX `mkdtemp('/tmp/…')`（Windows ENOENT；纯上游树 3a06377 **同红**实锤）且以 `.pathname`（Windows 产出 `/D:/…` 畸形目标）+ 默认目录 symlink（EPERM 特权）挂 node_modules；适配为 `os.tmpdir()`+`fileURLToPath`+`junction`（免特权、POSIX 上类型参数被忽略），故障注入与断言意图不变。其余 +106 例新测试全部直过。等价性对 `3a06377` **144/144 逐字节一致**（sibling 清单无需扩充——selector import 面仅增 place-parent，审计工具重写清单兼容）。基准（上游裸 vs 本地，median-of-5）：n=48 **7.39×**、n=96 12.00×、n=192 **16.96×**、n=384 **23.52×**，指数 n^1.75→n^1.19（上游 v1.1.4 大 n 端更重，记忆化倍数继续拉大，渐近仍次线性）。键 `20261109.261-c328a623f21e5864`（20261109 全历史未用；上游 v1.1.4/5/6 同版键日期 20261108 已用 `.255`/`.257`/`.260`，本仓取 `.261` > 同版上游；bundle 7,445,258 B）。门禁数据：门禁1 金样 6/6 块（43 例）+memory-content-sanitizer 37/37、门禁2 35/35、门禁3 全量 **3485/3484+1skip（EXIT=0，连续第四次全绿；首轮 3485/3483 为上述环境红，适配后归零）**、门禁4 金样与 SDC 逐字节一致（sha256 `a61361cb…` 两仓同值）。SDC 侧同期完成 v4.1.6+v4.1.7 合并（2 冲突预判全中，617/615+1 上游原生红，金三件零改动）；
- **v1.1.2+v1.1.3 合并要点（2026-11-08，合并提交 `f17b3cf`）**：3 冲突（merge-tree 预判全中）——dist 重建、manifest 版本+键、`tests/v3-recall.test.mjs` 唯一实质冲突（harness 签名：本仓 `sanitizerOptions`（v1.1.1 §2.1 适配）与上游新增 `manualMemorySnapshot` 同位 → **并集**两参共存）。`recall-runtime`（v1.1.2 101 行+v1.1.3 218 行）、`memory-runtime`（181+20）、`recall-source`（新导出 `isolateRecallAuxiliarySources`）、`memory-coverage`、`recall-selector`（2 hunks 在记忆化区外）、`inline-projection`、`compact-api-client`、`index.js` 全部自动合并。上游 v1.1.2 主题：**召回续用**——`memory-coverage` 局部覆盖容忍（`hostCoverageProof` 冲突/重复 marker 只作废本楼 → `unmatchedFloorIds`，不再整图回 unknown；`permanent-memory-contract` 断言随之重写为 deepEqual）；`recall-source.projectRecallSource` 对未确认楼保留人工摘要残影（自动事实不随行）；`readiness` 短路（无缺摘要时 `unmatchedFloorIds` 不阻塞）；**单楼重新提取**——memory-runtime 新增 `captureExtractionTarget`/`assertExtractionTarget`/`anchorExtractionTarget`（先 `persistAnchors` 保存本楼 marker（`expectedCandidateSnapshot`+`replaceExisting`，message-floor-anchor 相应加固）再按所选正文提取；foundation-view/inline-renderer 接线）；time-runtime `manualBlock` 对象参数化+`canEdit`（记忆待同步时已存事项可查看维护）+写入前 `assertCurrentItems` 防陈旧+valid 键改 chatId+narrativeGeneration。上游 v1.1.3 主题：**辅助来源解耦**——index.js `identityProjectionProvider` 改 `Promise.allSettled` 并发读 people/places，失败方记 `unavailableSources`（entity-identity 透传），`allowUnavailable`+`onPartial` 渐进回调；recall-runtime `basePreparedSource` 超时/异常回退 `auxiliaryFallback`，`applyAuxiliaryProjection`+`isolateRecallAuxiliarySources`（people 不可用剥参与者/私密层、places 不可用剥地点/空间事实，人工知情名单 `manualEntityNames` 冻结保留）；新增 `refreshAuxiliaryReceipt`/`refreshFrozenManualSummaries`/`refreshLegacyAuxiliaryText`（≈160 行）与复用提交路径 `manualReceiptChanged` 再持久化；**回执模型演进**：`renderPlan.entityNames`（≤10000 对，receiptShapeValid 校验）+复用期冻结名合并、`persistedReceiptValid` 移除 placeWorkspaceDependency 比对、依赖固定 `${chatId}:0`（地点编辑失效改由 refreshAuxiliaryReceipt 局部同步承担）；**地点整理精简**：knownPlaces 去 `pathLabel` 改 entityKey+aliases+parentKey 绑定、`uniqueMaterial` 简化、`facilityIcons:{keywords}`、organizePlaces 提示文修订、place-evidence `collectPlaceOrganizationSources` 增 `contextSources`（旧引文直接复用不重展上下文）+按候选 placeKeys 定名；**API 参数兼容**：`applyOutputTokenLimit`（max_tokens/max_completion_tokens 择一）+推理模型（gpt-5/6、o1/o3/o4）温度省略——与 SDC v4.1.5 api/client.js 姊妹同构；`readManualArtifactBlocks` 外移**新文件 `src/v3/recall-text.js`**（增 `preserveHeaders` 选项；inline-projection 改导入，旧定义无残留）。**语义复核（本仓资产零触碰实证）**：①`captureCoreBodyWitness` 上游仍 5 参、未进函数体——本仓 6 参合成签名+triggerIndex 边界+双调用点原样；②§3.4② `clearPersistedReceipt(snapshot,save)` 原样（上游未触该区）；③§3.4③ sealed 新捕获持久化（`sealedReceipt`）与上游 `manualReceiptChanged` **分属新捕获与复用提交两分支互斥**，无双重持久化；④四记忆化在位，上游 2 hunks 落 `historySelectionContext` 人工原件段与 `manualKnowledgeBoundary`（manualArtifacts 增 `knownEntityNames`、知情边界用冻结名），均在记忆化区外；⑤`RECALL_BOUNDARY_LINES` 白名单 6 条与两侧边界常量一字未动（上游无边界文案改动，冻结回执协议无需扩充）；⑥`user-input-source.js` 上游未触碰，extra-only 适配原样；⑦v1.1.1 两例 `extraTags:'think'` 适配测试上游未改写、原样存活。**RECALL_STRATEGY_VERSION 两侧均 continuity-v32**（合并前回执零迁移）。**测试适配：零**——上游新测试（v3-recall +360、v3-extractor-memory +191、compact-api +130、place-evidence +54、foundation-view +40、cse +12、time-body +34、inline-renderer +13、message-floor-anchor +18、permanent-memory-contract 断言重写）全部通过本仓 M0 缺省，无 keep='content' 依赖类适配需求。等价性对 `d0d5612` **144/144 逐字节一致**（sibling 清单无需扩充——selector import 面未变）。基准（上游裸 vs 本地，median-of-5）：n=48 **7.45×**、n=96 10.10×、n=192 **15.26×**、n=384 18.62×，指数 n^1.79→n^1.33（上游新增工作使倍数较 v1.1.1 口径回落，渐近仍次线性）。键 `20261108.251-70d1f0ecd3e8029e`（新日期 20261108 全历史未用；上游 11-07 同日已用 `.246`/`.250`，本仓保守取 `.251` 兼容跨日读法；bundle 7,417,788 B）。门禁数据：门禁1 金样 6/6 块（43 例）+memory-content-sanitizer 37/37、门禁2 35/35、门禁3 全量 **3379/3378+1skip（EXIT=0，连续第三次全绿）**、门禁4 金样与 SDC 逐字节一致；SDC 侧同期完成 v4.1.5 合并（2 冲突预判全中，597/595+1 上游原生红，金三件零改动）；

- **v1.1.1 合并要点（2026-11-07，合并提交 `c93a7df`）**：5 冲突（merge-tree 预判全中）——dist 重建、manifest 版本+键、`recall-runtime`（1+1 hunks）、`memory-runtime`（1 hunk）、`time-body`（1 hunk）。上游主题：事项跟进拆分（`following` 布尔进事件语义签名与千事存档、「已停止」状态链）、剧情取材 USER 材料并读（**新文件 `src/v3/user-input-source.js`** 自 memory-runtime 外移 selectedUserInput/capturePrecedingUserInputFromSnapshot，另加 storedSourceUserInput/memoriesBySourceFloor；`time-body` 把前置 USER 输入按 `sourceParts` 并进取材正文并计入 `userInputFingerprint` 版本键；宿主快照最小化重投影）、地点层级共用（`placeParentFactBindings`；organizePlaces 系统提示整体重写为「身份/物理父链→scope→描述归并」，支持 `identityChange:ownershipChanged`+`parentPlaceKey:null` 撤销自动父；`lastOrganization.displayMetadata` 编译绑定 mapLevel/mapStyle/mapLayout）、地点整理引文核对（`place-evidence.js`：`collectMissingPlaceSources`→`collectPlaceOrganizationSources`+段落上下文+同名别名冲突检查，旧函数与旧测试保留）、校园地图×3（compact/garden/university）、召回精简（`placeRecallText(…,deduplicate)` 同来源重复短陈述去重，仅当前版本回执启用）、查询帧 canonical 对照（`buildRecallQueryFrame(…,canonicalAssistantByCoreIndex)`+runtime 预计算 `canonicalByRaw` Map 与正文见证共享清洗）、存储维护自动清理默认开启、TauriTavern 导入撤销备份字段精简；extractor prompt 57→62/compiler 28→34；**RECALL_STRATEGY_VERSION v30→v32**（合并前回执自动转历史，与 v27→v30 同理无迁移成本）。**三项裁决**：①`captureCoreBodyWitness` 上游第 5 参 `canonicalByRaw` 与本仓第 5 参 `userMessage`（§3.4①）**同位相撞→合成 6 参签名** `(chat, options, fingerprint, maximumFloors, canonicalByRaw, userMessage)`，两个调用点传 `(canonicalByRaw, user?.message)`；②memory-runtime 冲突实为上游外移——函数体整取上游侧、本仓唯一适配（`extraOnlySanitizerOptions` 包装，§3.2）**随迁新文件** user-input-source.js 的 sanitize 调用处（注释留痕）；③time-body 上游 USER 并读块整收、本仓 `clockContentFingerprint` 第三参 `sanitizerOptions` 穿透保留——两侧正交叠加，剥壳投影/等价绑定/控制源特性不受影响。**测试适配（§2.1）**：`recall-local-guards` 4 处调用改 6 参（第 5 参传 null 禁用缓存）；上游 2 例 canonical 查询帧新测试（「冻结清洗正文建近期对照」「只有思考的尾AI不回退审核」）依赖上游清洗器缺省 keep='content'（think 消失），本仓 M0 缺省保留正文 → 显式 `sanitizerOptions:{extraTags:'think'}` 复现同一语义，意图不变。语义复核：selector 记忆化 20 处符号在位、上游 9 hunks 无一落记忆化区；`RECALL_BOUNDARY_LINES` 白名单 6 条与两侧边界常量一字未动（上游 v1.1.1 不涉边界文案，冻结回执协议无需扩充）；`collectMissingPlaceSources` 为上游有意保留（非孤儿）。等价性对 `4084ed8` **144/144 逐字节一致**（sibling 清单无需扩充——selector import 面未变）。基准（上游裸 vs 本地，median-of-5）：n=48 **7.88×**、n=96 11.72×、n=192 **17.65×**、n=384 21.75×，指数 n^1.76→n^1.26。键 `20261107.243-e1f93110c0ba2595`（上游 11-06 已用 `.242`，按 §1.3 取未用过的更大值 `.243`，`git log --all` 复核 20261107 前缀全历史未用；bundle 7,389,356 B）。门禁数据：门禁1 43/43、门禁2 35/35、门禁3 全量 **3260/3259+1skip（EXIT=0，连续第二次全绿）**、门禁4 金样与 SDC 逐字节一致；SDC 侧同期完成 v4.1.4 合并（2 冲突预判全中，545/543+1 上游原生红）；

- **v1.1.0 合并要点（2026-11-06，合并提交 `2f047bc`）**：8 冲突（预判全中）——dist 重建、manifest 版本+键、`memory-content-sanitizer`（1 hunk：上游包装 htmlFormatting，保本地头）、`recall-selector`（6 hunks）、`inline-projection`（白名单并集）、`memory-content-sanitizer.test`（弃上游 HTML 测试）、`v3-recall.test`（4 hunks 并集）、`v3-recall-prequel.test`（整取上游）。上游主题：楼内召回目录、注入措辞结构性精简（直接陈述主体/态度对象/可见性）、地点召回合占合并（`groupRecallPlaces`）、**移除普通召回独立地点标注**、文字 API 重试次数（`transportBudget`）、HTML 正文兼容（`shared-body-wrappers.js` 增 htmlFormatting 解析）。**三项持久裁决**：①边界文案采上游统一短版，本仓 v0.8.0 两层制退役（动机已随上游格式精简消失；`inline-projection` 白名单并集收本仓 3 条历史文案保旧回执投影）；②**§2.2④ 前情指纹机制整体退役**——上游 v1.0.x 起自带 `fitReusedPrequel`（复用路径从活文本现算前情并按回执剩余额度收紧），v1.1.0 以测试锁死「前情保存后冻结回执继续复用」，本地指纹+失效标记+clearPersisted 成为冗余且每次前情变更多一次选材调用，采上游设计（与 v0.9.2 地点侧趋同先例同构），遗留失效标记元数据成惰性数据；③四项记忆化重植于上游新结构，`verify-equivalence.mjs c767988` **144/144 逐字节一致**（审计工具 sibling 清单补 place-foundation/place-workspace/spatial-domain）。新结构基准（上游裸 vs 本地记忆化，median-of-5）：n=48 **8.23×**、n=96 12.19×、n=129 14.90×、n=192 **18.25×**，指数 n^1.60→n^1.02。**htmlFormatting 适配面**（§2.1 勿改清洗器）：上游 4 个 HTML 测试弃用（依赖缺省 keep='content' 语义）；3 例改注释壳夹具承载同一意图（空壳绑定身份/空源零请求/extractNext 跳过空壳）；1 例结构性不可适配（「升级后 canonical 非空变空壳」的语义切换本仓不存在）带理由 skip；共享模块关系测试改断言本仓入口逐字保留 HTML。守卫测试 2 例随裁决更新（边界文案锁新短版+LEGACY 存续；地点依赖重选断言保留、注入文本断言随功能移除翻转）。上游修复 panel-navigation 18→21 原生红。键 `20261106.229-5634f7367c631b03`（上游 11-05 已用 `.228`，按 §1.3 取 `.229`；bundle 7,128,073 B）。门禁数据：门禁1 43/43、门禁2 35/35、门禁3 全量 3193/3192+1skip（EXIT=0，首次全绿）、门禁4 金样与 SDC 逐字节一致 + SDC 侧 33/33；

- **v1.0.4+v1.0.5+v1.0.6 合并要点（2026-11-04，合并提交 `010e65a`）**：2 冲突（预判全中）——dist 重建、manifest 版本+键。六测试热区全部自动合并，本地核心资产零触碰（清洗器四件套/shared-body-wrappers/people-workspace 双文件/foundation-domain 审计确认在位）。上游主题：v1.0.4 重庆/香港/名古屋城市底图+园林庄园/环廊底图+城市别名；v1.0.5 地点资料归并/图钉交互/统一方形地图/本丸院落底图；v1.0.6 室内定位父树水滴图钉修复+同文材料精简+已归并方位不重复召回。键 `20261103.219-7a2aa56eb8fa52e9`（上游同日已用 `.218`，按 §1.3 取未用过的更大值 `.219`；bundle 7,112,424 B）。**门禁3 1 条上游原生红**：`tests/panel-navigation.test.mjs:37` 断言 `18张通用图`，实际文案「现有21张通用图」（`src/ui/help-guide.js:76`）出自上游 v1.0.5 `7d2d5a5` 改文案未同步测试——本地与 upstream/main 该测试逐字节一致、纯上游树同红（1/0/1），待上游修复，禁止本地代改。门禁数据：门禁1 43/43、门禁2 35/35（上游扩例 23→35）、门禁3 全量 3146/3145+1 红、门禁4 金样与 SDC 逐字节一致 + SDC 侧金样 9/9；
- **v0.10.0+v0.10.1 合并要点（2026-10-30）**：6 冲突（预判全中）——dist 重建、manifest 键、`panel-navigation` 整取上游（其 CSS 断言自修 + 自带 `waitFor` 取代本地 stopgap）、`settings-api` 上游 env-root 子测试结构 + 补回本地 `'../utils/tag-names.js'` 重写行、`v3-extractor-memory` 1000 楼夹具取上游 `mkdtemp`（tmpdir 代修退役，§2.1）、`v3-foundation-view` 两侧都要（本地跨聊天回执测试 + 上游三红例断言重写）。上游主题：**记忆转移**（导出/导入单人聊天记忆、64MB 分卷、随包 JSONL，`memory-transfer*` 七新文件；TT 端改按设置启用 IndexedDB core cache）、人物十楼粗扫基线化（历史楼恢复不再误判新增）。**17 条旧上游原生红全清零**；新红 4 条（transfer wrapper 漂移）已修 `76cabfa`（§2.2）；全量 2635 全绿、等价 144/144、金样逐字、settings-api 41/41；
- **v0.9.6~v0.9.9 合并要点（2026-10-27）**：4 冲突；上游四主题直通——身份读宿主聊天文件优先（图键不变、无需迁移）、分支继承改三指纹匹配（无二次清洗风险）、peopleTaskRouter 分域取消、诊断可复制；入口夹具 M0 覆盖（反事实 7 红/7 绿，§2.1）；键 `20261027.1-61c780ebc41c3a3c`；
- **v0.9.5 合并要点（2026-10-25）**：5 冲突（dist 重建、manifest 键 `.132`、settings.js、help-guide、settings-api 测试）；上游三主题直通——identityFacts 结构化身份简介（新 `src/v3/identity-brief.js`）、共享破限容器（settings.js 并集裁决 §2.3）、分支复制（需白鳥后端 0.1.2）；help-guide 上游 3 处收 + 本地 2 处保；settings-api 测试并集 + data: 重写清单去重；入口 mock 缺 processingPrompt 访问器代修（§2.1）；全量 +4 上游原生红（§4）；等价 144/144、金样逐字节；
- **v0.9.2~v0.9.4 要点**（裁决细节已沉淀 §2.1/§2.3/§3.1 与 §5.1，逐版本实录随 git 历史）：合并裁决遵循「fork 资产保本地 / 上游同向修复取上游 / 本地语义嫁接上游管线」三原则；v0.9.3 唯一实伤 = plugin-activity 双声明（§2.1，已删本地版）；v0.9.4 引号解析修复整体直通（`json-symbol-repair`/`compact-api-client` 非本地资产）；
- **v0.8.0 审计修复（2026-10-22~24，已随 `7729c3a` 提交）**：空地点依赖、知情边界预算、时间 disabled 快路径、跨聊天弹窗保存保护、地点 beforeIndex、前情回执重选与旧回执有界迁移（§2.2 ④）、清洗器嵌套平衡（§3.1）；取证 `docs/audit-v0.8.0-test-failures-remediation.md`；
- **本地性能修复（2026-10-07）**：`src/v3/recall-selector.js` 四项记忆化（§3.5 / §2.2 末条），语义零改动；取证全文 `docs/audit-recall-budget-loop-2026-10.md`，审计工具 `tools/perf-audit/`（其 `absolutizeImports` 兄弟清单含 `memory-exclusion.js`，跨版本对比按「存在才重写」）；

### 6.2 冲突实录补遗（AGENTS §2.1 外置）

#### 6.2.1 `production-entry-load`：上游代修与本地代修相撞（v0.9.3 / v0.9.5 / v0.9.9）

**上游补声明方式可能与本地代修相撞（v0.9.3 实录）**：v0.9.2 本地曾给上游漏声明的 `plugin-activity` 等补 real-module define，v0.9.3 上游自带 `plugin-activity` stub 声明（并借 stub 捕获活动源供断言）→ 同测试双声明、`modules.set` 后到覆盖，real 压掉 stub 打红「人物资料/生日变化仍触发时间更新」；本地 real define 只保留上游仍缺的 `internal-processing-prompt`/`memory-exclusion`/`shared-body-wrappers` 三例，上游已自带声明的必须移除本地版。

**v0.9.5 实录（同类缺口）**：上游 index.js 改调 `settings.processingPrompt()` 而自带 settings stub 未加该访问器（纯上游树同红）→ 本地代补 `processingPrompt: () => productionSettings.processingPrompt`，断言与夹具不动（v0.9.9 上游已自行补齐该访问器，本地代修**已删**，勿回植）。

**v0.9.9 实录（M0 夹具覆盖，本行最易错）**：上游把 `readyFoundationRecords` 重写为 `{ expectedFloors = 1, summaries = false }` 变体（供 `nativeBranch` 6 例的源聊天 3 楼+摘要），并把该处 `sanitizerOptions` 保持为 base 的 `keepTags:'content'`——**本地那一行落在重写区间内才报冲突，属「位置重叠」而非语义对抗**。裁决＝**上游结构全收 + 只把该值换回本地 `() => ({})` + 重写 M2 合同注释**。反事实实测（2026-10-27）：换回上游 `keepTags:'content'` 时本仓 M2 把无标签夹具正文剥空 → 每楼摘要重试 3 次 → `summaryCalls = 9 ≠ 3`，7 例全红；换回 M0 则 7/7 绿。**等价性论证**：本夹具正文无 `<content>`、无注释，M0 直通与上游宽松 keep 产出逐字相同的 canonical，故此处只换配置表达、不改被测语义。

#### 6.2.2 `v3-wiring`：v0.8.0 设置页挂载机制改写

上游把设置页挂载改为 `v3FoundationView.mount(managementMount, { page: 'management' })`，断言仍停在旧 `setPage?.('management')`（纯上游树同样红）→ 本地按上游实际机制改写断言，勿误判为本地回归。

### 6.3 v0.8.1+v0.9.0+v0.9.1+v0.9.2 合并实录（2026-10-24，合并提交 `c6ace7c`）

跨度 v0.8.1+v0.9.0+v0.9.1+v0.9.2、20 处冲突，按三原则裁决（fork 资产保本地 / 上游同向修复取上游 / 本地语义嫁接上游管线）。要点与全部持久性契约见 `AGENTS.md` §2.1/§2.2/§2.3/§3.1/§4.3/§5.1，此处只记取证数据：

- **清洗器三向分歧**：上游 `sanitizeStoryBody`（shared-body-wrappers.js，两仓上游逐字一致）对拍 40 例金样仅 13 例一致 → 保本地实现；文件照收勿改（跨仓对拍依赖）；上游注释对包裹符能力不采纳（本仓注释属 M0 卫生清理）。
- **共享容器 M0 存活**：上游在 store 创建期初始化共享容器（全新安装落到回退值 'content'）→ 本仓 `get()` 默认回填后初始化 + `wrappers()/updateWrappers()` 先经 `get()` + 写入用本仓归一化 + 迁移同步重置容器；`tests/shared-body-wrappers.test.mjs` 期望按本仓合同适配（全新安装断言 keepTags=''）。
- **上游同向趋同（取上游形状）**：地点 `beforeIndex`（type 限定）+空值返 null+旧空占位宽容、时间 disabled 快路径、schema 回显拒绝（isSchemaMetadataCandidate）、弱参考降级（namespace-scoped）、夹具模式（openDetails/await save/editorError）。v0.8.0 的 start-only 矛盾红随上游测试重写消解。
- **记忆化等价**：`verify-equivalence.mjs upstream/main` 直接对比因本地条件边界文案分歧 36/144——临时中和边界（改回上游长文案）后 **144/144 逐字节一致**，证明四项记忆化+recordsByValue+sameMaterial 对上游 v0.9.2 新语义完全透明。工具 `absolutizeImports` 补 `memory-exclusion.js`（存在才重写）。
- **基线**：纯上游 v0.9.2 = 2018/2012/6（其中 2 例为跨仓读 moon-SDC 的环境性红，合并树已绿）；合并树终态 **2076/2072/4**，4 红全部实证上游原生（依赖清单缺 4 新模块叠加人物→时间门控断言脱钩 ×1；foundation 反馈文案 ×3）。`normalizeTagRules` 去重两仓同步（`f7a426f`）。
- 产物：版本 0.9.2，缓存键 `20261024.129-658429a52fe9524a`；门禁 1 清洗器 43 例、门禁 2 22/23（1=上述上游原生）、门禁 4 跨仓金样 40/40。


### 6.4 v0.9.3 合并实录（2026-10-24，合并提交 `d8eac84`）

**上游跨度**：单发布 `f40b574`（7948af1..f40b574），主题「人物资料、头像与故事时间」：新模块 `avatar-generation`/`avatar-image-store`/`story-time-clock`/`v3/people-profile-material`；`people-workspace`+298、`entity-identity`+113、`time-engine`+118、`index.js` 生命周期改 APP_READY 回放。

**冲突（4 文件，全为轻量并集）**：
- `src/v3/memory-runtime.js` import 并集：本地 `extraOnlySanitizerOptions` + 上游 4 个 entity-identity 新导入（`deriveUserIdentityProjection`/`projectFloorMemoryIdentityReferences` 等）。
- `src/ui/settings/prompts-settings.js` import 并集：本地 `normalizeMemoryTagList` + 上游 `DEFAULT_AVATAR_PROMPT`。
- `manifest.json` 缓存键行（版本行已自动并到 0.9.3）；`dist/qqj-app.js` 重建。

**唯一实伤——plugin-activity 双声明（新教训，已沉淀 §2.1）**：
- v0.9.2 时本地给上游漏声明的 4 个纯模块补 real-module define（`plugin-activity`/`internal-processing-prompt`/`memory-exclusion`/`shared-body-wrappers`）。
- v0.9.3 上游给 `plugin-activity` **自带 stub 声明**（并借 stub 捕获 `pluginActivitySources` 供 1213 行断言）；同测试内两个 define，`modules.set` **后到覆盖** → 本地 real 压掉 stub，人物→时间批次链路断（`timeBatches` 0≠1，`production-entry-load:1088`）。
- 归因过程：纯上游 v0.9.3 worktree（junction 链 node_modules）22/22 全绿 → 排除上游原生；「合并树 vs 纯上游 diff」显示链路 src 全逐字一致，仅测试文件多本地 real define → 删本地 `plugin-activity` define（保留上游仍缺的三例）即 23/23。
- 教训：**上游补声明的方式可能与本地代修相撞**；上游对同一缺陷自带修复时，本地代修从「资产」变「冲突源」，合并后须复核对同一 specifier 是否双声明。

**上游 v0.9.3 修复的旧红**：v0.9.2 的 4 上游原生红之一「生产入口行为接线：人物资料/生日变化仍触发时间更新」在本版被上游修复（重写人物资料链路时补齐装配）；门禁 2 由 22/23 回到 23/23。

**基线对照（isolation=none, concurrency=1）**：
- 纯上游 v0.9.3 Windows 树：**2086/2076/10**。其中 2 例环境红在合并树已绿：跨仓 settings 预设例（需 moon-SDC 兄弟仓）、1000 楼夹具 POSIX `/tmp` 路径（`D:\tmp` ENOENT——正是 §2.1 本地 tmpdir 代修所修，复跑 2 次确定性复现，非漏窗）。
- 合并树：**2144/2136/8**（+58 本地测试）。8 红**全部**含于纯上游 10 红集合：`v3-extractor-memory` ×4（时间状态字段具名纪年配对/增量千事索引共用/root 保存失败跨楼复用/历史楼顺序提取带时间——v0.9.3 上游自身新引入）+ `v3-foundation-view` ×3（v0.9.2 延续）+ `v3-people-workspace` ×1（取消选择迟到结果）。**零合并引入回归**。

**门禁终态**：①清洗器 43/43；②生产入口+装配 23/23；③全量 2136/2144（8 上游原生红）；④跨仓金样 40/40 逐字一致 + `verify-equivalence.mjs 7b8331d` **144/144 逐字节**（上游对 recall-selector 仅 2 行改动，记忆化透明性无需中和法）。

**本地资产复核（合并后 grep 实证在位）**：settings.js M0 三件套（共享容器初始化后置/wrappers 先 get/迁移重置）、extraOnly 三调用点、foundation-view 三处 invalidate（含 981 行弹窗 chatId 守卫、2253 行 rebuildChatId 捕获）、people-profiles-view:149 peopleProfileSaved、help-guide 两处文案、extractor record 单数+兜底顺序+namespace 早退、bootstrap recallRuntime 双注入、time-runtime 三元快路径、四项记忆化+recordsByValue+sameMaterial 别名。

**产物**：版本 0.9.3，缓存键 `20261024.130-9a9cb2f6e43e7773`（当日序号已用 .128/.129，上游同日 .90 不占本仓序列）。


## 7. UI 迁移实录：v0.8.0 覆盖型迁移（`v3-foundation-view.js`）

上游把本楼记忆编辑器从 `renderMemoryFloor()` 内联 `if (draft) {…}` 块抽为独立 `openMemoryEditor(floor, state, key, draft)` **弹窗**（`customImpl` + `qqj-editor-dialog` + 局部 `draw()` 重绘），并把卡片体改为惰性 `buildBody()`；**冲突块下游的公共代码引用上游新引入的 `currentState`**，故必须整体取上游结构。**「并集」在此类冲突上是错的**：`openMemoryEditor` 作为新函数会自动合入并 `drafts.set(key, draft)`，保留本地内联块会同时渲染两份编辑器，且缓存失效只挂在内联路径上 → 弹窗保存后静默不失效。正确做法是**迁移**：取上游结构，把 `recallRuntime?.invalidate?.('manualMemoryEdit', 'manualMemoryEdit', { clearPersisted: true })` 移植进 `openMemoryEditor` 的 `run(…).after` 回调。判据：先 `git grep` 特征串确认上游是「删除」还是「搬迁」，再查基线确认本地块是「新增定制」还是「保留旧行为」。**该 after 回调须先比 `nextState?.chatId === state.chatId`（保存发起时的聊天）才执行清理联动**（2026-10-24）：否则 A 保存期间切到 B，A 的完成回调会误删并保存 B 的回执。

## 8. 维护约定

- 新的逐版本合并详情写入本文件新版本节（§9 之后按版本追加）+ 卷首索引表加一行（≤120 字符）；冲突实录与上游原生红代修实例写入 §5 / §6.2；UI 迁移写法写入 §7。
- 契约改动写 [`fork-contracts.md`](./fork-contracts.md) 对应条目（含「勿回植速查」表）；根 `AGENTS.md` 状态块只原地更新当前值，**禁止追加历史叙述**。
- 正文中残留的旧 `AGENTS §N` 编号按 fork-contracts.md 卷首对照表解析；新写内容一律用新文档路径与节名，不再使用 AGENTS §N 写法。

## 9. v1.1.7~v1.1.16 合并（2026-11-13）

上游 `e9055d1`，合并范围 v1.1.7~v1.1.16。预判的 5 个冲突均命中：`dist/qqj-app.js` 重建；manifest 版本取 1.1.16 并重建缓存键；`src/v3/user-input-source.js` 保留上游 `selectUserStabilityAnchor` 与本地 `extraOnlySanitizerOptions`；`tests/v3-foundation-view.test.mjs` 并存本地回执保存回归与上游异步激活回归，并按上游更新“待登记”断言。

上游更新涵盖独立记忆管线、地点地图/来源选择、召回与地基修复、面板移动端输入几何，以及人物/向量索引和诊断能力；本地 §3.4 的 `recall-runtime` 与四项 recall-selector 记忆化继续保留。Vite 8.2.2 构建产物 6,596,867 B，SHA-256 `6c17d3371ed900c4ac6d24819c8d776d837d8b13cd1634fd75c5b877ca906cf7`。缓存键取当日未用序号 `20261113.299`，完整键 `20261113.299-6c17d3371ed900c4`。

验证：构建通过；金样 43/43、生产入口与装配 35/35。合并树全量 3695 项：3677 通过、17 失败、1 跳过；纯上游全量 3644 项：3622 通过、22 失败。合并树失败全部包含于纯上游失败集合（无新增红项），本地原生修复使 5 项上游红转绿；失败细节为上游行为/断言不一致，未改写业务行为。

## 10. v1.2.0 合并（2026-11-14）

上游 `5407522`（单发布提交，v1.1.16→v1.2.0）。`git merge-tree --write-tree main upstream/main` 预判 6 处冲突，实际合并**全部命中且无额外冲突**：`dist/qqj-app.js`、`manifest.json`、`src/ui/inline-projection.js`、`src/v3/time-body.js`、`tests/qianchuang-view.test.mjs`、`tests/v3-cse.test.mjs`。

**分包构建（v1.2.0 最大结构变化）**：上游新增 `tools/build.mjs`，把 `qianchuang-map-assets` 与四个 `qianchuang-*` UI 模块拆成 `dist/qianchuang-static-<hash>.js`；`vite.config.js` 改 `emptyOutDir:false` + `codeSplitting.groups`；`package.json` build 改 `node tools/build.mjs`。构建器逐文件比较字节、未变产物保 mtime/inode，稳定素材先于入口写入，失败不提前替换旧入口。本地无相关源码定制，构建出的分块与上游同名同 SHA（`qianchuang-static-yL4fQlU6.js`，2,136,068 B，`5f2c60c1…`），主入口 3,202,379 B（`010f29e1…`）。**注意**：入口测试 `modules.size === 2`、主入口相对导入只能指向该分块；`emptyOutDir:false` 会保留历史 dist 文件，重建前应清理旧 `qianchuang-static-*.js` 以免夹带。

**逐冲突裁决**：
- `dist/qqj-app.js`：删除冲突产物与旧分块后 `npm run build` 重建，不手工解。
- `manifest.json`：版本取 `1.2.0`；缓存键取 `20261114.333-010f29e1abf45db6`——上游 11-14 已用 `.332`，按全局递增取未用更大值 `.333`（`git log --all -S '20261114.'` 复核）。
- `src/ui/inline-projection.js`：本地「冻结回执全历史可投影」白名单并集 + 上游 v1.2.0 新增 `RECALL_COMPACT_KNOWLEDGE_GUIDANCE` 与无前缀短版字面量 → 8 条并集；上游其余解析改动（共享组 `表达者/接收者/内容`、`[已表达信息及接收范围]`、`qianshi` 边界段跳过）照收。
- `src/v3/time-body.js`：保留本地 `controlSource`+剥壳投影+5 参 `sanitizerOptions` 签名，嫁接上游「`timestamp.text` 存在即采用（incomplete 也保留部分日期/钟点）」判定；上游其余 `ambiguous && !clock.text`、`clock.meta.date` 基准处理自动合并。
- `tests/qianchuang-view.test.mjs`：import 并集（上游 `projectQianchuangSnapshot` + 本地 `resetQianchuangMapCatalogForTest`）。
- `tests/v3-cse.test.mjs`：`runtimeHarness` 签名并集（上游 `identityProjectionProvider` × 本地 `sanitizerOptions`），运行时注入保留本地 `() => sanitizerOptions`（默认 `{ keepTags: '' }`），不取上游 `{ keepTags: 'content' }`。

**上游主题**：人工内容优先与故障续做（单楼/人物/地点/时间分链隔离、向量索引复用分片、千事收尾）、双丝网（旧情境+新经历归纳）、地点初始化/整理分离与当前位置、地图底图统一与素材许可、时间读取/身份准备/分支历法继承、大档批量读写与核心缓存、`readContext` 公开参数（`focusQuery`/`participantNames`/`maxSummaries`/`summaryCharacters`/`recentSummaries`）。召回侧新增：`RECALL_KNOWLEDGE_GUIDANCE`/`RECALL_COMPACT_KNOWLEDGE_GUIDANCE`、冻结回执按活文本刷新知识边界、人工 CSE/时间冻结刷新、千事删除状态不可用时 `sessionOnly` 临时注入、`receiptMaterial` 重签点扩展——本地 §3.4 的见证 6 参/invalidate 三参/密封点重签与四项记忆化+recordsByValue+sameMaterial 均无行级交叠，自动合并后逐项 grep 在位。

**验证**（审计工作树 + 真实主仓路径复核，合并提交 `29f6ac0`）：
- 门禁 1：清洗器金样 43/43；门禁 2：`production-entry-load`+`v3-wiring` **45/45**（上游由 35 扩至 45，含分包构建四例）。
- 主仓全量 4114 项：**4113 通过、0 失败、1 skip 全绿**。审计工作树曾现 3 红，均为环境：`tauri-backend` 两例 `ENOTEMPTY` 清理竞态（重跑换例复现，AGENTS §4 已知偶发）、`共享父级算法整体故障` 的 node_modules junction 跨挂载点不可遍历（主仓同例通过）；主仓复跑全部消失。
- 等价对 `5407522` **144/144 逐字节一致**；审计工具 sibling 清单已补 `recall-text.js`（否则 `RECALL_KNOWLEDGE_GUIDANCE` 导入在 scratch 目录 MODULE_NOT_FOUND）。
- `settings-api`/`settings-modules`/`shared-body-wrappers`/`inline-renderer` 158/159 +1 skip 全绿；本地资产清单（§3.1/§3.4/§2.2）逐项 grep 在位。

## 11. v1.2.1 合并（2026-11-15）

上游 `50e6282`（单发布提交，v1.2.0→v1.2.1）。`git merge-tree --write-tree` 预判 3 处冲突，实际合并**全部命中且无额外冲突**：`dist/qqj-app.js`、`manifest.json`、`README.md`。**冲突面较 v1.2.0 大幅收窄**：本轮上游未触碰召回/清洗/时间链路（`inline-projection`、`time-body`、`recall-*`、`v3-cse` harness 零冲突）。

**逐冲突裁决**：
- `dist/qqj-app.js`：`node tools/build.mjs` 重建。静态素材分块上游未动，与本地逐字节同 SHA（`qianchuang-static-yL4fQlU6.js` 2,136,068 B `5f2c60c1…`）；主入口 3,209,547 B（`166bc8e6…`）。重建幂等复核 0 writes。
- `manifest.json`：`version` 随上游自动合并为 `1.2.1`；缓存键取 `20261115.344-166bc8e6d0c9b3da`——上游 11-15 已用 `.343`，按全局递增取未用更大序号 `.344`。
- `README.md`：整体取上游新版（版本历史迁出至 `docs/history/versions-before-0.8.0.md`，README 改文档导航+功能清单结构）。本仓 README 唯一本地行（0.3.0 清洗说明）随旧结构移除，其语义（清洗只作用于 AI 正文；用户输入与世界书条目不受保留标签影响）迁入 `docs/troubleshooting.md` 清洗小节补一句，fork 语义不丢失。

**自动合并语义复核（12 个双方共改文件）**：`extractor.js` 上游改动在 import/schema/prompt-67/`semanticSource`/父链裁决区（≤1730 行），本地故事钟兜底顺序与 `record` 排除在 2000+ 行，无交叠；`v3-foundation-view.js` 上游仅调 `currentSituationLine` 子元素顺序，本地 chatId 守卫 invalidate 在别处；`production-entry-load.test.mjs` 上游改 ttStore 四路并发夹具+version 断言 1.2.1，本地 M0 注释/receiptFingerprint/define 真模块不同区域；`production-dist-branch.test.mjs` 上游 `await handler()`+bridge 断言 vs 本地 health stub——**触发 §2.1③ 代修退役**（见下）；`troubleshooting.md` 合并树保留本仓两栏清洗段。§3.4 三资产（见证 6 参/invalidate 三参/密封重签）与四记忆化+recordsByValue+sameMaterial 本轮上游零接触，合并后 grep 在位；`foundation-domain` SANITIZER_VERSION v2 与缺省 `keepTags:''` 不变。

**§2.1③ 代修退役 1 例**：`production-dist-branch.test.mjs` 的 health stub（v0.7.14+v0.7.15 era 代修，见 §5 表）如今遮蔽上游自带路由（上游路由在 `/api/backends/` 检查之后、显式声明 `recordBatchRead:false`/`recordIdList:false`）→ 按契约删本地保上游，单测 3/3 复核。

**§2.1 夹具适配 4 例**：上游四个新地点标签测试（`地点标签贯通原摘要保存冷读…`、`单地点标签基础来源…`、`泛称房里与标签具体厢房…`、`坏地点标签局部隔离后…`）的原始消息带 `<location>…</location>` 标签并依赖其清洗器缺省剥除；本仓 M0 合同保留标签 → harness 显式 `sanitizerOptions: () => ({ extraTags: 'location' })`（与上游缺省行为逐字等价，不动清洗器缺省行为；与同文件 2434/2631 既有适配同型）。未适配前症状：mock 内 `assert.equal(p.canonicalContent, body)` 抛错 → 提取失败 → 快照无地点（`assert.ok(room)` 红）。

**上游主题**：TT 大档四路批写（`tauri-backend` `record-batch` PUT：≤64 条/1MiB、`WRITE_CONCURRENCY=4`、逐条版本校验、root 于全部引用记录保存后发布、取消后写入收拢；`backend-client` 删 `useTauri→null` 短路改走真批量协商）；核心缓存小批写事务（`PUBLISH_BATCH_SIZE=64`/1MiB、读路径 900ms/慢写 5s 双预算、删 `publishUnavailable` 全局熔断——单次发布失败不再永久禁用后续发布）；inspect 缓存复用放宽（`cache.root.chatId` 匹配即复用已校验资料并保留 `graphReviewReason` 待核原因，不再要求 `cacheMatchesCandidates`）；启动不再以临时零楼数重置自动清理基线（`storage-management` 等 snapshot ready）；CHAT_CHANGED fire-and-forget（宿主不再被后台准备阻塞）；地点 `locationReference` 证据链贯通（place-foundation/evidence/extractor prompt-66→67、semantic-compiler-37，标签只证地点身份与地址层级、不证在场/知情/篇末位置）；设施别名短榻/矮榻；地图头像尾巴钳位 34→25、当前情境标签段末排版、设置启用项字号。

**验证**（合并提交 `f73017f`）：
- 门禁 1：清洗器金样 6 块 0 失败（43 例）；门禁 2：`production-entry-load` **45/45**（含上游新增 TT 四路批写与 root 发布顺序测试）。
- 主仓全量 **4167 项：4166 通过、0 失败、1 skip 全绿**（v1.2.0 基线 4114 → 上游净增 53 项）。首轮曾现 `v3-extractor-memory` 2 子测红，即上述 4 例夹具适配的其中两例，适配后该文件 779/779。
- 等价对 `50e6282` **144/144 逐字节一致**（`recall-audit` sibling 清单本轮无需扩充，上游未动召回侧）。

## 12. v1.2.1 后本仓修复与文档重整（2026-11-15，非合并）

### 12.1 地点标签证据闸门（`31dbeea` + 边界精化 `76c435a`）

用户实测报告的缺陷：默认 M0 下 `<location>甲馆·客房</location>你离开客房，来到码头。` 中模型只引标签内部文本即通过正文证据校验，人物位置被存成 confirmed（复现 positions=1）。根因：M0 直通保留标签于 canonical，而上游缺省清洗剥除——上游证据层从不需要面对这段文本；提示词澄清不可消除，须证据校验层兜住。

修复（契约详见 fork-contracts 一、地点标签证据闸门）：`place-evidence.js` 新增 `locationTagRanges`/`isNarrativeSpan`/`narrativeOccurrences`，extractor 三处消费点（`segmentOccurrences`/`sourceContentFor`/`semanticSource`）+ place-foundation 正文行过滤；**引文整体落入闭合标签块（含标记）才拒绝**——跨界/整楼引文放行，`locationReference` 通道与世界书/角色卡来源不过滤，只过滤匹配不改写内容（存储 quotedText/occurrence 仍逐字对齐 canonical）。

边界精化（用户复审报告触发）：11 形态探针对齐 `readMemoryTagBlocks`——带空格/属性"自闭合"（`<location />`，属性段吞斜杠）上游解析器本就按开标记处理（同源怪癖，故意保持同判，不单侧改自闭合语义）；真实失配仅截断类（`</wrapper>` 就近同名闭合丢弃内层 location 开标记后，原简易栈仍配对出区间→误拒叙事），`locationTagRanges` 升级为 `parseTagTokenTree` 全栈镜像后块级完全对齐。

验证：place-evidence 17/17、v3-extractor-memory 783/783、门禁2 entry+dist-branch 48/48、全量 4173 例 4172 通过+1skip（多轮全量的唯一失败均为已载 tauri `ENOTEMPTY` 同类偶发，单跑即过）、等价 144/144；键 `.345-52a19e010be0698b` → `.346-f08732aa6e8add6e`（分块 SHA 不变）。

### 12.2 发布说明补齐与文档重整

- **迁移重置发布说明**（用户复审建议）：存量纯 `content` 的 keepTags（含主动配置，无法与旧默认回写区分）会被一次性重置为空——CHANGELOG 1.2.1「本仓说明」与 troubleshooting 清洗小节注明原因与重配路径；fork-contracts §3.3 四边界措辞澄清。
- **记忆化容量策略关注点**（用户复审标记）：`compactMemo`/`preparedMaterialMemo` 两处模块级 Map 各限 20 万**条目数**、达限整体清空，长档驻留内存不稳——记 fork-contracts §3.5「容量策略注意点」，后续实测峰值堆内存再议按总字符/token 限额或 LRU（届时改动须先过等价门禁 144/144）。
- **文档重整**（本节所述结构调整）：AGENTS.md 62KB 瘦身为 ~4KB 入口（红线/文档地图/门禁/当前状态），逐文件契约外移 fork-contracts.md、合并流程外移 merge-playbook.md，本文成为合并实录唯一存放处（卷首索引表承接旧 AGENTS §5.1，§8 归位至 §7 之后）；fork 本地文档归拢 `docs/fork/`（本文 + 两份 audit + 两份新文档），其余 `docs/**` 为上游产权（含 `docs/superpowers/`，勿搬动）。
- **用户独立复审结论**：全量 4173 项 4172 通过 / 0 失败 / 1 skip 全绿一次；等价 144/144；持久回执清理核验拿到宿主聊天对象引用（非脱宿快照副本）；56 文件差异判定为有边界、可解释的 fork 定制，无已证实功能回归。

## 13. v1.3.0（2026-11-17，合并提交 `22f713d`）

上游 `8c5f8c9` 发布 v1.3.0。四处冲突均按语义并集处理：生产入口夹具保留本地 M0 直通 sanitizer 合同并并入上游 numeric CSE fixtures；楼卡测试同时保留本地旧知情边界兼容与上游量化/纯时间投影覆盖；manifest 采用上游版本并在正式构建后更新缓存键；dist 由 Vite/Rolldown 重建，稳定素材分块字节未变。

主要上游能力：CSE 可选量化值贯通归一、验证、记忆状态、召回 DTO 与公开上下文，紧预算仍优先保留原状态文字；生产召回遇有效操作期间底层 fetch/SSE AbortError 时停止正文派发；故事钟接受长签名。协议仍保持 schemaVersion 1，构画消费者继续读取格式化文本，无需跨仓 API 迁移。

一条上游旧票测试仍断言 `约定：`，而上游已将 `scheduledTime` 明确标为 `计划时间：`。按避免把计划误称承诺的语义更新断言；相关 582 项召回、楼卡、生产入口与量化 CSE 定向回归全过。全量首轮 4206 项中 4202 通过、3 项为该断言的父/子失败、1 skip；默认 runner 的子进程隔离被沙箱拒绝，进程内模式可运行。bundle SHA-256 `365521faffc9bb54008a4de55a37c7136f1b1dfca83aa484abd90e7f3cabb139`，缓存键 `20261117.356-365521faffc9bb54`。

## 14. v1.3.1（2026-11-21，合并提交 `98de638`）

上游 `9b46b36` 发布 v1.3.1。两处物理冲突（预判全中）：manifest 缓存键（`20261121.362-a74100f4fcd7d528`，主入口 SHA-256 `a74100f4…`，稳定素材分块未变）、`dist/qqj-app.js` 由 Vite/Rolldown 重建。其余 7 个上游改动文件（cse-engine/public-memory-bridge/qianshi-domain/recall-{llm-selector,runtime,selector,source}）3-way 自动合并，逐文件与上游版本 diff 核验：差异仅限既有本地增量——四项记忆化锚点（compactOf/stableKeyMemo/preparedMaterialMemo/entityDerivedCache）全在上游未触碰区；回执三件套（见证 6 参向前截断/invalidate 三参/密封点活版本重对齐）与 receiptMaterial qianshiDeletionWitness 行逐行在位；cse-engine extraOnly 钩子与各测试文件本仓适配完整存活。上游 selector 未新增 import，perf-audit sibling 清单无需扩充。

上游能力：生图提示词按正文清洗规则进入召回帧键（`liveRecallFrameKey` 带 `sanitizerOptions`，MESSAGE_EDITED 期间生图块编辑不再判 narrativeChanged）；预设清空用户输入时优先复用冻结回执、无票抛 `V3_RECALL_QUERY_EMPTY`（不可重试）；正文守卫去掉 rawContent/rawFingerprint 只留 canonical 指纹；选材对照同楼用户原文核对金额/地点细节；双丝网复核自动性格重复；公开桥新增按楼就绪订阅接口（getReadiness/subscribeReadiness）。

三条上游新增/改写用例依赖其宽松 keep 语义，均按 §2.1 适配（裁决记录见 fork-contracts 一、召回链路条）：①「排除图块编辑继续原召回」夹具种子 `keepTags:'content'` → `keepTags:''`+`extraTags:'bbi_image'`——本仓 M2 合同下无标签正文 canonical 被整体剔除，容器种子生效后的 foundation 复扫得空 canonical 候选 → stableCountMismatch → needsReview 卡死（纯上游树同测试 1/1 绿坐实）；测试意图（生图块编辑不改帧键）由 extra 清洗完整覆盖。②「用户来源仅按本轮R/P读取清洗」的 `projectRecallSource(…, {removeTags:'noise'})` → `{extraTags:'noise'}`——`removeTags` 并非上游清洗器真实选项（全树仅该测试出现），上游靠缺省 keep='content' 丢弃非 keep 标签，本仓等义 M1 extra 输出逐字一致。③「已记忆近期AI只接受同楼同swipe的净正文等价变化」五场景 harness 同款改 M0——无标签正文 + canonical==raw 预置指纹，M2 剔除致 coveredRefs 失配。**工程教训**：本次诊断期间在主树用 `git checkout <branch> -- <paths>` 做 bisect，该命令会连同暂存区一起覆盖，一度破坏合并结果的 index（后经 `merge --abort` 重做闭环）；二分类操作必须一律在临时 worktree 进行。

验证：生产入口+装配 54/54；recall-local-guards 9/9；金样 43/43；等价对拍 vs `9b46b36` 合并前后各 144/144；全量 4264/4263/0fail+1skip 全绿。本次同时补齐 v1.3.0 漏跑的等价门禁（脚手架缺 cse-quantification.js 重写致对拍报 ERR_MODULE_NOT_FOUND；补齐后对 `8c5f8c9` 144/144）。

## 15. v1.3.2（2026-11-22，合并提交 `5dbc86f`）

上游 `5bc0db8` 发布 v1.3.2。三处物理冲突（预判全中）：manifest 缓存键（`20261122.367-a807d93d074eb5a5`——序号接上游发布键 `.366` 全局递增；主入口 SHA-256 `a807d93d…`）、`dist/qqj-app.js` 由 Vite/Rolldown 重建、`docs/troubleshooting.md`（上游在「摘要里缺正文」节新增「正文未识别」说明段、与本仓增补改写段相邻）——裁决为上游新段 + 本仓改写段双保留。其余 8 个碰撞文件 3-way 自动合并，逐文件与上游增量比对：差异恰为本仓资产（foundation-view invalidate 三联动 11 行、cse-engine extraOnly 世界书隔离 4 行、foundation-domain SANITIZER_VERSION/M0 缺省 4 行），其余逐字节一致；v1.3.1 三处 §2.1 适配（entry-load wrapperSeed、v3-recall 两处）逐点在位。上游未动 recall-selector 与清洗器，等价脚手架与金样均无需改动。

上游能力：正文识别反馈（raw 非空而清洗后为空 → `emptyAfterSanitizing` 诊断，contentIssues 带 chatId 作用域与生成生命周期过滤、合并提醒一次、修正后消退，UI 卡片红色态）；双丝网（CSE 须提交复核后完整情境，`noMaterialChange` 文案改「沿用前态」，测试夹具统一换 `reviewedCsePacket` 助手）；千事统计（「不计入记忆」楼不再计入待处理覆盖）；千窗修订（地点人工修订校验/读取对齐当前 chatId+narrativeGeneration，剧情楼建立前修订不再误判）。

九处上游新增用例依赖其宽松 keep 语义（`<story>` 非保留标签整块剥除→canonical 空），均按 §2.1 适配（记录见 fork-contracts §3.1「正文未识别族」）：`tests/v3-foundation.test.mjs` 直连域 2 例种子 `extraTags:'story'`；`tests/v3-extractor-memory.test.mjs` 通知/生命周期 7 例——六例缺省 M0 harness 加同款种子，「合并提醒一次」例种子变量 `keepTags:'content'` 改 `extraTags:'story'`（M2 keep='content' 会把无标签健康尾楼剔空反标记新问题 → 去重断言 2≠1；切换机制同构映射），「保留marker」例前半段 keepTags 切换在本仓 M2 语义恰好同构保持原样、仅后半段大批坏楼 harness 加种子。extractor 7 例经纯上游临时 worktree（`5bc0db8` + junction）归因 7/7 绿坐实非上游原生红；foundation 2 例在评估阶段预判同根因、适配后单跑绿坐实。

验证：生产入口+装配 54/54；recall-local-guards 9/9；金样 43/43；等价对拍 vs `5bc0db8` 144/144；跨仓 settings-api 47/47；全量 4296 项/4295 通过/0 失败/1 skip（三轮全量并集：首轮 7 红全为宽松 keep 族、适配后单跑与次轮全绿；次三轮各随机命中 1-2 例已知 TT ENOTEMPTY 临时目录竞态、受害者用例名每轮不同且单跑全绿，见 merge-playbook §4）。

## 16. v1.3.3（2026-11-24，合并提交 `e921b9d`）

上游 `30a4a40` 发布 v1.3.3，两个能力：**召回中断**——本轮选材被另一笔生成接管时，`intercept` 记录被接管轮的 `hostAbort`，若其仍在 `selecting` 阶段且未停止则同步停止原轮正文并提示「本轮召回被另一笔生成打断，请重试」，同时修正接管 continue 的 chainId 结束归属，后继生成沿自己的流程继续；**摘要人物**——新增 `src/v3/memory-participants.js`（`buildMemoryParticipantDirectory`/`memoryParticipantsForDisplay`/`parseMemoryParticipantNames`），`memory-runtime` 的 `projectMemoryEntities` 统一实体投影（群体目录不再依赖空间事实、人物恒投影且带 `memberEntityIds`），`entity-identity` 增 `includeMemberEntityIds` 开关，摘要详情/楼内卡/编辑框显示群体原名，编辑名单保留原群体身份与证据（同名个人/群体并存、含顿号群体名不被拆散、明确空名单清引用）。

两处物理冲突（预判全中）：manifest 缓存键（`20261124.370-840b0f58573be91e`——全史序列 361→366→〔本仓 367〕→369，368 全库未用，接上游 `.369` 取 `.370`；主入口 SHA-256 `840b0f58…`）与 `dist/qqj-app.js`（Vite 8.2.2/Rolldown 重建，日志「写入 1 项，保留 1 项未变产物」）。稳定分块 `qianchuang-static-yL4fQlU6.js` 与上游同名同 SHA，未生成本地分叉。`CHANGELOG`/`README` 自动合并（1.3.3 节 + 本仓 1.2.x 补丁段双保留）。

八个自动合并文件逐文件 §6 核验（方法：合并前本地 delta 与合并后「本仓 vs 上游」差异行集合比对）：`recall-runtime`、`v3-foundation-view`、`inline-projection`、`production-entry-load`、`v3-extractor-memory` 五者差异集合 **md5 逐一相同**——合并结果＝上游全量 delta ＋ 恰为本仓资产行，无静默吞并、无过时适配残留；`entity-identity`/`memory-runtime`/`memory-participants` 本仓未改，合并后与上游逐字节一致。`troubleshooting` 本轮上游未动。

上游新增 15 例（`memory-participants.test.mjs` 3 例 + extractor「摘要参与者」6 例 + entry-load 重叠选材 3 类型×2 入口 6 例）**首次免 §2.1 种子适配**：夹具正文均为无包裹标签文本，本仓 M0 直通的 canonical 与上游宽松 keep 结果等价，全部直绿；无上游原生红，`fork-contracts` 无需改动。

验证：生产入口+装配 **60/60**（+6 新例）；recall-local-guards 9/9；金样 43/43（跨仓 SHA-256 `a61361cb…` 一致）；等价对拍 vs `30a4a40` 144/144（上游未动 `recall-selector.js`，脚手架未改）；跨仓 settings-api 47/47；全量 **4311 项/4310 通过/0 失败/1 skip**——单轮即全绿，本轮未命中 TT `ENOTEMPTY` 偶发（基线见 merge-playbook §4）。

## 17. v1.3.4+v1.3.5（2026-11-29，合并提交 `f1ad877`）

上游三笔：`7c22583` v1.3.4 任务/召回/操作说明文案与状态名（help-guide 大改、`qianshiRejudge`/`qianshiHistory`/`deletingPerson` 阶段名、statusCopy 增 `excluded`/`archived`）；`f768600` v1.3.5 **同楼重 Roll/滑动/续写复用旧事回执**——`persistedReceiptValid` 撤 `pluginVersion` 与 `placeWorkspaceDependency` 校验（兼容的插件升级可沿用有效回执，伪造发布号仍被签名拒绝），人工变化注入头统一走新 `recall-text.js#manualCseChangePrefix`，新增 `nameKind: temporary|stable|named`（extractor prompt v69、`entity-identity` 增 `automaticNameEntityIds`、`people-workspace` 出场计数改按证据楼）与新模块 `src/ui/people-visibility.js`（千人/双丝网「更多人物」默认收起单楼临时人物，可展开/搜索后设重要，揭名沿原实体、人工姓名优先）；PR #14（`f6c7a3b`/`5c12db0`）TauriTavern 2.5 讯飞代理授权提示与取消授权识别。

三处物理冲突（预判全中）：manifest（版本 `1.3.5`、键 `20261129.376-a78be2d9ba7bbb4d`——全史序列 …367〔本仓〕→370〔本仓〕→371→374→375 上游，接 `.375` 取 `.376`；主入口 SHA-256 `a78be2d9…`）；`dist/qqj-app.js` 重建（日志「写入 1 项，保留 1 项未变产物」，稳定分块 `qianchuang-static-yL4fQlU6.js` 与上游同名同 SHA）；`tests/production-entry-load.test.mjs` **本轮首次冲突**——单一 hunk 在 `readyFoundationRecords` 夹具块（上游新增 `temporaryPeople` 分支与本地 M0 适配同区），裁决＝保留本地五行 M0 注释与 `sanitizerOptions: () => ({})`、接上游 `temporaryPeople ?` 分支与 `manifest.version → 1.3.5`，手解后与上游全文件差异恰为本仓既有适配集（M0 夹具、回执重签、`keepTags:''` 种子、真实模块 define 代修）。

§6 核验：14 个自动合并重叠文件（`CHANGELOG`/`troubleshooting`/`help-guide`/`inline-projection`/`people-profiles-view`/`v3-foundation-view`/`extractor`/`recall-runtime`/`recall-selector` + 5 个测试文件）行集合 md5 逐一相同；唯一例外 `tests/v3-recall.test.mjs` 归因为**上游吸收**——v1.3.0 本仓旧适配「约定→计划时间」断言，上游 v1.3.4 已把注入文案本身改为「计划时间：」，合并后该行与上游逐字一致，差异集合其余逐行相同（含 hunk 行号偏移）。上游改动而本仓未涉的文件（panel/qianshi-timeline/storage-management-view/vector-api 等 32 个）与上游逐字节一致。本仓三件套（见证 6 参、invalidate 三参 + `clearPersisted`、密封点活版本重对齐）经 md5 与重建 bundle 双重确认在位；上游撤版本校验与本仓重签正交（重签针对 root 推进后回执自洽），资产无退役。

门禁：金样 43/43（跨仓 SHA-256 `a61361cb…` 一致）；生产入口+装配 **61/61**（+1 临时人物端到端例）；recall-local-guards 9/9；跨仓 settings-api 47/47；等价 **144/144 对 `757e5cc`**（本轮基准随上游 tip 切换——上游重构了人工变化前缀，对旧基线 `30a4a40` 会假红）；全量 **4360 项/4357 通过/2 失败/1 skip**，唯二红同属 Windows 临时目录清理 `ENOTEMPTY` 偶发家族（`tauri-backend` TT permanent deletion + entry-load 分包构建稳定性，单跑均 1/1 与 51/51 绿；偶发家族范围由 TT 一处扩为两处，归因见 merge-playbook §4）。上游新增 49 例（含 t.test 子例：跨发布复票 10 型、伪造票 7 型、人工变化 4 动作、临时人物 5 例等）在 M0 缺省下直绿，本轮免 §2.1 新增适配；`fork-contracts` 无需改动，上游未动自家 `AGENTS.md`。

## 18. v1.3.6（2026-12-01，合并提交 `44f2a59`）

上游 `ecfce30` 单发布 v1.3.6，改动面为本仓历轮最大（38 文件、+10062/−8163，bundle 占大头），直接重写召回选材与运行时。能力：**召回上限可调**（`recallTokenLimit` 800–32000 token、默认 8000、全聊天共用；`settings.js` 新增 `normalizeRecallTokenLimit` + 默认值，`index.js` 接线，`recallBudget` 改动态上限，`recallReceiptSelectionLimits` 对 v34 返回上限 128000 字符/32000 token）；**旧线背景**（新增 `src/v3/recall-background.js#appendRecallBackground`，经 `recall-llm-selector.js` 在 `selectRecall` 后接线；`historySelectionContext` 增返 `floorMemories`，`selectedFloors[].backgroundRefs`/items `backgroundLineId`，余量补不同旧线起始与最后进展）；**互动关系优先**（`recall-selector` 新增 `distinctCseChanges` 折连续跨楼重复、`foregroundCseDirections` 双向近关系现态先入候选）；**用户上文补回**（`recall-runtime` 新增 `previousVisibleUserText`，`buildRecallQueryContext` 增 `previousUserText`，窄 core 时补可见清洗后的上一 USER 楼，隐藏/系统/清洗为空不向更旧补）；**时间推演改召回 API 独立请求**（`index.js` `generateTimeTask: taskRouter.generateRecallTask`、`waitForCurrentSummary`、`time-runtime` 独立预设）；另人物建档同批合并、千事整理同笔、TT 讯飞授权说明。`RECALL_STRATEGY_VERSION` **v32→v34**（全树策略白名单同步）。

两处物理冲突（预判全中）：manifest（版本 `1.3.6`、键 **`20261201.384-d2a2161f09cb51a3`**——全史序列 …371〔v1.3.4〕→374〔v1.3.5〕→〔本仓 376〕→383〔v1.3.6 上游〕，接 `.383` 取 `.384`；主入口 SHA-256 `d2a2161f…`；稳定分块 `qianchuang-static-yL4fQlU6.js` 与上游同名同字节，未生成本地分叉）与 `dist/qqj-app.js`（Vite 8.2.2/Rolldown 重建，日志「写入 1 项，保留 1 项未变产物」，3,287,050 B）。`package.json` 无涉；其余 14 个重叠产权文件全部 3-way 自动合并。

§6 核验（方法同 §16：合并前本地 delta 与合并后「本仓 vs 上游」差异行集合比对）：**14 个自动合并文件行集合 md5 逐一相同**——本轮无吸收例外、无静默吞并。逐点确认：`recall-runtime` 保 6 参 `captureCoreBodyWitness`（canonicalByRaw+userMessage）、密封点活版本重对齐块、`invalidate clearPersisted` 三件套，且策略常量已为 `continuity-v34`；`recall-selector` 保四项记忆化（`compactOf`/`stableKeyMemo`/`preparedMaterialMemo`/`entityDerivedCache`；`buildStorylinePlan` 上游未触碰）并接入上游 `distinctCseChanges`/`foregroundCseDirections`/导出 `relationTokens`；`settings` 保 M0 `sourceKeepTags:''`+`writeWrappers` 并接 `normalizeRecallTokenLimit`；`index` 保 `migrateSanitizerKeepTags` 并接 `recallTokenLimit`/`generateRecallTask`/`waitForCurrentSummary`；`historySelectionContext` 已返回 `floorMemories`（背景模块依赖）。产权文件清单与本轮前完全一致（58 文件），22 个上游独有改动文件与上游逐字节一致。

**本轮新增 §2.1 适配一处（2 例）**：上游 v1.3.6 新「用户上文」用例（`runtime 窄core以同聊天前一有效USER补选材query…`、`runtime 前一USER按当前分支和隐藏边界读取…`）夹具以 `sanitizerOptions: () => ({ removeTags: 'noise' })` 期望其清洗器缺省把 `<noise>…</noise>` 整块丢弃；`removeTags` 非本仓清洗器真实选项（M0 直通仅剥标签壳、保留内文），等义 M1 `extraTags:'noise'`（连内容删、其余正文逐字保留）。已用本仓 `sanitizeMemoryContent` 实测：`{extraTags:'noise'}` 产出与上游断言逐字一致（`'我是自由摄影师,没有助手。'` / `''`），`{removeTags:'noise'}` 则残留内文。仅改夹具种子，清洗器与源码一字未动（fork-contracts §3.1 红线）。

**工具跟进**：上游 v1.3.6 起 `recall-selector.js` 新增父级导入 `../settings.js`（`normalizeRecallTokenLimit`）；`tools/perf-audit/lib/recall-audit.mjs#absolutizeImports` 扩为「存在才重写」把 `'../settings.js'` 绝对化到工作树 `src/settings.js`（纯模块、无宿主依赖），否则等价脚手架加载 `ecfce30` selector 会 `ERR_MODULE_NOT_FOUND`。

门禁：金样 43/43（跨仓 SHA-256 `a61361cb…` 一致）；生产入口+装配 **61/61**；recall-local-guards 9/9；跨仓 settings-api **48/48**（+1 上游新例）；等价 **144/144 对 `ecfce30`**（基准随上游 tip 切换——上游重写 `recall-selector`，对旧基线 `757e5cc` 会假红）；全量 **4414 项/4412 通过/1 skip**，唯一红为已知 Windows 临时目录清理 `ENOTEMPTY` 偶发（`tauri-backend` TT「写入期间读写互斥…并发CAS」例，单跑 1/1 绿，归因见 merge-playbook §4）。上游新增用例（召回上限、旧线背景、用户上文、互动关系、时间推演独立 API 等）除上述 2 例 §2.1 外，均在本仓 M0 缺省下直绿。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

## 19. v1.3.7（2026-12-04，合并提交 `1b4f2b0`）

上游 `eedb778` 单发布 v1.3.7（13 文件，bundle 占大头，源码约 +160/−35）。能力：**千窗整理清临时地点**——新增 `src/v3/place-pruning.js`（`PLACE_PRUNING_GUIDANCE` + `buildPlacePruningContext`），`place-workspace.js` 新增 `applyPlaceDeletions`、`memory-runtime.js` 接线（手动整理同笔批清 30 处、一次写入；保护人工空值/当前地点/必要父层/未知键/待办命中/同包合并端；跨对话清旧覆盖仅含已有有效记忆楼；初始化模式忽略 `placePrunes`）；`qianchuang-view.js` 按实际 `prunedCount` 反馈。**摘要多钟点仍保存**——`extractor.js` 将 `canonicalTime` 改为「正文推断有 text 才采用」，歧义无正文时间即置空，不再覆盖模型主线时间。

两处物理冲突（预判全中）：manifest（版本 `1.3.7`、键 **`20261204.387-fe062e6452c8cc13`**——上游 `20261203.386`，接 `.386` 取 `.387`；主入口 SHA-256 `fe062e64…`；稳定分块 `qianchuang-static-yL4fQlU6.js` 与上游同名同字节）与 `dist/qqj-app.js`（Vite 重建，日志「写入 1 项，保留 1 项未变产物」，3,296,413 B）。其余 11 个上游改动文件全部 3-way 自动合并（`src/v3/extractor.js`、`src/v3/memory-runtime.js`、`src/v3/place-workspace.js`、`src/ui/qianchuang-view.js`、`tests/*` 等）。

§6 核验（本地 delta 行集合 md5）：**5 个重叠产权文件全部 MATCH**——`CHANGELOG.md`、`src/v3/extractor.js`、`tests/production-entry-load.test.mjs`、`tests/qianchuang-view.test.mjs`、`tests/v3-extractor-memory.test.mjs`。关键点：上游只改 `canonicalTime` 赋值行，本地 `fallbackText` 重排与 `time.kind/precision` 去 referenceText 分支位于其后且行区不相交；上游「歧义无 text→置空」使首道 guard `!canonicalTime && chronology.length` 放行模型给出的主线时间，本地后续 fallback 仅在无模型 chronology 时触发（此时 referenceText 为空，结果等价），二者语义可组合。新例「正文开头有多个钟点时仍可保存楼层摘要」在本仓 delta 下直绿。

本轮 **无 §2.1 适配**：v1.3.7 新增/改写用例均无 `<content>/<location>` 包裹或 `removeTags` 依赖，清洗器与夹具一字未动。工具无需跟进：v1.3.7 未触碰 `recall-selector.js`，`recall-audit.mjs#absolutizeImports` 既有的 `../settings.js` 处理继续生效。

门禁：金样 43/43（跨仓 SHA-256 `a61361cb…` 一致）；生产入口+装配 61/61；recall-local-guards 9/9；跨仓 settings-api 48/48；等价 **144/144 对 `eedb778`**（基准随上游 tip 切换）。全量 **4433 项/4431 通过/1 skip**，唯一红为已知 Windows 临时目录清理 `ENOTEMPTY` 偶发（本轮 `production-entry-load`「分包构建逐文件保mtime…」例，单跑 1/1 绿，归因见 merge-playbook §4）。上游未动自家 `AGENTS.md`，upstream-agent-contract 无新增条款。

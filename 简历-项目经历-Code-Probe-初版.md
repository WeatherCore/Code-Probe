# 简历 · 项目经历（Code-Probe）

> **怎么用**：第一节直接粘进简历

---

## 一、可直接粘贴版

### 版本 A｜完整版（4 条，用于 2 页简历 / 网申附件 / 单独的项目文档）

**Code-Probe ｜ 代码库 RAG 问答系统**　　个人项目　　2026 年 8 月

技术栈：Python 3.11 · FastAPI · ChromaDB · OpenAI 兼容双通道（对话与向量独立配置）· React 18 · TypeScript · Vite · Tailwind v4

> 把一个 Python 代码库切成带行号的代码块建向量索引，自然语言提问得到带文件路径与行号的答案；RAG 的检索 → 拼词 → 生成 → 落盘四个阶段全程推送到前端，把黑盒拆成可观测过程。

- **行边界对齐的滑动窗口分块**：以 `chunk_size=1000` 字符粗定切点，再把块尾向后扩到下一个换行符，使切点永远落在行尾而不会把一行代码劈成两半，并在真实仓库索引出的 95 个块上逐个复算校验，块尾 100% 落在行边界；200 字符重叠防止语义在块边界断裂，每块回写 `line_start`/`line_end`，使回答可引用回源码具体行号并在前端自动高亮定位。

- **SSE 四阶段流式与 RAG 可视化**：把一次问答拆成 `retrieval` → `prompt` → `chunk` → `done` 四类事件，由 async generator 按序 yield、`StreamingResponse` 以 `text/event-stream` 下发；前端因 `EventSource` 不支持 POST，改用 `fetch + ReadableStream` 按 `\n\n` 手动切帧解析，四类事件分别驱动检索结果抽屉、Prompt 四层结构（system / context / history / user）与逐字打字机输出，RAG 由黑盒变成可逐步观测的过程。

- **检索层的防御式实现**：问题向量化后在 ChromaDB 做余弦 Top-K，命中前先校验集合的距离度量（拒绝 L2 集合，否则 `1 - distance` 的分数换算直接失效）、用 `min(k, 实际条数)` 避免小库上传大 k 触发参数越界、相似度按 `max(0, 1 - distance)` 裁到 `[0,1]` 以适配前端百分比展示；上下文按「📄 文件路径 (L起-止)」格式化，与历史对话、当前问题组装为四段 Prompt 并估算 token 量。

- **零外部依赖的工程化落地**：仓库、会话、配置、分块全部落 JSON + ChromaDB `PersistentClient`，无独立数据库，clone 后装依赖即跑；索引是长任务，用 `BackgroundTasks` 异步执行并立即返回 202，前端 5 秒轮询 `pending/indexing/indexed/error` 四态；配置读取收敛到单一出口，新增配置项向后兼容旧文件、空值不覆盖 `.env`、API Key 读写双向脱敏（GET 只回前 8 位 + `****`，PUT 过滤含 `****` 的占位符，避免把脱敏值当真实 key 写回）。

<details>
<summary><b>👉 点开看这 4 条 bullet 的写作理由（这是给你看的，不是简历内容）</b></summary>

- **「兼容双通道」值得写**：这不是套壳——LLM 与 Embedding 各有一套独立的 key / base_url / model，Embedding 未配置时自动回退到 LLM 的配置（`llm_client.py:37-38` 的 `or` 链）。换模型只改这一层，上层业务零改动。
- **别写具体厂商与模型名**（你本机 `.env` 里配的那几个）：那只是本地配置，不是代码能力。写上去反而会被追问「这个模型和 `text-embedding-3-small` 差在哪」。
- **每条都以「做成了什么」开头**，而不是「用了什么技术」。X-Y-Z 公式的 X 优先：先说结果（切点不劈开一行代码 / RAG 由黑盒变成可观测过程），再说手段（块尾对到换行 / 四阶段事件）。
- **唯一带数字的两处**（95 个块、100% 对齐）都是我自己跑出来复算过的，不是估的。**没有效果指标就一个都不编**——这类项目最容易被追问「提升多少」，答不上来比不写更糟。

</details>


---

### 版本 B｜一页版（2 条 × 各 2 行，是我按你现有版面实测后**唯一放得下**的版本）

**Code-Probe ｜ 代码库 RAG 问答系统**　　个人项目　　2026 年 8 月
技术栈：Python · FastAPI · ChromaDB · OpenAI 兼容双通道 · React 18 · TypeScript

- **RAG 全流程可观测**：把一次问答拆成 `retrieval → prompt → chunk → done` 四类 SSE 事件流式下发，前端用 `fetch + ReadableStream` 手动解析（`EventSource` 不支持 POST），分别渲染检索命中、Prompt 四层结构与逐字输出。

- **行边界对齐分块 + 行号回溯**：按字符数粗定切点后把块尾扩到下一个换行符，保证不劈开一行代码（真实仓库 95 块复算校验，100% 落在行边界），每块记录起止行号，答案可定位回源码并高亮。

> **以上两版都经过版面实测，别删这句就去贴**：B 版占 **95.0pt**（标题 17.3 + 技术栈 17.3 + 两条各 30.2），你当前余量 **101.2pt** → **放得下，只剩 6.2pt（约 0.4 行），一点余量都不能再加**。A 版占 275.3pt，必须让出位置（见第四节）。测量方法写在第 4.1 节。

---

### 版本 C｜一句话版（自我介绍 / 技能栏「开源项目」一行）

> **Code-Probe**（个人项目，Python/FastAPI/ChromaDB/React）：代码库 RAG 问答系统，行边界对齐分块 + 行号回溯 + SSE 四阶段流式，把 RAG 的检索、拼词、生成、落盘做成前端可见的过程。

---

## 二、每条 bullet 的证据链与追问预演

> **用法**：面试前每条过一遍。左列是面试官最可能问的，右列是你照着念就能答的。
> 每条的 **⚠️ 风险**是这条的软肋——**主动说出来是加分，被问出来才是减分**。

### Bullet 1 · 行边界对齐分块

**代码落点**

| 位置 | 职责 |
|---|---|
| `backend/app/services/index_service.py:96-175` | `chunk_text`：滑动窗口主循环 + 行边界对齐 + overlap 标记 |
| `index_service.py:105` | `content.find("\n", end_char)` —— 把块尾拉到下一个换行 |
| `index_service.py:116-117` | `char_to_line()` 换算 `line_start` / `line_end` |
| `index_service.py:137` | `chunk_id = f"{repo_id}/{file_path}#{chunk_index}"` 全局唯一主键 |
| `index_service.py:163-168` | `next_start = end_char - overlap` + 防死循环强制前进 |

**追问预演**

| 面试官问 | 你的答法 |
|---|---|
| 为什么按字符切而不是按 token？ | token 需要 tiktoken 依赖且对代码未必准；字符数是零成本近似，块长稳定可控。真正的问题是「别切在语义中间」，所以关键不在单位而在**切点对齐**——我把块尾对齐到换行，等于保证不劈开一行代码。 |
| 块尾对齐全了，块尾之后呢？ | 下一块起点是 `end_char - overlap`，也就是**落在行中间**——这是为了重叠保语义的代价。实测 95 块里有 67 块的起点不在行首。所以「行对齐」准确说是「块尾对齐」，我简历里没写「起点也对齐」。 |
| overlap 会不会导致死循环？ | 会，如果 `overlap >= chunk_size`，`next_start <= start_char` 就永远前进不了。所以加了 `next_start = start_char + max(1, chunk_size - overlap)` 强制前进。这是最容易漏的一个边界。 |
| 为什么重叠是 200 而不是别的数？ | 1000 字符块配 200 重叠 = 20% 重叠率，是常见起始值。没有做参数寻优——**这是这个项目最该补的实验**：造 20 条中文 query，扫 chunk_size × overlap 网格看 recall@5。 |
| 5 个 `.py` 文件没切出块，是怎么回事？ | 都是 0 字节的 `__init__.py`，切出 0 块，所以 29 个文件只有 24 个有分块、95 块。统计时如果按文件数算就会对不上，这是我自己踩过的坑。 |

⚠️ **风险**：分块是**字符级**而非 AST 级，函数/类可能被切断在块边界之外。**主动给出升级路径**：「下一步是按 `ast` 模块或 tree-sitter 按函数/类切，把块边界和代码语义边界对齐——这是代码 RAG 与文档 RAG 的分水岭」。

---

### Bullet 2 · SSE 四阶段流式

**代码落点**

| 位置 | 职责 |
|---|---|
| `backend/app/services/chat_service.py:188-283` | `chat_stream` 异步生成器，四阶段 yield |
| `chat_service.py:205 / 229 / 261 / 283` | 四个 `yield` —— retrieval / prompt / chunk / done |
| `backend/app/api/chat.py:49-65` | `StreamingResponse(media_type="text/event-stream")` + `data: {json}\n\n` 封装 |
| `frontend/src/lib/api.ts:142-190` | `fetch + ReadableStream` 按 `\n\n` 切帧、按 `data:` 前缀解析 |
| `frontend/src/pages/ChatPage.tsx:175-207` | `for await` 消费四类事件，分别更新检索 / Prompt / 文本 |
| `chat_service.py:271-276` | assistant 消息挂 `rag_data` 快照落盘，历史可回放 |

**追问预演**

| 面试官问 | 你的答法 |
|---|---|
| 为什么不用 `EventSource`？ | 它只支持 GET，而我要 POST 一个 `{message, session_id, repo_id}` 的 JSON body。所以用 `fetch` 拿到 `ReadableStream` 自己切帧。代价是自己处理粘包——`buffer.split("\n\n")` 后把最后一段不完整的留在 buffer 里等下次。 |
| 为什么把 Prompt 也推给前端？不是泄露吗？ | 这是这个项目的**设计主张**：RAG 的价值一半在结果、一半在「凭什么这么答」。把 context 和 token 估算暴露给用户，才能判断是检索错了还是模型编了。**代价要主动说**：目前没有开关，`prompt` 事件是无条件推送的（`chat_service.py:229` 那行注释写了「生产环境可隐藏」，但代码里并没有实现这个开关）——这是一个明确的待补配置项。 |
| 中途断网，已经生成的字去哪了？ | **这是当前实现的真实缺陷**：`chunk` 阶段的 `yield` 在 try 里，异常走 except 只 `yield error` 就 `return`，落盘逻辑在 try 之外，所以半截回答不会写进 `sessions.json`。前端显示了半截、后端没有这条记录，下次追问上下文就断层。修法是在 except 里也落一次盘并标记 `error`。 |
| 四阶段里哪一阶段最慢？ | `prompt` 之前的检索（要在同步客户端调 Embedding API，100ms–2s 量级），和 `chunk` 阶段的 LLM 首 token 延迟。Chroma 本身的余弦检索实测中位 1.98ms（95 个 1024 维向量），可以忽略。 |
| 检索明明是同步的，为什么放在 async 生成器里？ | **真正的性能缺陷**：`chat_stream` 是 `async def`，但里面直接调了同步的 `search_service.search()` → `openai.OpenAI`（同步客户端）→ 阻塞事件循环 100ms–2s。单用户无感，多并发会串行排队。修法二选一：新增 `embed_query_async` 走 `AsyncOpenAI`，或 `await asyncio.to_thread(...)` 丢线程池。 |

⚠️ **风险**：这两条（异常不落盘、同步阻塞事件循环）是我自己审计出来的，**主动讲出来是加分项**——说明你能批判自己的代码。别说「已解决」，说「已知 + 有明确修法」。

---

### Bullet 3 · 检索层防御

**代码落点**

| 位置 | 职责 |
|---|---|
| `backend/app/services/search_service.py:34-39` | 集合不存在 → 明确报「请先建索引」而非 500 |
| `search_service.py:42-47` | `hnsw:space != "cosine"` → 拒绝，提示重新索引 |
| `search_service.py:50-56` | `n_results=min(k, total_searched)` |
| `search_service.py:80` | `score = max(0.0, 1.0 - dist)` |
| `index_service.py:252-256` | 建集合时 `metadata={"hnsw:space": "cosine"}` |
| `index_service.py:245-249` | 重新索引前 `delete_collection` 清旧向量 |

**追问预演**

| 面试官问 | 你的答法 |
|---|---|
| 余弦距离和余弦相似度什么关系？ | 余弦距离 = 1 − 余弦相似度，Chroma 返回的是距离，所以要 `1 - dist` 换回相似度。距离范围理论是 [0, 2]，dist > 1 时相似度为负，对搜索引擎没意义，统一裁到 0，分数就固定在 [0,1]，前端乘 100 显示成百分比。 |
| 为什么要校验 `hnsw:space`？ | 因为这套 `1 - distance` 换算只对余弦成立；如果集合是 L2 建的，距离不是 [0,2] 量纲，换算出来的「相似度」是错的——而且**不会报错，只会悄悄给出错的分**。这类静默失败比崩溃难查得多，所以宁可拒绝查询让人重新索引。 |
| `min(k, count)` 防的是什么错？ | Chroma 的 `n_results` 大于集合内实际条数会直接抛参数错误。配置默认 `top_k=5`，但如果索引只切出 3 个块，查 5 条就崩。所以取 `min`。这是我第一次跑小仓库时踩到的。 |
| 重新索引时旧向量不清会怎样？ | 会残留脏数据——上一次索引写入的向量还在集合里，检索仍能命中已被修改或删除的代码。所以在 `create_collection` 之前先 `delete_collection`（包在 try 里，首次索引时集合不存在会抛）。 |
| 那删仓库的时候呢？ | **已知缺陷**：`delete_repo` 只清了 `repos.json` 记录、`chunks.json` 和 `uploads` 目录，**没清 ChromaDB 的 collection**，会留孤儿向量。这是 README Roadmap 最后一条。修法就一行 `client.delete_collection(f"repo_{repo_id}")`。 |

⚠️ **风险**：向量库与 JSON 是**两套存储、无事务**，任何一侧失败都会不一致。被问就答：「当前是单机单用户假设下的简单实现，正确做法是把 `repos.json` 的状态机和 Chroma 的写入放进同一个可重试的事务边界，或者干脆迁 SQLite + 向量插件。」

---

### Bullet 4 · 零数据库的工程约束

**代码落点**

| 位置 | 职责 |
|---|---|
| `backend/app/services/repo_service.py` + `chat_service.py` + `config/manager.py` | 三处 JSON 读-改-写 |
| `backend/app/api/repos.py:75-86` | 先置 `indexing` 再 `background_tasks.add_task`，返回 202 |
| `frontend/src/pages/ReposPage.tsx:55-60` | `setInterval(load, 5000)` 轮询 |
| `backend/app/config/manager.py:17-19` | `import app.config.manager as _self` —— 使 `monkeypatch` 能生效 |
| `backend/app/config/manager.py:46-52` | 默认值打底 + 空值不覆盖 |
| `backend/app/api/settings.py:36-52` | GET 脱敏 `[:8] + "****"`，PUT 过滤含 `****` 的字段 |

**追问预演**

| 面试官问 | 你的答法 |
|---|---|
| JSON 当数据库，并发怎么办？ | **不行，这是明确的短板**。所有写操作都是「读文件 → 改内存 → 整体覆盖写」，中间无锁，并发会丢更新。单机单用户够用，多实例就不成立。正确做法是加 `threading.Lock` 把临界区圈起来，或迁 SQLite 走事务。我在 README Roadmap 里明确列了这条。 |
| 为什么要 `import app.config.manager as _self` 自导入自己？ | 因为测试要用 `monkeypatch` 改 `DATA_DIR` 把它指到临时目录。如果函数里直接引用模块级变量 `DATA_DIR`，Python 在定义时就把它绑死了，patch 打不上；走 `_self.DATA_DIR` 每次运行时查属性，补丁才能生效。这是手写的依赖注入。 |
| 配置项加了一个新的，老用户的 `settings.json` 里没有，会崩吗？ | 不会。读配置是「先拷一份 `DEFAULT_SETTINGS`，再用用户存的覆盖」，新字段自动保留默认值，不会 KeyError。 |
| 为什么空值不覆盖？ | 用户可能在设置页把 key 清空了，`settings.json` 里存了个 `""`。如果空值也覆盖，`.env` 里配好的 key 就被顶掉了。所以 `if v is None or v == "": continue`。 |
| API Key 脱敏怎么做的？ | 两个方向都要防：GET 只返回前 8 位 + `****`，不把明文送进浏览器；PUT 时过滤掉任何含 `****` 的字段，否则前端会把脱敏占位符原样提交回来，把真 key 覆盖成 `sk-xxxx****`。只做一半就会写坏配置。 |
| 索引要跑几分钟，接口怎么不超时？ | `BackgroundTasks` 丢后台，接口先改状态为 `indexing` 再立即返回 202，前端 5 秒轮询四态徽章。索引内部单文件读失败 `continue` 跳过，不中断整库——否则一个编码坏的文件会让整个仓库索引失败。 |

⚠️ **风险**：`BackgroundTasks` 是**同进程内**任务，进程重启任务就丢，状态会永远卡在 `indexing`。被问就答：「生产应该用 Celery / RQ 这类外部队列，或至少加一个启动时的状态兜底，把超时的 `indexing` 重置为 `pending`。」

---

## 三、证据边界：这些别写进简历

> 下表是我核代码时发现「表述会超出实现」的地方，已全部从上面的版本里剔除。

| 不要写 | 为什么危险 | 改成这样说 |
|---|---|---|
| 「行边界对齐，切块不破坏代码语义」 | 只有**块尾**对齐行边界；67/95 块的**起点**落在行中间（overlap 回退所致） | 「切点落在行尾，不劈开一行代码」——同一件事，但不给人「整块都与行对齐」的错判 |
| 「RAG 效果提升 xx%」「检索准确率」 | 全库零评测代码、零 golden set、零 recall 指标，一个字都拿不出来 | 不写效果，只写机制。「效果未量化」可以说，编数字是硬伤 |
| 「混合检索 / Rerank / AST 分块」 | 这三项都在 README Roadmap 里是**未打勾**的待办 | 技能栏可以写「了解」，项目 bullet 不能写「实现」 |
| 「支持多语言代码库」 | `scan_files` 只收 `.py`（`repo_service.py:213`），是纯 Python | 「面向 Python 代码库」 |
| 「高并发 / 生产级 / 支撑 N 用户」 | 单机、无鉴权、无用户体系，`main.py` 注释里自己写着「接口全裸，适合本地学习」 | 「个人项目 / 本机运行环境」 |
| 「19 个接口 + 19 个测试」 | 数字是真的（OpenAPI 实测 19 个 operation；`pytest` 19 passed in 0.79s），但**测试只覆盖 API 契约与分块纯函数，不覆盖 RAG 链路、不跑真实 LLM** | 可以写成「面向接口契约与分块算法写了 19 个单测」，别写成「测试覆盖率」或暗示 RAG 链路被测过 |
| 「支持多模型切换 / 适配任意 OpenAI 兼容服务」 | 代码里确实是 `base_url + api_key + model` 可配（`llm_client.py`），但没有做过跨厂商兼容性验证 | 「LLM 与 Embedding 的密钥/地址/模型集中在客户端封装层，换服务商只改这一层」——说架构，不说已验证 |
| 「独立设计并实现」 | 属实——40 个 commit 全部是本人、2026-08-11 至 08-19、仓库 `WeatherCore/Code-Probe` | 单人项目，如实说即可 |

---

## 四、⚠️ 投递前必须先做的取舍（最重要）

### 4.1 你的简历一页已经没位置了（实测）

用你的 `layout_estimate.py` 跑 `简历模板_Java后端开发.docx`：

```
总高 702.4pt / 可用 803.6pt  (余量 +101.2pt ≈ +6.8 行)
```

一个完整项目块的最低开销：标题行 17.3pt + 技术栈行 17.3pt = 34.6pt，剩 66.6pt。
按 bullet 实测行高（10pt 微软雅黑 + 固定行距，2 行 ≈ 30.2pt ≈ 15.1pt/行）折算 ≈ **4.4 行**。
所以当前版面上：**「标题 + 技术栈 + 2 条各 2 行的 bullet」= 95.0pt，刚好 101.2pt 放得下、只剩 6.2pt；再加一行项目简介（约 15pt）立刻溢出。**

> 测量口径（可复现）：`layout_estimate.py` 用的是 `msyh.ttc` 真实字体度量 + Word 折行模拟，正文 10pt、bullet 悬挂缩进 7.55pt、行高 14.8pt。我按同一口径把 A/B 两版逐条算过一遍——**A 版 275.3pt，B 版 95.0pt**。

要放完整版（4 条），必须让出 **174pt ≈ 11.8 行**——这在单页上是做不到的，所以只有两个真实选项：

| 选项 | 数学 | 建议 |
|---|---|---|
| 删「核心课程」一行 | 省 15.4pt，离 174pt 差得远 | ❌ 杯水车薪 |
| 把 PeakPoint 4 条压到 3 条 | 省约 45pt，仍差 129pt | ❌ 压垮最强项目还凑不够 |
| 改成 2 页 | 第 2 页只有这 4 条会显得很空 | ⚠️ 除非你能再补一个项目填满第 2 页 |
| **只放版本 B（2 条）** | 95.0pt ≤ 101.2pt，**刚好** | ✅ **我推荐这个** |
| 只放版本 C（一句话） | 一行，几乎零成本 | ✅ 如果连 B 都塞不下就用这个 |

### 4.2 更硬的问题：它和 GalleryMind 撞型了

你现在的项目顺序是 GalleryMind（Python + RAG + 向量库 + Agent）→ PeakPoint（Java 高并发后端）。Code-Probe 是**第三个 Python RAG**。

对照一下：

| 维度 | GalleryMind | Code-Probe |
|---|---|---|
| 检索质量 | 三路召回 + RRF 融合 + Reranker 精排 | 纯向量单路 |
| 分块 | 有 caption 向量化 | 字符滑动窗口 |
| 编排 | LangGraph Agent + 六类 SSE 事件 | 固定四阶段 SSE |
| 差异化 | 多模态跨模态检索 | **RAG 过程可视化（Prompt / token / 检索链可见）** |

**结论**：Code-Probe 在检索深度上比 GalleryMind 弱一个量级，唯一独有的是「把 RAG 拆开给人看」这个产品主张。如果两项目并排出现，面试官会问的必然是第一句：「这两个都是 RAG，区别是什么？」——你必须有一个能站住的答案。

**能站住的答案是**：「GalleryMind 解决的是**多模态召回质量**，Code-Probe 解决的是**RAG 的可观测性与工程边界**——它把检索命中、Prompt 四层结构、token 估算全推到前端，并且刻意做成零数据库、单机可复制。前者是算法侧，后者是工程侧。」

**站不住的答案是**：「都是练手项目。」

### 4.3 如果目标是 AI 应用开发岗：它现在缺一个数字

如实说：**这个项目目前是「RAG 101 + 优秀的工程完成度」，没有效果侧的说服力**。你自己在 8 月的判断（"路边一条"）对检索深度那部分是准确的。

补一个差异化改造，性价比排序：

| 改造 | 工作量 | 能写进简历的话 |
|---|---|---|
| **① 造 golden set 测 recall@5** | 半天 | 「构建 20 条中文代码问答评测集，量出当前字符分块 + 纯向量的 recall@5 基线为 X%，定位到分块边界是主要失分点」 |
| **② AST 分块替代字符分块** | 1–2 天 | 「改用 `ast` 按函数/类切块，块边界与代码语义边界对齐，recall@5 从 X% 提升到 Y%」 |
| ③ BM25 + 向量 + RRF 混合检索 | 1 天 | 「补一路 BM25 关键词召回并用 RRF 融合，规避向量分与 BM25 分量纲不可比」 |
| ④ tiktoken 精确 token + 历史截断 | 半天 | 「用 tiktoken 精确计 token，超窗时按最近 N 轮截断历史，消除 `context_length_exceeded` 中断」 |

**只做 ① 也比现在强**：它是唯一能把「我觉得检索还行」变成「我量过，并且知道差在哪」的动作。而 ①+② 组合起来就是一段完整的「发现问题 → 度量 → 改进 → 复测」叙事，这才是面试官在实习简历里想看到的东西。

**④ 是第二优先**：因为它顺手就修掉了审计报告里的一个 Medium 缺陷，成本和收益都比 ③ 划算。

### 4.4 仓库本身有 4 个「点开就掉分」的问题

投递前（尤其简历里写了 GitHub 链接）必须先处理：

| # | 问题 | 证据 | 处理 |
|---|---|---|---|
| 1 | **`frontend/node_modules` 被提交进 git** | `git ls-files` 共 6,678 个文件，其中 **6,614 个是 node_modules** | 加 `.gitignore` + `git rm -r --cached frontend/node_modules`。这条不修，面试官点进仓库看到几千个文件，第一印象直接没了 |
| 2 | **README 里引用的 `ZHIDAO.md` 在工作区被删除** | `git status` 显示 ` D ZHIDAO.md`；README 中 5 处 `ZHIDAO.md` 引用（分布在 L115/L119/L327）全部变成死链 | 要么 `git checkout ZHIDAO.md` 恢复，要么改 README 去掉引用 |
| 3 | **`npm run build` 会失败** | `tsc -b` 报 `vite.config.ts(4,18): Cannot find module 'path'` / `Cannot find name '__dirname'`（缺 `@types/node`）；`vite build` 单独跑能过 | `npm i -D @types/node`，或把 `vite.config.ts` 从 `tsconfig.node.json` 的 include 里剔除 |
| 4 | **未提交改动** | `docs/`、`STUDY_CHECKLIST.md`、`pyproject.toml`、`.python-version` 全是 untracked | commit 掉。`docs/bug-audit-report.md` 其实是你**很好的面试素材**（10 条自查缺陷，High/Medium/Low 分级），不该只留在本地 |

> 顺带：`.env` 已被 `.gitignore` 忽略（`git status --ignored` 显示 `!! .env`），这点是对的。我尝试查它是否进过 git 历史时被安全策略拦截，**请你自己跑一次 `git log --all --oneline -- .env` 确认输出为空**——如果不为空，那些 key 必须立刻作废重签。

---

## 五、核验记录

| 核验项 | 方式 | 结果 |
|---|---|---|
| 代码规模 | 逐文件统计（排除 `__init__.py` 与 `__pycache__`） | 后端 13 个业务文件约 1,600 行；前端 21 个文件约 3,100 行（另有 11 个 UI 原子组件 567 行）；测试 3 文件 208 行 |
| REST 接口数 | 启动服务读 `/openapi.json` | **19 个 operation / 15 条路径** |
| 测试 | `pytest tests -q` | **19 passed in 0.79s**（Python 3.11.11） |
| 分块实测 | 用 `Agent-Travel` 真实仓库跑 `chunk_text` | 29 个 `.py`（其中 5 个空 `__init__.py`）→ **95 块**；72,580 字符；平均 913.5 字符/块，最大 1074；纯算法耗时 **54.5ms** |
| 行边界对齐 | 复算每块在原文的实际位置 | **95/95 块块尾对齐行边界**；28/95 块起点在行首，67 块起点在行中（overlap 回退所致） |
| 向量库 | 直连 `data/chroma` 读集合 | `repo_33f9054f`，**95 条向量，1024 维，`hnsw:space=cosine`** |
| 检索延迟 | Chroma 单次余弦 Top-5 × 20 次 | 中位 **1.98ms**（min 1.26 / max 27.95） |
| SSE 四阶段 | 打桩 embedding 与 LLM 后实跑 `chat_stream` | 事件序 **retrieval → prompt → chunk×4 → done**；`prompt_parts` 四键齐全；assistant 消息 `rag_data` 三键落盘 |
| 后端可启动性 | uvicorn 起服务打 `/api/health` `/api/repos` `/api/repos/{id}/stats` | 分别返回 `ok/2.0.0`、仓库记录、`total_chunks=95 total_files=24 dim=1024` |
| 前端可构建性 | `npx vite build` | 成功（1,239 kB）；`npm run build`（含 `tsc -b`）**失败**，缺 `@types/node` |
| commit | `git log` | 40 个 commit，2026-08-11 → 2026-08-19，作者 `Weather <mincuo869969@163.com>` |
| Windows 路径 bug 修复 | `git show HEAD` | `c8e9df5`，`index_service.py` 3 处，+13/−3：`relpath` 归一化、`get_chunk` 双向归一化、拼盘转 `os.sep` |
| 简历版面 | 你的 `layout_estimate.py` + 同口径逐条复算 | 现有内容总高 702.4pt / 可用 803.6pt，**余量 101.2pt**；A 版 275.3pt（超 174.1pt）、B 版 95.0pt（剩 6.2pt） |
| 效果指标 | 全库检索 `recall\|precision\|评测\|golden\|mrr\|ndcg` | **0 处命中**（排除 node_modules）→ 确认无任何评测代码，故不写效果数字 |
| 同质化对照 | 读 `简历-项目经历-PeakPoint.md` + `简历模板_Java后端开发.docx` | 现有两项目为 GalleryMind（多模态 RAG + Agent）与 PeakPoint（Java 高并发），本项目与之构成「同类第三项」，故第 4.2 节单列差异化话术 |

*本文档全部技术表述已对照仓库源码与运行结果逐条核验，凡代码里无落点或未实测的功能一律未写入简历 bullet。*
*核验时间：2026-12-06。仓库状态：`main` @ `c8e9df5`，工作区有 1 处删除（ZHIDAO.md）+ 5 处未跟踪。*

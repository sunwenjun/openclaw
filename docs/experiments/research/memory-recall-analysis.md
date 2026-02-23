# OpenClaw 记忆召回机制代码分析报告

## 结论摘要

- 在 `src/` 主代码中，几乎没有使用中文术语“召回”来命名实现；工程内更常用的术语是 `memory_search`、`search`、`hybrid`、`vector`、`keyword`、`MMR`、`temporalDecay`。
- 从实现语义看，项目确实存在“召回”阶段，主要体现在 `MemoryIndexManager.search()`：
  - 向量检索（vector）
  - 关键词检索（FTS + BM25）
  - 混合召回与重排（加权融合 + 可选 MMR + 可选时间衰减）
- 因此可以说：**有召回能力，但不是以“召回”一词进行核心命名**。

## 代码定位与术语映射

### 1) 搜索入口

- 统一入口在 `MemoryIndexManager.search()`，负责触发同步、计算候选数、选择检索模式并返回结果。
- `memory_search` 工具策略也在 agent 侧显式启用，说明这是标准能力而非实验分支。

### 2) 召回算法组件

项目采用 **Hybrid Retrieval（混合检索）** 设计：

1. **向量召回（语义相似）**
   - 优先走 SQLite 向量扩展：`vec_distance_cosine(v.embedding, ?)` 按余弦距离排序。
   - 若向量扩展不可用，降级为内存中 `cosineSimilarity` 计算。

2. **关键词召回（词法匹配）**
   - 使用 FTS5 `MATCH` + `bm25(...)`。
   - BM25 排名再映射为分数：`score = 1 / (1 + rank)`，并与向量分数进入同一量纲做融合。

3. **融合与重排**
   - 加权融合：`hybridScore = vectorWeight * vectorScore + textWeight * textScore`。
   - 可选时间衰减（temporal decay）：按半衰期指数衰减旧内容分数。
   - 可选 MMR：在高相关候选中引入多样性惩罚，避免返回过度重复片段。

4. **过滤与截断**
   - 用 `minScore` 过滤低分项。
   - 用 `maxResults` 截断最终结果。

## 配置默认值与行为

- 默认开启混合召回（`hybrid.enabled = true`）。
- 默认权重：`vectorWeight = 0.7`，`textWeight = 0.3`。
- 默认候选扩展倍数：`candidateMultiplier = 4`，先扩大候选池再重排。
- 默认 MMR 与 temporalDecay 均关闭，需要显式打开。
- 默认最小分数阈值 `minScore = 0.35`。

这些默认值体现出“语义优先、关键词兜底”的召回倾向。

## 三个具体案例场景

### 场景 A：标准混合召回（向量 + 关键词）

**用户问题**：`上次我们关于 API 限流的决定是什么？`

执行路径：

1. `search()` 清洗 query，计算 `candidates = maxResults * candidateMultiplier`。
2. 关键词侧：`searchKeyword()` 走 FTS + BM25。
3. 语义侧：`embedQueryWithTimeout()` 生成查询向量，再 `searchVector()` 做余弦检索。
4. `mergeHybridResults()` 按权重融合。
5. 如配置开启则应用 temporal decay / MMR。
6. 过滤 `minScore` 后返回前 `maxResults`。

**效果**：

- 既能命中措辞相近的笔记（关键词召回），也能命中表达不同但语义相关的历史记录（向量召回）。

### 场景 B：无 embedding provider 的 FTS-only 召回

**触发条件**：Embedding provider 不可用（例如配置或网络不可用），`this.provider` 为空。

执行路径：

1. `search()` 进入 FTS-only 分支。
2. 对自然语言 query 先做 `extractKeywords()`，提炼关键词列表。
3. 对每个关键词调用 `searchKeyword()`；多组结果去重并取每个 chunk 的最高分。
4. 最后按分数排序并应用 `minScore/maxResults`。

**效果**：

- 语义召回不可用时仍可运行，保证系统可用性（召回质量依赖词法匹配）。

### 场景 C：QMD 主后端失败时的回退召回

**触发条件**：QMD 后端初始化成功但后续 `search()` 报错。

执行路径：

1. `getMemorySearchManager()` 返回 `FallbackMemoryManager` 包装器。
2. 先调用 primary（QMD）搜索。
3. 若 primary 抛错：标记 `primaryFailed`，记录错误并关闭 primary。
4. 动态创建 builtin `MemoryIndexManager` 作为 fallback。
5. 后续搜索全部走 builtin 混合召回。

**效果**：

- 通过运行时故障转移保障召回连续性，降低单一后端失效风险。

## 时序图

```mermaid
sequenceDiagram
  autonumber
  participant U as User
  participant A as Agent(memory_search)
  participant M as MemoryIndexManager
  participant E as EmbeddingProvider
  participant D as SQLite(chunks/chunks_fts/chunks_vec)
  participant R as HybridReranker

  U->>A: 提问(历史决策相关)
  A->>M: search(query, opts)
  M->>M: warmSession()/onSearch sync(异步触发)

  alt provider 可用
    par 关键词召回
      M->>D: FTS MATCH + bm25(limit=candidates)
      D-->>M: keyword results(textScore)
    and 语义召回
      M->>E: embedQueryWithTimeout(query)
      E-->>M: queryVec
      M->>D: vec_distance_cosine(queryVec)
      D-->>M: vector results(vectorScore)
    end

    M->>R: mergeHybridResults(vector, keyword, weights)
    opt temporalDecay.enabled
      R->>R: applyTemporalDecay(halfLifeDays)
    end
    opt mmr.enabled
      R->>R: applyMMR(lambda)
    end
    R-->>M: reranked results
  else provider 不可用(FTS-only)
    M->>M: extractKeywords(query)
    loop each keyword
      M->>D: FTS MATCH + bm25
      D-->>M: partial results
    end
    M->>M: dedup + max(score)
  end

  M->>M: filter(minScore) + slice(maxResults)
  M-->>A: memory search results
  A-->>U: 基于召回结果作答
```

## 术语建议

为了团队沟通一致性，可以把当前实现统一表述为：

- **召回层**：vector recall + keyword recall
- **融合层**：weighted hybrid merge
- **重排层**：temporal decay / MMR
- **过滤层**：minScore + topK

这与学术/工业界常见的“Recall → Rank/Rerank”分层描述基本一致。

# RAG 詳細教學：從基礎到企業級工程實踐

> 本教程整合自 X 用戶 [@UPing123zzz](https://x.com/uping123zzz)（Ethan 恩宇）的多篇 RAG 分享內容，結合工程實踐視角，整理成系統化教學。  
> 原分享強調：**RAG 遠不只是把文檔切塊、轉向量再交給 LLM**，而是一套完整的知識處理系統。

---

## 1. 為什麼需要 RAG？

大語言模型（LLM）雖然擅長語言理解與生成，但存在明顯局限：

- **知識靜態**：訓練數據有截止日期，無法自動獲取企業內部最新資料。
- **容易幻覺**：在細節、數字、條款、專有事實方面容易「編得像真的」。
- **無法直接訪問私有數據**：幾千份 PDF、產品手冊、會議紀要、業務制度等無法直接塞進模型。

**RAG（Retrieval-Augmented Generation，檢索增強生成）** 的核心思路：

> 在模型生成答案之前，先從外部知識庫檢索相關信息，再將這些信息作為上下文提供給模型，讓回答「有據可依」。

它改變了 LLM 獲取知識的方式：從單純依賴模型參數中的知識，轉向結合外部知識源進行回答。

典型場景：企業知識庫問答、客服、產品文檔查詢、合規政策查詢等。

---

## 2. 最基礎的 Naive RAG

經典流程：

```
用戶提問 → Embedding → Vector Database → Retrieval (Top-K) → LLM 生成答案
```

適合簡單的知識庫問答、事實檢索、文檔查詢。

**明顯問題**：
- Query 與文檔語義匹配不好時，召回質量差。
- 文檔切分不合理會破壞語義完整性。
- 單次向量檢索難以處理答案分散在多個文檔的複雜問題。
- 語義相似 ≠ 邏輯相關。

這只是入門，真正的工程實踐遠比這複雜。

---

## 3. 完整 RAG 系統的三條核心鏈路

一個相對完整的 RAG 系統，可以從三條核心鏈路理解。

### 3.1 Indexing Pipeline（知識索引鏈路）

```
Data Ingestion → Document Parsing → Chunking → Embedding → Vector Store
```

這條鏈路解決「如何將外部知識轉化為可有效檢索的信息」。

關鍵要點：

- **Document Parsing**：提取文本、表格、圖片、標題、元數據；處理 PDF、DOCX、掃描件、OCR 等。
- **Chunking（分塊）**：不是簡單按固定字數切開。
  - 太小：丟失上下文。
  - 太大：包含過多無關信息，降低精度。
  - 常見策略：Fixed-size、Sliding Window、Recursive、Semantic Chunking、Parent-Child Chunking。
  - 目標是盡可能保留語義完整性。
- **Embedding**：將文本轉成向量，使語義相近的內容在向量空間中距離更近。
- **Vector Store**：存儲向量並支持相似度檢索（可搭配關鍵詞索引）。

**重要認知**：如果源數據質量差、解析錯誤、切分破壞語義，後面的檢索和生成都難以做好。真正的 RAG 工程首先是數據工程。

### 3.2 Retrieval Pipeline（知識檢索鏈路）

```
User Query → Query Rewrite → Hybrid Search → Reranking → Context Assembly
```

這是整個 RAG 系統中**最值得深入研究**的部分。

用戶提出的問題，不一定適合直接檢索。

關鍵技術：

- **Query Understanding / Rewrite**：優化查詢表達，把模糊問題改寫成更適合檢索的形式。
- **Hybrid Search**：結合 Dense Retrieval（向量語義檢索）與 Sparse Retrieval（BM25 關鍵詞檢索）。
  - 向量擅長語義匹配。
  - 關鍵詞擅長精確名稱、編號、專有名詞。
  - 可通過 RRF 等方法融合結果。
- **Reranking**：用 Cross-Encoder 等對初步召回的候選結果重新評分排序，留下真正相關的內容。
- **Metadata Filtering**：按來源、日期、權限等條件過濾。
- **Context Assembly**：去重、過濾、壓縮、組裝上下文。涉及 **Context Engineering**——不是檢索越多越好，而是在有限上下文窗口中放入最能支持答案的信息。

### 3.3 Generation & Evaluation（生成與評測鏈路）

```
Retrieved Context → LLM → Answer（盡量可追溯信源） → Eval
```

生成階段讓 LLM 基於證據回答。

**Eval 至關重要**，否則無法判斷問題出在哪一環：

| 指標 | 含義 |
|------|------|
| Recall | 有沒有檢索到正確信息？ |
| Relevance | 檢索結果與問題是否相關？ |
| Faithfulness | 答案是否忠於檢索到的證據？ |
| Correctness | 最終答案是否正確？ |
| Latency & Cost | 響應速度與成本是否合理？ |

沒有評測體系，就只能靠感覺判斷系統好不好。

生產環境還需考慮：知識更新、增量索引、權限隔離、緩存、異常處理、可觀測性。

---

## 4. 八種值得理解的 RAG 架構

以下整理自 Ethan 對 8 種架構的工程解讀（非嚴格升級路線，可組合使用）：

1. **Naive RAG**  
   最基礎：用戶提問 → Embedding → Vector DB → Retrieval → LLM。  
   適合簡單問答。問題：語義匹配不好或切分不合理時質量下降。

2. **Multimodal RAG**  
   處理文本、圖片、音頻、視頻、圖表等多模態數據，實現跨模態檢索與關聯。

3. **HyDE（Hypothetical Document Embeddings）**  
   先讓 LLM 根據問題生成假設性答案文檔，再用其向量去檢索真實知識庫。  
   改善 Query 與文檔表達差異大的情況。注意：假設文檔只用於檢索，最終仍用真實資料回答。

4. **Corrective RAG**  
   對檢索結果進行質量評估。若不夠可靠，觸發 Query Rewrite、補充檢索或外部搜索，再交給模型。  
   解決「檢索到內容 ≠ 內容一定正確」的問題。

5. **Graph RAG**  
   通過實體識別、關係抽取構建知識圖譜，利用實體關係進行檢索。  
   擅長複雜實體關係與多跳推理（如供應鏈分析、競爭關係分析）。  
   成本較高（實體抽取、圖譜維護），並非所有場景都值得。

6. **Hybrid RAG**  
   組合不同檢索方式（如 Vector + Knowledge Graph，或 Dense + BM25）。  
   根據數據特點融合，各取所長。

7. **Adaptive RAG**  
   根據問題複雜度動態選擇策略：簡單問題一次檢索，複雜問題拆解為子查詢、多輪檢索。  
   核心是「知道什麼時候簡單、什麼時候深入」。

8. **Agentic RAG**  
   不再是固定流水線，而是由 Agent 參與：任務規劃、Query 拆解、工具調用、結果觀察、迭代檢索。  
   形成閉環：Plan → Retrieve → Observe → Evaluate → Replan → Generate。  
   可結合 Memory、ReAct、MCP 等。  
   適合複雜動態任務，但帶來更高成本、延遲與複雜度。

**核心觀點**：這 8 種不是從低到高的升級路線，也不是互相排斥。可以根據業務需求組合。例如用 Adaptive 判斷複雜度 + Hybrid 多路檢索 + Corrective 評估質量 + Agent 協調流程。

真正需要理解的是：什麼時候用向量檢索？什麼時候需要知識圖譜？什麼時候混合？什麼時候重新檢索？什麼時候值得引入 Agent？

---

## 5. 從 Classic 到 Graph 再到 Agentic 的演進

很多人停留在「文檔切分 + Embedding + 向量庫 + Top-K」。

真正變化的是 AI 系統**獲取、組織和利用知識的方式**：

- **Classic RAG**：解決信息檢索問題。成本可控，適合企業知識庫、客服、產品文檔。但單次向量檢索在多文檔、複雜關係場景容易缺失關鍵證據。
- **GraphRAG**：解決知識關聯問題。把分散實體連成網，擅長多跳與關係推理。但引入圖譜構建與維護成本。
- **Agentic RAG**：解決動態檢索與決策問題。Agent 可自主判斷是否需要檢索、查哪種源、是否拆解問題、證據是否充分、是否需重新檢索或換工具。

**重要認知誤區**：三者不是必須依次升級的版本。GraphRAG 改變知識組織方式，Agentic RAG 改變控制方式，兩者可結合。更複雜的架構意味更高成本、延遲與評測要求。

優秀工程師應：先理解業務問題 → 選擇合適架構 → 通過 Eval 驗證效果。不要為了用 Agent 而用 Agent，也不要為了「先進」而盲目引入 GraphRAG。

---

## 6. 關鍵工程細節與優化方向

- **Chunking 質量**決定檢索上限。結合文檔結構選擇策略，並通過實際效果評估。
- **Hybrid Search + Reranking** 是提升召回與精度的高性價比手段。
- **Query Transformation**（Rewrite、Decomposition、HyDE、Step-back 等）解決「用戶說的 ≠ 需要檢索的」。
- **Context Engineering**：選擇、組織、壓縮進入上下文的信息，直接影響生成質量與成本。
- **權限控制**：應在檢索階段落地，而非只靠 Prompt 約束。
- **Semantic Cache**：對相似查詢緩存結果，降低延遲與成本，但需處理知識更新與權限問題。
- **防 Prompt Injection**：不能把檢索到的內容當成可信系統指令。

---

## 7. 生產級 RAG 的評測與工程化

### 評測體系
準備 Golden Dataset（問題 + 標準答案 + 參考資料），評估：

- Retrieval Recall@K、Context Precision / Recall
- Answer Faithfulness、Relevance、Citation Accuracy
- 工具可參考：RAGAS、DeepEval、TruLens 等

沒有評測，就無法定位問題出在切分、Embedding、檢索策略還是生成環節。

### 從 Demo 到生產
還需考慮：

- 文檔異步處理、批量 Embedding
- 增量索引與知識更新
- 權限隔離
- 緩存、重試、超時處理
- 可觀測性（Tracing、Latency、Cost、Token 消耗）
- 後端工程：FastAPI、PostgreSQL / pgvector、Redis、消息隊列、Docker、CI/CD 等

**最小可用技術棧建議**：Python + FastAPI + PostgreSQL + Redis + pgvector + LLM API + Docker。

RAG、Fine-tuning、Long Context 不是互相替代，可根據需求組合使用。

---

## 8. 實踐建議與學習路徑

1. **先做一個完整的基礎 RAG**：從文檔解析、Chunking、Embedding、向量檢索到生成，並認真研究失敗案例（為什麼沒召回、為什麼幻覺）。
2. **引入評測**：建立簡單指標與測試集，用數據驅動優化。
3. **逐步優化 Retrieval**：Query Rewrite、Hybrid Search、Reranking。
4. **根據業務需求選擇進階架構**：簡單場景用 Classic；複雜關係考慮 Graph；動態多步決策再考慮 Agentic。
5. **關注工程閉環**：數據進入 → 檢索 → 生成 → 評測與監控 → 持續優化。
6. **理解系統而非堆工具**：LangChain 等框架有用，但核心是背後的工程思想。能解釋、維護、迭代的真實項目比收藏教程更有價值。

---

## 9. 總結

RAG 的核心並不是讓大模型讀取更多知識，而是：

> **讓大模型在正確的時間，獲得正確的信息，並基於可靠的證據生成答案。**

真正的技術壁壘藏在知識處理鏈路的每一個工程細節裡：數據質量、切分策略、檢索優化、上下文組織、評測體系與生產可靠性。

從固定的信息檢索，走向動態的信息獲取與任務執行——這正是 RAG 成為連接大模型智能與現實世界知識的重要基礎設施的原因。

---

**來源說明**  
本教學整合自 [@UPing123zzz](https://x.com/uping123zzz) 的公開分享（主要包括關於完整 RAG 鏈路、8 種架構、Classic/Graph/Agentic 演進、生產級實踐等帖文）。內容已重新組織為教學結構，建議回看原帖獲取更多細節與配圖。

如需特定技術的代碼示例或進一步深入某個架構，可繼續補充。

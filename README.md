# AI Real Estate Agent · AI 房仲助手

**把一個房源連結，變成能拿去看屋、比價和議價的決策筆記。**  
**Turn a listing into a practical brief for viewing, comparison, and negotiation.**

[繁體中文](#繁體中文) · [English](#english) · [SKILL.md](./skills/ai-real-estate-agent/SKILL.md) · [Download ZIP](https://github.com/EvanCWChang/ai-real-estate-agent/archive/refs/heads/main.zip)

## 繁體中文

一個適用於不同市場的 Agent Skill。支援租屋、中古屋、新成屋，以及屋主的內部出租或出售準備。可以從房源、截圖或初步需求開始。

### 一、情境入口

[安裝 Skill](#二安裝方式)後，可選一個情境開始。

| 使用情境 | 範例指令 |
|---|---|
| **房源比對** | 「幫我比較這兩間。我需要兩房、通勤 35 分鐘內。先問會影響排序的條件，再告訴我哪間值得看。」 |
| **價格分析** | 「這個開價合理嗎？請分開列出已成交案例、在售開價、合理區間與證據缺口。」 |
| **看屋準備** | 「幫我列出最值得先問的五件事，還有到現場要量的家具動線和要查的屋況。」 |
| **議價準備** | 「依可比資料和我的總預算，整理試探價、目標價與停止線。說明哪些仍待確認。」 |
| **簽約交屋** | 「依交易類型列出要索取的文件、費用、設備清冊及交屋前要確認的問題。」 |

以上是同一個 Skill 的使用情境，可直接用自然語言提出。

### 二、安裝方式

1. 下載或 clone 這個 repo，找到 [`skills/ai-real-estate-agent/`](./skills/ai-real-estate-agent/)。
2. **Codex**：把整個資料夾複製到專案的 `.agents/skills/` 或個人的 `~/.agents/skills/`，用 `$ai-real-estate-agent` 啟用。 [Codex Skill 指南](https://developers.openai.com/codex/skills)
3. **Claude Code**：把整個資料夾複製到專案的 `.claude/skills/` 或個人的 `~/.claude/skills/`，可用 `/ai-real-estate-agent` 啟用。 [Claude Code Skill 指南](https://code.claude.com/docs/en/skills)
4. **其他 LLM 或自訂 Agent**：將 [`SKILL.md`](./skills/ai-real-estate-agent/SKILL.md) 貼到指令欄或新對話，需要表格與範例時一併附上 `references/`。平台有指令與知識檔案欄位時，將主指令和參考檔案分別放入。

### 三、流程示意

<details>
<summary><strong>展開流程</strong></summary>

```mermaid
flowchart TD
    A["提供房源連結、截圖、格局圖，或直接描述需求"] --> B["確認所在地、交易類型與預算"]
    B --> C["區分必須條件、優先偏好與可取捨項目"]
    C --> D["整理刊登、成交資料、通勤路線與格局證據"]
    D --> E{"關鍵資料足夠嗎？"}
    E -->|可以初判| F["比對房源，估算總成本，有依據才提出價格區間"]
    E -->|仍有缺口| G["標記待查，列出要問的問題或要丈量的位置"]
    G --> H["值得約看、先問資料，或先跳過"]
    F --> H
    H --> I["取得新資料後更新判斷，準備看屋、議價和簽約查核"]
```

</details>

### 四、輸出內容

1. **看屋判斷**　值得約看、先問資料或先跳過，附上主要理由。
2. **條件比對**　逐項標出符合、可取捨、不符合或資料不足，區分刊登說法、推論和已核對證據。
3. **價格分析**　分列開價、可比交易、整體成本。有足夠證據時才提出估值與議價情境。
4. **下一步驟**　列出最值得先問的問題、通勤與周邊機能，以及現場要查驗的格局、尺寸與動線。

### 五、使用範圍

#### 支援項目

- **房源資料**：可提供房源連結、刊登文字、截圖或格局圖。網頁與圖像讀取取決於 Agent 的工具；無法讀取時，可手動貼上資料。
- **比較準備**：提供私人房源比較、可比成交分析、議價準備、文件摘要與看屋清單。
- **客觀條件**：依預算、通勤、格局、無障礙與周邊機能比對房源。

#### 不支援項目

- **對外操作**：不代寫或發布公開房源廣告，也不代聯絡、約看、出價、簽約或付款。
- **正式查核**：不出具正式估價、貸款核准、法律或稅務結論，也不代做產權或現場查驗。
- **篩選與保證**：不依受保護特徵或其代理指標篩選住戶或推薦社區，不保證房源仍在售或賣方接受出價。

本 repo 提供 Skill 和參考文件，瀏覽與查詢仰賴使用的 Agent。工作流程的完整界線見 [TERMS.md](./TERMS.md)。

### 六、範例模板

- [需求與比較模板](./skills/ai-real-estate-agent/references/templates.md)
- [中古屋估價與議價試跑](./skills/ai-real-estate-agent/references/example-cma.md)
- [租屋與新成屋試跑](./skills/ai-real-estate-agent/references/example-workflows.md)

## English

One agent skill for rentals, resale homes, newly completed homes, and private preparation for owners. Start with a listing, screenshots, or your initial search criteria.

### 1. Use cases

[Install the skill](#2-installation-guide), then start with a prompt below.

| Use case | Example prompt |
|---|---|
| **Listing comparison** | “Compare these two homes. I need two bedrooms and a commute under 35 minutes. Ask what would change the ranking, then tell me which one to view.” |
| **Price analysis** | “Is this price reasonable? Separate closed transactions from asking prices, then show the supported range and what’s missing.” |
| **Viewing preparation** | “Give me the five questions to ask first, plus the layout measurements and condition checks for the visit.” |
| **Negotiation preparation** | “Use the comparables and my total budget to suggest an opening offer, a target, and a walk-away ceiling. Flag what needs verification.” |
| **Signing and handover** | “List the documents, costs, inventory, and handover questions for this type of transaction.” |

Each prompt uses the same skill. Ask in plain language.

### 2. Installation guide

1. Download or clone the repo and locate [`skills/ai-real-estate-agent/`](./skills/ai-real-estate-agent/).
2. **Codex:** copy the whole folder into the project's `.agents/skills/` or your `~/.agents/skills/`. Invoke `$ai-real-estate-agent`. [Codex skill guide](https://developers.openai.com/codex/skills)
3. **Claude Code:** copy it into the project's `.claude/skills/` or your `~/.claude/skills/`. Invoke `/ai-real-estate-agent`. [Claude Code skill guide](https://code.claude.com/docs/en/skills)
4. **Other LLMs or custom agents:** paste [`SKILL.md`](./skills/ai-real-estate-agent/SKILL.md) into the instructions or conversation. Attach the reference files as needed. If the runtime has no browser, paste listing text, screenshots, or comparable data.

### 3. Workflow diagram

<details>
<summary><strong>Expand workflow</strong></summary>

```mermaid
flowchart TD
    A["Share a listing, screenshot, floor plan, or search goal"] --> B["Confirm the market, transaction type, and budget"]
    B --> C["Separate requirements, preferences, and trade-offs"]
    C --> D["Gather listing, market, commute, and layout evidence"]
    D --> E{"Is the evidence sufficient for a first pass?"}
    E -->|Sufficient| F["Compare fit and total cost; estimate a range only if supported"]
    E -->|Gaps remain| G["Flag unknowns and list questions or measurements"]
    F --> H["Recommend viewing, asking first, or skipping"]
    G --> H
    H --> I["Refresh as evidence arrives; prepare viewing and negotiation checks"]
```

</details>

### 4. Report outputs

1. **Viewing verdict** — Worth viewing, ask first, or skip, with the main reasons.
2. **Fit check** — Requirements marked meets, trade-off, fails, or unknown, with reported claims, inferences, and verified evidence distinguished.
3. **Price brief** — Asking price, comparables, and total costs shown separately. Indicative price ranges and negotiation scenarios depend on the quality of the evidence.
4. **Next actions** — Questions to ask, commute and neighborhood findings, and what to measure or inspect in person.

### 5. Feature scope

#### Supported features

- **Listing inputs:** Supply listing URLs, text, screenshots, or floor plans. Web and image access depends on your agent; you can provide the evidence manually when needed.
- **Research and preparation:** Get private listing comparisons, comparable-market analysis, negotiation preparation, document summaries, and viewing checklists.
- **Objective criteria:** Compare properties by budget, commute, layout, accessibility, and local amenities.

#### Unsupported features

- **External actions:** The skill does not write or publish public listing ads, contact third parties, book viewings, submit offers, sign agreements, or make payments.
- **Formal determinations:** It does not provide certified appraisals, loan approvals, legal or tax conclusions, title verification, or physical inspections.
- **Screening and guarantees:** It does not screen or steer based on protected traits or proxies, or guarantee current listing availability or seller acceptance.

This repo ships the skill and reference files. Lookups depend on the agent you use. Read [TERMS.md](./TERMS.md) for the full workflow boundaries.

### 6. Example files

- [Buyer or renter intake and comparison template](./skills/ai-real-estate-agent/references/templates.md)
- [Resale pricing and negotiation example](./skills/ai-real-estate-agent/references/example-cma.md)
- [Rental and newly completed home examples](./skills/ai-real-estate-agent/references/example-workflows.md)

---

[貢獻指南 / Contributing](./CONTRIBUTING.md) · [MIT Code License](./LICENSE) · [CC BY 4.0 Documentation](./LICENSE-DOCS.md)

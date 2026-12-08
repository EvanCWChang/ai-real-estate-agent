# AI Real Estate Agent · AI 房仲助手

[繁體中文](#繁體中文) · [English](#english)

## 繁體中文

貼上房源連結、刊登截圖或格局圖，讓 Agent 先問會影響選擇的問題，再依你的預算、通勤、格局與屋況比對。支援租屋、中古屋、新成屋，以及屋主的**內部**出租或出售準備。

| 你想知道 | Skill 會提供 |
|---|---|
| 值不值得看？ | 依必須條件初篩，列出符合、可取捨、不符合與資料不足 |
| 開價合理嗎？ | 近期可比成交或租賃案例、價格區間、資料缺口與總成本 |
| 能談多少？ | 有證據才提出試探價、目標價及停止線，區分估值與賣方底價 |
| 住起來如何？ | 相關生活機能、實際路線或待查路線、家具動線與現場查核 |
| 簽約前還要什麼？ | 依交易類型整理要索取的文件、要問的問題及待專業確認事項 |

### 流程示意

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

### 適用情境

| 你的情境 | 可以拿來做什麼 |
|---|---|
| **剛開始找房** | 從地區、預算、通勤與居住方式理出必須條件。還沒有房源連結也能開始。 |
| **比較租屋** | 把租金、管理費、水電、押金和入住費用分開比，整理續租、報修與退租要問的問題。 |
| **購買中古屋** | 核對格局、實際可用面積與修繕線索。用可比成交判斷開價，準備看屋及議價。 |
| **購買新成屋** | 查交屋狀態、設備、款項、驗收和保固。若尚未完工，先辨識交易階段及需要另查的資料。 |
| **屋主準備出售或出租** | 整理供自己使用的比較案例、價格情境、待查事實和看屋問答。 |

### 支援範圍

- **看得懂的輸入**　房源連結、刊登文字、截圖、格局圖與使用者提供的成交資料。網頁搜尋和圖片讀取依所用 Agent 的能力而定。
- **一致的比對標準**　多間房用同一套需求判斷，逐項標示符合、可取捨、不符合或資料不足，並分開記錄刊登說法、推論與已核對的證據。
- **價格與議價分析**　整理可比成交或租約、費用口徑、總成本及價格區間。資料充足才提出試探價、目標價和停止線。
- **周邊機能與動線**　依通勤、採買、托育或無障礙等需求查路線。格局有尺寸時，可以核對家具擺放與走道；資料不足時提供丈量清單。
- **看屋與簽約準備**　產出自己使用的問題清單、待索取文件、看屋檢查項目及議價重點。保留所在地的幣別、面積定義與資料口徑。

### 不支援的功能

| 範圍 | 界線 |
|---|---|
| **自動對外操作** | 不代發訊息、約看、出價、簽約、付款或承諾交易。 |
| **公開房源廣告** | 不生成公開刊登、行銷話術或扭曲屋況的圖文。可產出內部事實表。 |
| **正式專業結論** | 不出具正式估價、貸款核准、法律或稅務結論，也不代替產權及現場查驗。 |
| **歧視性住房篩選** | 不依受保護特徵或其代理指標篩選住戶或推薦社區。 |
| **資料保證或即時監控** | 不保證廣告仍在售、賣方會接受某個價格，或所有地區都能查到成交。本 repo 不附資料庫、常駐服務或自動爬蟲。 |

### 快速使用

1. 下載或 clone 這個 repo，找到 [`skills/ai-real-estate-agent/`](./skills/ai-real-estate-agent/)。
2. **Codex**：把整個資料夾複製到專案的 `.agents/skills/` 或個人的 `~/.agents/skills/`，用 `$ai-real-estate-agent` 啟用。 [Codex Skill 指南](https://developers.openai.com/codex/skills)
3. **Claude Code**：把整個資料夾複製到專案的 `.claude/skills/` 或個人的 `~/.claude/skills/`，可用 `/ai-real-estate-agent` 啟用。 [Claude Code Skill 指南](https://code.claude.com/docs/en/skills)
4. **其他 LLM 或自訂 Agent**：將 [`SKILL.md`](./skills/ai-real-estate-agent/SKILL.md) 貼到指令欄或新對話，需要表格與範例時一併附上 `references/`。平台有指令與知識檔案欄位時，將主指令和參考檔案分別放入。

> 幫我比較這兩間房。我每月最多能付 1,800（當地幣別），需要兩房，每週三天通勤。先用選擇題問還缺什麼，再列出值得約看的理由、價格差異與要問仲介的問題。

不用事先填表。想從自己的條件開始時，可複製[需求與輸出模板](./skills/ai-real-estate-agent/references/templates.md)。沒有瀏覽工具或刊登讀不到時，貼上文字、截圖或可比成交資料也能開始。這個 repo 只提供文件，沒有後端、API 金鑰或自動爬取程式。

### 範例與使用邊界

1. **可比成交**　[中古屋估價與議價試跑](./skills/ai-real-estate-agent/references/example-cma.md)。
2. **三種情境**　以上案例加上[租屋與新成屋試跑](./skills/ai-real-estate-agent/references/example-workflows.md)，全部使用虛構資料。
3. **使用邊界**　Skill 做資訊整理與私人決策準備。公開房源廣告、歧視性住房篩選、正式估價、貸款核定及法律稅務結論都超出工作流程。詳見 [TERMS.md](./TERMS.md)。
4. **授權貢獻**　程式碼與結構採 [MIT](./LICENSE)，文件採 [CC BY 4.0](./LICENSE-DOCS.md)。歡迎閱讀[貢獻指南](./CONTRIBUTING.md)。

## English

Share a listing URL, screenshot, or floor plan. The agent asks the questions that change the outcome, then compares the property against your budget, commute, layout, and condition requirements. It supports rentals, resale homes, newly completed homes, and private preparation for owners who plan to sell or rent out a property.

**What you get:** a fit verdict grounded in the available evidence, comparable sales or rentals, a defensible price range when data supports it, negotiation scenarios, neighborhood and commute notes, and a viewing or pre-signing checklist. If evidence is missing, the agent tells you what to ask for next.

### How it works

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

### When to use it

| Situation | What the skill helps you do |
|---|---|
| **Starting a search** | Turn your location, budget, commute, and living needs into a shortlist of requirements. You can start without a listing. |
| **Comparing rentals** | Break down rent, recurring fees, utilities, refundable deposits, and move-in costs. Prepare questions about repairs, renewal, and move-out. |
| **Buying a resale home** | Review usable area, layout, and potential repairs, then use comparable sales to assess the ask and prepare for a viewing. |
| **Buying a newly completed home** | Check handover, inclusions, payments, inspection, and warranties. If construction is ongoing, establish the transaction stage before comparing. |
| **Preparing to sell or rent out a home** | Build a private comparison, pricing scenarios, and a fact checklist for the owner. |

### Supported

- **Inputs:** listing URLs, text, screenshots, floor plans, and user-supplied comparable records. Web access and image interpretation depend on your agent.
- **Consistent comparisons:** applies the same criteria across listings and marks each as meets, trade-off, fails, or unknown. Distinguishes reported claims, inferences, and verified evidence.
- **Pricing and negotiation preparation:** compares transactions, normalizes cost inputs where supported, and estimates ranges. Opening, target, and walk-away prices require sufficient evidence.
- **Neighborhood and layout checks:** evaluates routes and amenities based on the user's priorities. Uses dimensions to test furniture fit and access where available, and asks for measurements when they are missing.
- **Viewing and pre-signing preparation:** prepares private questions, document requests, viewing checklists, and negotiation points using the property's local currency and measurement conventions.

### Not supported

| Area | Boundary |
|---|---|
| **External transaction actions** | The skill leaves outreach, viewing bookings, formal offers, signatures, payments, and commitments to the user. |
| **Public listing marketing** | Public-facing listings, ads, marketing scripts, and misleading property edits are out of scope. The skill can organize a private fact sheet. |
| **Formal professional determinations** | Certified appraisals, loan approvals, legal or tax conclusions, title verification, and physical inspections require appropriate independent verification. |
| **Discriminatory housing screening** | The skill declines screening or neighborhood steering based on protected traits or proxies. |
| **Guaranteed data or live monitoring** | Listing availability, access to closed transactions, and seller acceptance are uncertain. This repository ships documentation and includes no database, hosted service, or scraper. |

### Quick start

1. Download or clone the repo and locate [`skills/ai-real-estate-agent/`](./skills/ai-real-estate-agent/).
2. **Codex:** copy the whole folder into the project's `.agents/skills/` or your `~/.agents/skills/`. Invoke `$ai-real-estate-agent`. [Codex skill guide](https://developers.openai.com/codex/skills)
3. **Claude Code:** copy it into the project's `.claude/skills/` or your `~/.claude/skills/`. Invoke `/ai-real-estate-agent`. [Claude Code skill guide](https://code.claude.com/docs/en/skills)
4. **Other LLMs or custom agents:** paste [`SKILL.md`](./skills/ai-real-estate-agent/SKILL.md) into the instructions or conversation. Attach the reference files as needed. If the runtime has no browser, paste listing text, screenshots, or comparable data.

> Compare these two rentals. I can spend at most 1,800 a month in local currency, need two bedrooms, and commute three days a week. Ask me the most important missing questions first.

Start with the [intake and report templates](./skills/ai-real-estate-agent/references/templates.md), the [resale CMA](./skills/ai-real-estate-agent/references/example-cma.md), or the [rental and newly completed home examples](./skills/ai-real-estate-agent/references/example-workflows.md). All example data is synthetic. The workflow supports private analysis and preparation. See [Terms](./TERMS.md), the [MIT code license](./LICENSE), the [CC BY 4.0 documentation notice](./LICENSE-DOCS.md), and the [contribution guide](./CONTRIBUTING.md).

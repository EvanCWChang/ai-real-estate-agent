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

### Quick start

1. Download or clone the repo and locate [`skills/ai-real-estate-agent/`](./skills/ai-real-estate-agent/).
2. **Codex:** copy the whole folder into the project's `.agents/skills/` or your `~/.agents/skills/`. Invoke `$ai-real-estate-agent`. [Codex skill guide](https://developers.openai.com/codex/skills)
3. **Claude Code:** copy it into the project's `.claude/skills/` or your `~/.claude/skills/`. Invoke `/ai-real-estate-agent`. [Claude Code skill guide](https://code.claude.com/docs/en/skills)
4. **Other LLMs or custom agents:** paste [`SKILL.md`](./skills/ai-real-estate-agent/SKILL.md) into the instructions or conversation. Attach the reference files as needed. If the runtime has no browser, paste listing text, screenshots, or comparable data.

> Compare these two rentals. I can spend at most 1,800 a month in local currency, need two bedrooms, and commute three days a week. Ask me the most important missing questions first.

Start with the [intake and report templates](./skills/ai-real-estate-agent/references/templates.md), the [resale CMA](./skills/ai-real-estate-agent/references/example-cma.md), or the [rental and newly completed home examples](./skills/ai-real-estate-agent/references/example-workflows.md). All example data is synthetic. The workflow supports private analysis and preparation. See [Terms](./TERMS.md), the [MIT code license](./LICENSE), the [CC BY 4.0 documentation notice](./LICENSE-DOCS.md), and the [contribution guide](./CONTRIBUTING.md).

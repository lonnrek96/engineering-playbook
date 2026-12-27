# 全端軟體工程實戰手冊

[English edition](README.md) · [29 項工程驗收](docs/engineering-checklist.md) · [16 個工程領域](docs/design-patterns.md#index) · [驗收表](templates/acceptance-checklist.md) · [程式碼審查表](templates/code-review.md)

**使用者連按兩次「付款」，最後只看到一張訂單。這樣能證明只扣了一次款嗎？**

還要查金流端實際扣了幾次、本地帳本記了幾筆、庫存減了幾件。即使畫面和訂單資料都正確，只要出現第二次扣款，防重驗收就失敗。

這份手冊給設計功能、修錯和審查程式碼的人使用。所有內容都能用 Markdown 閱讀，不需要安裝工具或使用 AI。

## 從手上的問題開始

| 你正在處理 | 先試一次 | 再查原則 |
| --- | --- | --- |
| 付款成功後連線中斷 | [停送通知，觀察系統如何查明原交易](examples/payment.md) | [冪等性](docs/engineering-checklist.md#p0-01) · [最終一致性](docs/engineering-checklist.md#p1-05) |
| 兩張訂單爭最後一件 | [讓兩個請求同時開始，再把庫存改成兩件重跑](examples/inventory.md) | [併發控制](docs/engineering-checklist.md#p0-03) · [原子性](docs/engineering-checklist.md#p0-02) |
| 庫存總覽變慢 | [量查詢延遲、更新後讀值和跨店隔離，再決定要不要加快取](examples/overengineering.md) | [避免過度設計](docs/engineering-checklist.md#p2-09) · [取捨方法](docs/design-patterns.md#overengineering) |

付款案例假設庫存足夠，先確認收款再扣庫。庫存案例先確認有貨才進入付款。兩者的交易順序不同，套用時先寫清楚自己產品的規格。

## 把手冊用在一次變更

1. **設計前**，寫出變更範圍和不能破壞的條件。從[六種常見任務](docs/design-patterns.md#tasks)找到相關領域，選能守住條件的最簡單做法。設計模式依風險選用。
2. **驗收時**，複製[工程驗收紀錄](templates/acceptance-checklist.md)，依[手冊](docs/engineering-checklist.md)逐項判定。P0 查資料正確性與安全，P1 查故障恢復與穩定性，P2 查架構與維護。三層適用項都要通過。
3. **審查時**，在[程式碼審查紀錄](templates/code-review.md)連回同一版本的證據。看一個會失敗的情境，再改一個關鍵條件，確認合法操作仍能成功。

> [!IMPORTANT]
> 每項預設 **未驗**。已核對且符合預期才填 **通過**，與預期不符填 **失敗**。有專案事實能排除影響才填 **不適用**。任何適用項失敗或缺證，整體都不能通過。

在 GitHub 開啟範本後，從 Raw 複製 Markdown 原文。對外分享時保留署名並註明修改。表內連結指向公開手冊的最新版，供單獨複製時查閱。要固定依據，請記下採用時的提交版本。離線使用時下載整個專案，從 `docs/` 開啟對應文件。

## 給 AI 審查時可以這樣說

先提供這個版本的變更、需求、兩份手冊和可分享的測試證據。移除帳密、個資和正式環境資料。

> 依照《Engineering Playbook》檢查這次變更。先說明受影響的使用者操作和必須維持的條件，再逐項判定 29 項驗收。把每個發現連回程式位置或測試結果，分開寫預期和實際。沒有證據就標未驗，並給出能區分錯誤與合法行為的最小測試。對新增的抽象或服務，說明更簡單的方案會在哪裡失敗。只做審查。

要寫進團隊既有的 `AGENTS.md`、`CLAUDE.md` 或其他專案指引，可以複製下一段。把兩個預留欄位換成審查者能讀取的版本和路徑。

> 工程審查依《Engineering Playbook》的 `<提交版本>` 和 `<清單路徑>` 執行。另記受審版本。適用項附證據，不適用項寫明理由。缺清單或必要證據時維持待確認。專案有更嚴格規則時沿用。

### 安裝工程審查技能（選用）

在專案目錄執行以下指令，再依提示選擇你使用的 AI 開發工具。

```bash
npx skills@latest add lonnrek96/skill --skill engineering-review
```

[engineering-review 技能](https://github.com/lonnrek96/skill#engineering-review) 會依固定版本的手冊審查，請分別記下手冊版本與受審程式版本。

範例中的金額、時間與負載都是合成條件。請依實際規格替換，並自行核對 AI 引用的證據。手冊不會自動執行測試或變更專案設定。

## 一起改進

歡迎提供一個能推翻現有結論的反例。請先讀[貢獻指南](CONTRIBUTING.md)，也可以查閱[技術資料來源](docs/design-patterns.md#references)。

<a name="license"></a>

## 署名與授權

本專案的原創手冊、範本與案例採用 [Creative Commons 姓名標示 4.0 國際授權條款](https://creativecommons.org/licenses/by/4.0/deed.zh-hant)（[CC BY 4.0 全文](LICENSE)）。可分享、改作及商用。對外分享原文或改作時，請保留適當署名、來源、授權連結與既有修改標記，並註明自己的修改。外部連結的內容依各自的授權使用。

改編後可以沿用以下格式，將最後一句換成實際變更。

> 改編自 madebyteh (@lonnrek96) 的 [Engineering Playbook](https://github.com/lonnrek96/engineering-playbook)，依 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授權。本版將庫存案例改為活動名額，並調整驗收條件。

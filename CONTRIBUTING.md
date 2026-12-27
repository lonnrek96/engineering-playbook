# 如何貢獻

[回到手冊](README.zh-TW.md) · [English edition](README.md)

最有幫助的修改，能讓另一位讀者重現問題，或看出某個設計在什麼條件下不適用。歡迎用繁體中文或英文提出問題，附上文件路徑、段落和可觀察的結果。

## 提出反例

可直接複製以下欄位。請用合成資料，移除真實帳號、憑證、客戶資料、私人網址、路徑及未公開的紀錄。

- 手冊版本、章節與驗收編號
- 案例前提與不能破壞的條件
- 最小重現步驟
- 原文預測的結果與實際差異
- 只改一個條件就應該成立的合法案例
- 建議文字、依據或公開技術文件

例如，兩個商家使用相同的請求鍵。若契約明定按商家分鍵，兩次請求都應成立。同一商家用同一鍵提交不同內容，才應在有效期內得到衝突。補上這組對照，就能發現去重範圍設錯的問題。

## 修改文件

1. [工程驗收手冊](docs/engineering-checklist.md)定義編號和通過條件。修訂時保留既有編號與錨點，核對[驗收表](templates/acceptance-checklist.md)和引用它的案例。
2. [設計手冊](docs/design-patterns.md)說明適用情境與代價。推薦新模式時，附上簡單方案的限制、增加的維護工作和重評條件。
3. 案例分開寫測試前提、操作、預期、實際觀察與仍未驗證的部分。未執行的例子標示未驗。涉及外部效果時分開計算請求與生效次數。
4. 在 Markdown 預覽中檢查每張修改過的表格，從兩份 README 點到修改處，再沿連結回到範本。確認檔名大小寫、錨點和相對路徑都正確。
5. 修改驗收條件時，先修訂繁中原文，再核對同目錄的 `.en.md` 英譯。兩版的編號、錨點、案例前提、數值、預期結果與未驗狀態要一致。
6. 說明更動理由、已做的核對和剩餘限制。請只提交有權分享並可依本專案 [CC BY 4.0](LICENSE) 授權的內容，引用第三方資料請標明來源。

<a name="english"></a>

## In English

A useful correction lets someone else reproduce a problem or see where a recommendation stops working. You can contribute in English or Traditional Chinese. Use synthetic data and remove real accounts, credentials, customer information, private links, local paths and unpublished logs.

### Propose a counterexample

- Playbook revision, section and check ID
- Preconditions and the invariant to protect
- Smallest steps that reproduce the problem
- Expected result and what you observed
- A valid control that differs in one condition
- Suggested wording and supporting evidence or public reference

For example, a key scoped to a merchant should work independently for two different merchants. Within the validity window, the same merchant reusing that key with different content should get a conflict. Checking both cases exposes a deduplication scope error.

### Edit the guides

1. Keep the IDs and anchors in the [checklist](docs/engineering-checklist.en.md) stable. Check the [acceptance template](templates/acceptance-checklist.en.md) and every affected example.
2. For a [design pattern](docs/design-patterns.en.md), identify where a simpler alternative fails, what the pattern costs to maintain and when to reconsider.
3. Separate setup, actions, expectations, observations and gaps. Keep unexecuted examples Unverified. Count calls and actual effects independently.
4. Preview each changed Markdown table. Follow links from both READMEs to the change and back to the templates. Check filename case, anchors and relative paths.
5. When changing acceptance criteria, update the Traditional Chinese source and its sibling `.en.md` translation together. Match IDs, anchors, preconditions, numbers, expected outcomes and unverified states.
6. Explain the reason, verification and remaining limits. Submit only material you can share under [CC BY 4.0](LICENSE). Credit third-party sources.

# 如何貢獻

[回到手冊](README.zh-TW.md) · [English overview](README.md)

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
5. 說明更動理由、已做的核對和剩餘限制。請只提交有權分享並可依本專案 [CC BY 4.0](LICENSE) 授權的內容，引用第三方資料請標明來源。

## In English

Include the section or check ID, a small reproducible example, the expected result, what you observed and a nearby valid case. Use synthetic data. Check links and tables in the rendered Markdown. Keep IDs stable across the guides, templates and examples. Submit only material you can share under [CC BY 4.0](LICENSE).

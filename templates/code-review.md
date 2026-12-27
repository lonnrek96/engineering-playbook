# 程式碼審查紀錄

複製本頁，讓審查結論、具體發現與後續複核都能追到同一份差異。參考[工程驗收清單](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md)與[設計模式](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/design-patterns.md)。

## 審查對象

- 變更連結、需求與預期行為　〔填寫〕
- 比對基準、候選版本與審查日期　〔填寫〕
- 受影響的入口、資料、呼叫方與依賴　〔填寫〕
- 完整驗收結果（同一候選版本的 29 項紀錄）　〔填入結果連結〕

如需新建紀錄，使用[工程驗收紀錄範本](https://github.com/lonnrek96/engineering-playbook/blob/main/templates/acceptance-checklist.md)。審查內文只引用相關驗收 ID 與案例或證據位置。

## 審查步驟

1. 對照需求閱讀實際差異。沿一般使用入口追查到規則、儲存及依賴，確認既有呼叫方與舊資料仍能依約運作。
2. 沿受影響的失敗路徑追查結果。依變更核對控制權限的入口、寫入與交易邊界、併發、外部效果和相容性。防護可能誤擋正常操作時，同時檢查只差關鍵條件的合法案例。
3. 核對完整驗收紀錄的版本、案例及證據。確認證據的環境及涵蓋範圍，對照實際差異檢查「不適用」理由。缺證或結果未知時，把缺口寫進發現或剩餘風險。
4. 若變更新增抽象、依賴、設定或服務，指出目前需求下更簡單做法的具體不足，檢查新增複雜度的維護與復原代價是否合理。對照 [P2-09](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p2-09)。

## 具體發現

每個發現複製一組欄位。依影響區分「阻擋／需補證／建議」，用能重現或定位的條件寫清楚差異。若無發現，填「無」並列出已核對的範圍。

### 〔描述可觀察的問題〕

- 分級與處理狀態　〔阻擋／需補證／建議，待處理／待複核／已處理〕
- 差異位置與相關驗收 ID　〔檔案、行號或永久連結，ID 與案例編號〕
- 觸發條件與預期　〔哪一個操作、資料或時序會觸發，規格要求什麼〕
- 觀察結果與證據　〔差異可見的行為、測試結果或仍缺的證據〕
- 影響與風險　〔影響的使用者、資料或相依流程，會發生什麼〕
- 修正與複核方式　〔需符合的結果、複核案例、負責角色及複核版本〕

填寫示意。當契約約定各租戶獨立分鍵，若新增的唯一約束只有請求鍵，需確認不同租戶使用同一鍵的合法請求是否被誤擋。標出約束位置，引用 [P0-01](https://github.com/lonnrek96/engineering-playbook/blob/main/docs/engineering-checklist.md#p0-01) 的跨租戶案例。若尚未執行該案例，記為需補證，並列出預期兩個租戶各自成功、資料互相隔離。

## 審查結論

- 判定　待確認（同意／要求修改／待確認擇一）
- 判定依據與待處理項　〔引用發現、驗收 ID 或證據〕
- 剩餘風險與驗證缺口　〔受影響流程、處理方式、負責角色及回查條件〕
- 複核紀錄　〔修正後版本、已重看的差異、補測證據及判定〕

有阻擋問題時要求修改。仍缺完整驗收結果，或有適用項失敗、未驗時，依據現況維持待確認或要求修改。修正後以新候選版本重新核對受影響的差異與驗收證據。

## 署名與修改

範本來源為 madebyteh (@lonnrek96) 的《Engineering Playbook》[程式碼審查紀錄範本][origin]，依 [CC BY 4.0][license] 授權。[手冊入口](https://github.com/lonnrek96/engineering-playbook/blob/main/README.zh-TW.md)

- 改編者　〔填寫〕
- 修改摘要　〔填寫〕

[origin]: https://github.com/lonnrek96/engineering-playbook/blob/main/templates/code-review.md
[license]: https://creativecommons.org/licenses/by/4.0/
